---
title: "ietf-llm - a quick start for Claude and Codex"
date: 2026-12-17
author: Nick Buraglio
layout: post
draft: false
categories:
    - ietf
    - llm
tags:
    - ietf
    - llm
    - mcp
    - claude
    - codex
---

The IETF can be intimidating to new participants. It's a group of extremely smart people who know not only their area of expertise, but also the inner-workings of a specialized technical organization. 
One of the harder parts of participating in the IETF, and frankly one of the bigger barriers to entry, is *context*. The history of any given piece of work is spread across mailing list archives, [the Datatracker](https://datatracker.ietf.org), GitHub issues and pull requests, [meeting minutes](https://ietfminutes.org), slides and transcripts. "Why was it done this way?" is a completely reasonable question, and the answer might be buried in a thread from three years ago with a subject line that stopped being relevant eleven replies in. If you participate in more than one or two working groups (and even some single, very active WGs), just keeping up is a *significant* time commitment.

[Mark Nottingham](https://datatracker.ietf.org/person/mnot@mnot.net) wrote [ietf-llm](https://github.com/mnot/ietf-llm) to help with exactly this. It gathers the public record of a working group, research group, mailing list and set of drafts into a local corpus, and serves it to your LLM tooling over an [MCP]i(https://en.wikipedia.org/wiki/Model_Context_Protocol). That means I can ask things like "what's open in v6ops?" or "what objections have been raised to this approach before?" and get an answer that is actually based on the actual record instead of whatever the model half remembers from its training datai, which in my experience is haphazard and spotty, at best.

I use it with both Claude Code and Codex. Getting it going is fairly painless, this is roughly how I did my latest iteration of my set up.

## Install it

You'll need Python 3.10 or later and [pipx](https://pipx.pypa.io/stable/).

```sh
pipx install 'ietf-llm[local-embeddings]'
```

The `local-embeddings` extra pulls in torch and computes embeddings on your own CPU, so there is no API key and search works offline. If torch isn't an option for you (an Intel Mac on Python 3.13, for example), the [documentation](https://github.com/mnot/ietf-llm/blob/main/docs/stdio.md) covers using a remote embedding endpoint instead.

## Gather a working group

Pick something you care about. I'm going to use v6ops, because it's the one I started with.

```sh
ietf-llm gather v6ops
```

The first gather takes a few minutes. It will start from a prebuilt snapshot if one exists, and it also grabs the RFC series data, which is about a 285MB download the first time. Any WG or RG shortname works here, so repeat for whatever else is on your list - `6man`, `dhc`, and so on. See what you have with:

```sh
ietf-llm list
```

## Connect the MCP

This is the part that makes it useful. It's a local stdio MCP server, so your client starts it on its own and there is no daemon to babysit.

### Claude Code

One command:

```sh
claude mcp add --scope user ietf-llm -- ietf-llm-mcp
```

I use `--scope user` so it's available everywhere. Without it, Claude Code only registers the server for the project directory you happen to be sitting in. Verify it with:

```sh
claude mcp list
```

### Codex

Also one command:

```sh
codex mcp add ietf-llm -- ietf-llm-mcp
```

Or, if you prefer to edit the config directly, add this to `~/.codex/config.toml`:

```toml
[mcp_servers.ietf-llm]
command = "ietf-llm-mcp"
```

And verify:

```sh
codex mcp get ietf-llm
```

If either client complains that it can't find `ietf-llm-mcp`, it's almost certainly a `PATH` difference between your shell and the client. Use the full path from `which ietf-llm-mcp`. If you use something else - Claude Desktop, Cursor, Gemini CLI, opencode, Zed, or anything under WSL - the [client documentation](https://github.com/mnot/ietf-llm/blob/main/docs/clients.md) has you covered.

## Ask it things

Start a new session and just ask some questions. The server hands the client its own usage guidance, so there is no special prompt to write. Some things I find useful:

* "What's currently open in v6ops?"
* "Summarize the arguments for and against this draft, and who is making them."
* "What has changed in 6man since the last IETF meeting?"
* "I'm thinking about proposing X. Has something like this been discussed before, and what were the objections?"
* "Someone said the working group already decided Y. Is that actually true?"

That last one is particularly good. It is also a good place for the standard disclaimer: it's an LLM. Ask it for links to the source material and go read them before you say something on a mailing list with your name on it. Consensus in the IETF is a nuanced thing, and a confident summary is not the same as a correct one.

## Use a GitHub token

Many working groups do a significant amount of their work in GitHub, and ietf-llm gathers those issues and pull requests. Anonymous access to the GitHub API is limited to 60 requests an hour, which you will burn through almost immediately if you have more than a few WGs in scope, as I fond out pretty quickly. The result is incomplete data and rate limit warnings.

If you're tracking a lot of groups, create a [fine-grained personal access token](https://github.com/settings/personal-access-tokens) with read-only access to public repositories - it doesn't need anything more than that - and export it before you gather:

```sh
export GITHUB_TOKEN=<your read-only token>
```

If you also want gathers that the assistant kicks off through the MCP to use the token, it needs to be in the server's environment (`-e` for `claude mcp add`, `--env` for `codex mcp add`). Be aware that this stores the token in plain text in the client config, which is one more good reason to make it read-only.

## Keep it fresh

A corpus is only as good as its last refresh. I use a tiny script for this that lives in `~/bin/ietf-llm-update.sh`:

```sh
#!/bin/bash
echo "Exporting Github read-only token"
export GITHUB_TOKEN=<your read-only token>

echo "refreshing all groups used in last 30 days"
ietf-llm refresh --used-within 30
echo "List status"
ietf-llm list
echo "check status of MCP"
claude mcp list
codex mcp get ietf-llm
```

Yes, I realize keeping a token in a file is sketchy. This can be worked around fairly easily by adding an additional step to set the token in the environment by doing something like

```
read -rs "GITHUB_TOKEN?GitHub token:
```

input your token, and then 

```
export GITHUB_TOKEN
```


The nice bit is `--used-within 30`, which only refreshes the things I have actually queried in the last 30 days. I can gather a working group because I got curious about something one afternoon and not pay to keep it updated forever. The last two commands are just a quick sanity check that both clients still see the MCP server. Since there is a token in the file, `chmod 700` it and keep it out of your dotfiles repo. If you choose to input the token each time, I'd still recommend the ownership change. 

The software itself is updated with `pipx upgrade ietf-llm`. Start a new client session afterward so it picks up the new server.

## That's it

Install, gather, connect, ask. It's about ten minutes of effort, and it has made it significantly easier for me to keep up with work across multiple groups and to walk into a discussion already knowing what has been argued before. I also think it has real potential to lower the barrier for new participants, especially operators, who have a lot to contribute and very little time to read a decade of mailing list archives.

The code is at [github.com/mnot/ietf-llm](https://github.com/mnot/ietf-llm). Go try it, and if it's useful to you, thanks Mark and start/keep participating in your favorite working group.
