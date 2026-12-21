---
title: "rvq - a RouteViews query CLI with a memory"
date: 2026-12-21
author: Nick Buraglio
layout: post
draft: false
categories:
    - golang
    - bgp
    - routing
    - monitoring
tags:
    - golang
    - bgp
    - routeviews
    - ipv6
    - rpki
---

"Did that prefix just move? Did it disappear? What the hack happend to that path!?!" are questions I blurt out to no one in particular more often than I'd like to admit. Someone reports that a network is flaky from one part of the world and fine from another, or an origin looks different than I remember, or I'm just curious whether an ASN started announcing something new. The answer is nearly always in BGP, and the public looking glass most of us reach for is [RouteViews](https://www.routeviews.org). It's a fantastic resource, but the workflow of poking at it from a terminal, and especially of figuring out how something *changed*, has historically been the same workflow as checking a handful of routers - because that's what routeviews is - a strategically placed series of routing instances viewing the DFZ in its most native element. I don't always want to log into a router for a quick look, and I don't always want to go to a web page. And thus [rvq](https://github.com/buraglio/rvq) is born.

The [RouteViews API](https://api.routeviews.org/docs/) is the easy way in, and it's a good one. It has one significant limitation for this particular question though: **it only serves the current RIB**. The collectors dump a RIB every two hours, and the API shows you the latest one. There is no per-prefix history. If you want to know what an ASN was announcing four months ago, the API can't tell you. So I wrote [rvq](https://github.com/buraglio/rvq) to do two things: make the live queries work the way I tend to work, and give the API the memory it doesn't have without resorting to MRT files. Having decades of MRT data available is an amazing resource all by itself, but sometimes I just want to curate my own data set without the overhead.

## What it does

It's written in Go, pure Go with no cgo, and ships as a single binary. On macOS and Linux installation is one line:

```sh
brew install buraglio/rvq/rvq
```

Or build it yourself, if you're so inclined. `make build` gives you `./rvq`, and `make cross` produces binaries for Linux, macOS, Windows and FreeBSD.

Live queries need no API key and no local storage. Guests get one request per second, and with a key you get ten. Pass `--api-key` or set `RVQ_API_KEY` if you have one. Don't abuse the API, it's a community resource.

| Command | What it answers |
|---|---|
| `rvq asn 13335 --af 4` | What prefixes does this ASN originate? |
| `rvq prefix 1.1.1.0/24 --strict` | Who is reporting this prefix, one row per peer, with RPKI state |
| `rvq peers --collector route-views.sg --asn 2497` | Who peers with a given collector |
| `rvq collectors` | What collectors exist |
| `rvq adjacent 13335` | Who is adjacent to this ASN |
| `rvq peer-routes` | What a specific peer is sending a collector, filterable by regex and community |
| `rvq rpki --prefix 1.1.1.0/24` | RPKI state for a prefix or ASN |

`--af 4|6` is there on the ASN queries, so you can look at the v6 side on its own, which is of course where I tend to spend my time. `--collector` can be repeated. Output is `table` on a terminal and `ndjson` when piped, with `json` and `csv` available if you ask for them, so it drops into `jq` or a spreadsheet easily. An empty result isn't treated as an error, which makes scripting a lot less annoying.

## Giving it a memory

This is the part that I actually wanted. History comes from two places, and both land in one local SQLite file (`~/.cache/rvq/rvq.db` by default, or point it somewhere else with `--store`).

**Snapshots** are your own history, starting today. Run this on a schedule with cron, a launchd job, or a systemd timer:

```sh
rvq snapshot --asn 13335 --collector route-views.sg --collector route-views.sydney
```

It queries every matching peer and stores only the routes whose origin is the ASN you care about. To protect the public servers, `snapshot` refuses to run unscoped: you must give it `--collector`, `--peer-asn`, or an explicit `--all-collectors`. A full sweep can reach around 1,400 peers and more requests than that once pagination and retries are counted, so if you really want one, get an API key. Again, this is a public resource, don't abuse it.

One gotcha: use the same peer scope for snapshots you intend to compare. Coverage is tracked per collector, so changing `--peer-asn` between runs can produce false announcements or withdrawals.

Then ask what changed:

```sh
rvq diff --asn 13335 --since 4mo --collector route-views.sg --collector route-views.sydney --step 1d --format csv
```

`--since` takes `4mo`, `30d`, `2w`, `1y` or a plain date. The first snapshot inside the window is the baseline, and `--step` skips snapshots that are closer together than you care about. The diff reports `announce`, `withdraw`, `path-change`, `origin-change` and `community-change` events, per collector and per peer.

There is one more event type, `gap`, and I think it's the most important design decision in the tool. If a collector was covered in one snapshot but not the other, you can't tell a withdrawal from missing data. Rather than guess, rvq reports a `gap` and **does not** infer or assume withdrawals or announcements. This was deliberate, and it comes from getting burned by exactly this in the past. A tool that tells you a prefix vanished when a collector was really just down for maintenance is worse than no tool at all. Same ethos as the [SLAAC logger](https://www.forwardingplane.net/post/2026-11-11-ipv6-slaac-logger/): don't alarm on things that aren't actionable.

## Backfilling the past

Snapshots only help from the day you start taking them. For everything before that, RouteViews keeps an [MRT archive](https://archive.routeviews.org), and `rvq backfill` can mine it by driving an external tool, [monocle](https://github.com/bgpkit/monocle):

```sh
brew install monocle                       # or: cargo install monocle
rvq backfill --asn 13335 --since 4mo --step 7d --collector route-views.sg --dry-run
rvq backfill --asn 13335 --since 4mo --step 7d --collector route-views.sg
rvq diff --asn 13335 --since 4mo
```

For each RIB dump time and collector, it checks that the dump exists, has monocle pull it down and filter by origin ASN, then normalizes the output and stores it as a snapshot in a single transaction. If a dump doesn't exist, that collector is left out of the snapshot's coverage, and `diff` will show it as a `gap` instead of pretending. Backfill has the same guard rail: it needs at least one `--collector` or an explicit `--all-collectors`. `--dry-run` prints exactly what it would run and runs nothing, which I'd recommend the first time. Re-running is safe, since times that are already stored are skipped, and if monocle fails then nothing is stored for that time.

Fair warning on cost: each dump, per collector, is a big download and roughly 30 seconds of CPU (route-views.sydney is about 33s on mine). Four months at `--step 1d` across several collectors takes hours. The default of `--step 7d` is a compromise, and the dumps are every two hours anyway, so times get aligned to those.

Also: **API snapshots and MRT snapshots are never compared with each other.** They have different time resolution and different fields, and mixing them would produce differences that are artifacts of the data source rather than of the network. Diff the API ones against the API ones, and the MRT ones against the MRT ones.

## API quirks, so you don't have to

A few things the RouteViews API does that annoyed me enough to work around, so rvq handles them for you:

* Guests get a 302 redirect to `/guest/...`, which is followed automatically.
* RPKI state is spelled `not-found` from `/prefix` and `notfound` from `/rpki`. They're normalized to `not-found`.
* `/asn/{ASN}` only gives you prefixes, so to get paths and peers it goes through `/rib/prefixes-from-peer` with an origin regex.
* 429s and 5xx responses are retried with backoff.

## Caveats

* Only monocle is supported as a backfill backend today. There's a `Backend` interface in `internal/mrt`, so adding another, bgpkit for example, is where I'd start if someone wants it.
* The diff is only as good as your snapshot cadence. If you snapshot daily, you can't see something that appeared and disappeared in between.
* It's new. Expect rough edges, please tell me where they are.

As with some of my other recent projects, LLM tooling, specifically Claude, was used during development to help me make my own code "suck less" and to move faster on the parts I'm still learning, and I reviewed all of it. I want to be upfront about that.

## Why bother?

Mostly because I wanted a fast answer to "what changed" without standing up a full BGP monitoring stack. For one ASN, or a handful, a cron job and a SQLite file go a long way, and the whole thing is a single static binary that I can drop on whatever box I'm sitting at. If it grows into something more, that's fine, but the point was to make a quick look at the routing table quick again. There are other, really well made and useful tools that do similar things, but nothing I found dedicated specifically to RouteViews, so here we are.

The code is at [github.com/buraglio/rvq](https://github.com/buraglio/rvq). Kick the tires, break it, and open issues. I'm especially interested in hearing how the `gap` handling holds up on collectors that are flakier than the ones I've been using.
