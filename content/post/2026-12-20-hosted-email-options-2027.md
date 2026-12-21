---
title: Hosted email options for 2027
date: 2026-12-20
author: Nick Buraglio
layout: post
categories:
    - ipv6
    - email
    - cloud
tags:
    - ipv6
    - email
    - cloud
    - productivity
---

Last year I [wrote up](/2025/12/26/hosted-email-options-2026/) the hosted email options I'd consider for a personal domain. This is the 2027 refresh. I went back to every vendor's own pricing page, re-tested IPv6 on each MX with `dig`, and added one new option: [Faivelo](https://faivelo.com/compare).

My own mail is still at Google, and has been since early 2005. As I said in the first post, I was an early "Google Apps for Your Domain" tester, at my favorite price: $0. I look at the alternatives every year and keep ending up right back there. I came pretty close to moving to proton last year even paying for a year of the family service but never moved my primary domain over. My requirements have not changed:

### Must do:

- Web Interface
- Integrated calendar support
- Vacation / Away message
- Up to 10 users (negotiable - 6 would work)
- Decent Spam control
- Filtering / tagging with robust match criteria
- Reasonably strong email search capabilities

### Nice to have, no preference in weight:

- Supports Email Alias
- Supports multi-recipient aliases
- Supports IPv6
- Supports catch-all for domain
- Drive / storage support
- Office / Productivity suite included

### Out of scope

- Self Hosting.

I still have no desire to do it again.

---

My concerns remain largely unchanged: I'll miss something I truly need. I'll have a miserable time untangling everything I use "Login with Google" for (I believe I have sorted this as a non-issue). And my data keeps getting mined for ads and, increasingly, AI. I like privacy, and I did move one of my domains to Proton for about 8 months a few years ago.

This isn't comprehensive, prices and limits change, and I make mistakes, so check the vendor pages before you buy. Everything below was checked in December 2026, and I've said so where I couldn't confirm something.

# Hosted Email Comparison (Q4 2026 / Q1 2027)
## Google Workspace • Apple iCloud+ • [Proton Family; Referral Link](https://pr.tn/ref/XE0EKRE2) • Microsoft 365 Family • Fastmail • Faivelo (new) • Cloudflare Email Routing

- **Google Workspace**
- **Apple iCloud+**
- **Proton Family**
- **Microsoft 365 Family**
- **Fastmail**
- **Faivelo** (new this year)
- **Cloudflare Email Routing**

[Cloudflare Email Routing](https://www.cloudflare.com/developer-platform/products/email-routing/) is fundamentally different from the others. It forwards mail and does not host mailboxes.

---

## What changed since last year

- **Faivelo is new.** It's a flat-price host with unlimited mailboxes on every paid plan.
- **Fastmail's lineup looks different from what I wrote.** Last year I listed "Standard/Professional at $50–$120/user/year". There are now Individual, Duo and Family plans alongside the per-user Business plans.
- **I got iCloud IPv6 wrong last year.** I called its MX dual-stack. It has no AAAA records.
- **Microsoft 365 Family changed twice.** It went to $129.99/year with Copilot bundled in 2025. Then, for new subscriptions from 8 October 2026, OneDrive became **2 TB shared across up to six people** instead of 1 TB each. Older subscriptions keep 1 TB per person until their first renewal on or after 2 May 2027.
- **Cloudflare has [Email Sending](https://developers.cloudflare.com/email-service/) now.** It's been in public beta since 16 April 2026, so "Cloudflare can't send" needs a footnote. It works on Workers Free and Paid, but Free can only send to your verified destination addresses.
- **Google Workspace is $7/user/month** on an annual commitment.

---

## 1. Overall positioning

| Service | Type of service | Hosting vs forwarding | Ideal for |
|---|---|---|---|
| **Google Workspace** | Full email + productivity suite | **Hosting**: mailboxes + apps | Families / small orgs wanting Gmail + Docs/Drive/Meet |
| **Apple iCloud+** | Consumer iCloud storage + mail | **Hosting**: mailboxes in Apple's cloud | All-Apple households |
| **Proton Family** | Privacy-focused encrypted bundle | **Hosting**: encrypted mailboxes | Families prioritizing privacy and Swiss jurisdiction |
| **Microsoft 365 Family** | Consumer Office + Outlook + OneDrive | **Hosting**: Outlook mailboxes | Families needing Office apps + 2 TB shared storage (new subscriptions) |
| **Fastmail** | Independent email, calendar and contacts | **Hosting**: mailboxes + calendar/contacts | Power users wanting standards-based email with custom domains |
| **Faivelo** | Flat-price custom-domain email host | **Hosting**: unlimited mailboxes per plan | Small teams or families with many mailboxes who want a low flat price |
| **Cloudflare Email Routing** | Routing/forwarding layer | **Forwarding only**: no inboxes | Free custom-domain addresses in front of an inbox you already have |

---

## 2. Custom domains, aliases, and groups

| Feature | Google Workspace | Apple iCloud+ | Proton Family | Microsoft 365 Family | Fastmail | Faivelo | Cloudflare |
|---|---|---|---|---|---|---|---|
| Custom domain | Yes (first-class) | Yes, on all paid tiers | Yes, 3 domains / 90 addresses | **No** on consumer plans; needs a business plan | Yes on Individual/Duo/Family and Business Standard/Professional; **not** on Business Basic (though Basic users can use a domain an admin shares, if the account has a Standard or Professional user) | Yes; Starter up to 3, higher plans unlimited | Yes (routing only) |
| Mailbox owner | Google | Apple | Proton (Swiss) | Microsoft | Fastmail (Australian-owned, independent) | Not stated on the site; UK/EU GDPR representative listed | Your downstream provider |
| Users | Per-seat | Family Sharing, up to 5 others | Up to 6 | Up to 6 | Individual 1, Duo 2, Family up to 6, or per-seat Business | **Unlimited mailboxes** on every paid plan | N/A |
| Aliases | Many per user | Several | Multiple (within the 90-address pool) | Several on Outlook.com | Many, plus Masked Email on every plan | Unlimited on the free forwarding plan; **not documented for paid plans** | Many routing rules |
| Shared / group address | Groups, shared mailboxes | No true groups | No group inbox | No consumer distribution list | Shared addresses on Business, and on Duo/Family | A mailbox like support@ is just another mailbox; I found no group feature | One rule = one destination |
| Catch-all | Yes | No | Yes | No | Yes | Documented on the **free forwarding-only plan**; not clearly documented for paid plans | Yes |

**Apple iCloud+ custom domains:** Apple documents **up to five custom domains per account, and up to 10 addresses per person on each domain**. The "three vs. five vs. ten" numbers floating around are the old per-domain address cap (three), the domain limit (five), and the new address cap (ten).

**Cloudflare:** many addresses and a catch-all are easy, but each rule forwards to **one** destination. Limits are **200 routing rules per domain** and **200 verified destination addresses per account**, and messages over 25 MiB are rejected.

---

## 3. Hosting vs forwarding

**Hosted** services (Google, Apple, Proton, Microsoft, Fastmail, Faivelo) hold your mailbox, speak IMAP/SMTP or their own protocol, and run storage, search, and spam filtering. You log into them to read and send.

**Forwarding** (Cloudflare Email Routing) receives mail on your domain via MX and relays it to a mailbox elsewhere. It has no inbox UI and no storage. Sending as your domain still goes through your real provider's SMTP. Cloudflare's separate Email Sending, now in public beta, is aimed at application mail, not personal mailboxes. The Free plan can only send to your verified destination addresses, so sending to anyone else needs Workers Paid.

---

## 4. Ecosystem and integration

| Category | Google Workspace | Apple iCloud+ | Proton Family | Microsoft 365 Family | Fastmail | Faivelo | Cloudflare |
|---|---|---|---|---|---|---|---|
| Client | Gmail web/apps, IMAP | Mail apps + iCloud.com | Proton web/app + Bridge | Outlook desktop/web/mobile | Web client, IMAP/SMTP/JMAP | Webmail, mobile app, IMAP (993) / SMTP (587) | None |
| Office | Docs/Sheets/Slides | Pages/Numbers/Keynote | None | Word/Excel/PowerPoint/OneNote | None | None | None |
| Storage | Google Drive (30 GB/user pooled on Starter) | iCloud Drive | Proton Drive, 3 TB shared on Family | OneDrive 2 TB shared across up to 6 (new subscriptions from 8 Oct 2026; 1 TB/user on older subscriptions until renewal on/after 2 May 2027) | Files storage within the plan (10 GB of 60 GB on Individual/Duo/Family and Standard; 50 GB of 150 GB on Professional) | 10 GB (Starter) to 2 TB (Business), per plan | None |
| Calendar | Google Calendar | Apple Calendar | Proton Calendar | Outlook Calendar | Fastmail Calendar (CalDAV) | **Growth and above only** | None |
| Extras | Admin/security tools | Private Relay, Hide My Email | VPN, Pass, Drive | Defender, Family Safety, Copilot (subscription owner only) | Masked Email | Transactional email, AI features in webmail, plus marketing email on Growth and above | Email security/analytics |

**Note on Faivelo's Starter plan:** it has **no calendar**. That fails my "must have" list, so I would need Growth ($10/month billed yearly) at minimum.

---

## 5. Spam filtering and rules

| Aspect | Google Workspace | Apple iCloud+ | Proton Family | Microsoft 365 Family | Fastmail | Faivelo | Cloudflare |
|---|---|---|---|---|---|---|---|
| Spam filtering | Strong ML filtering | Decent consumer filtering | Good, sometimes strict | Exchange Online backend | Excellent, customizable | "Spam and phishing screening" is claimed; no detail | Light; the destination does the work |
| Rules / filters | Powerful filters + labels | Basic rules | Powerful filters + labels | Rich Outlook rules | Sieve-based, very powerful | Not documented | Routing rules, Workers for scripting |
| Authentication | SPF/DKIM/DMARC | Mostly automatic | Full | Full | Full, easy setup | Auto-configures SPF/DKIM/DMARC | Preserves auth; SRS rewriting |

Faivelo's site says little about filtering, so I can't rank it against Fastmail or Gmail on spam. That would need a trial.

---

## 6. IPv6 and standards

I re-tested the inbound MX hosts for each provider with `dig` on December 20, 2026.

| Item | Google Workspace | Apple iCloud+ | Proton | Microsoft 365 | Fastmail | Faivelo | Cloudflare |
|---|---|---|---|---|---|---|---|
| IPv6 on MX (AAAA) | **Yes** (`aspmx.l.google.com`) | **No** (`mx01/02.mail.icloud.com`) | **No** (`mail.protonmail.ch`, `mailsec.protonmail.ch`) | **Yes** on Exchange Online business MX (`microsoft-com.mail.protection.outlook.com` has AAAA); consumer `outlook.com` MX showed **no** AAAA | **No** (`in1/in2-smtp.messagingengine.com`) | **No** (`mx.faivelo.com`, A record only) | **Yes** (`route1.mx.cloudflare.net` has AAAA) |
| Outbound SMTP over IPv6 | Yes | Not tested | No (not confirmed) | Yes on Exchange Online | No (not confirmed) | Not documented | N/A |
| DNS control | You | Limited | You | Fixed in consumer | Full | You | Cloudflare if DNS is there |

What changed from last year:

- **Apple iCloud+:** I called it dual-stack last year. I was wrong. Neither iCloud MX host has an AAAA record.
- **Microsoft 365 Family:** it's a consumer plan with no custom domain, so IPv6 only matters for Exchange Online business tenants. For mail sent to an `outlook.com` address, the MX lookup showed no AAAA. I only tested one business MX, so check your own tenant's record.
- **Proton and Fastmail:** still IPv4-only on the MX. Proton's web front ends were IPv4-only when I last wrote this, and I haven't re-tested them.
- **Faivelo:** IPv4-only MX. IPv6 isn't mentioned on the site.
- **Cloudflare:** still the only forwarding-only option with IPv6 MX. Putting it in front gives you a dual-stack edge, but the destination mailbox decides whether the last hop uses IPv6.

If you care about IPv6, **Google Workspace** is the only full-hosting option here with IPv6 inbound. Microsoft's business tier has it too, but that isn't the consumer plan. Cloudflare in front of anything else gets you an IPv6-reachable MX.

---

## 7. Costs

All US prices, taxes excluded, as listed in December 2026.

| Service | Plan | Price | Users | Storage | Notes |
|---|---|---|---|---|---|
| Google Workspace | Business Starter | **$7/user/month, annual commitment** (about $84/user/year); Google's support page lists $8.40 flexible monthly | Per user | 30 GB/user, pooled | Promotional first-year discounts exist for new customers. Last year I wrote ~$72/user/year. That is out of date. |
| Apple iCloud+ | 50 GB / 200 GB / 2 TB / 6 TB / 12 TB | $0.99 / $2.99 / $9.99 / $29.99 / $59.99 per month | Family Sharing up to 5 others | Per tier, shared | Custom Email Domain is included at every paid tier. |
| Proton Family | Family | **$299.88/year ($24.99/month billed yearly)**; $29.99/month if billed monthly. Euro list price is €287.88/year (€23.99/month billed yearly), €29.99 monthly | Up to 6 | 3 TB shared | 3 custom domains, 90 addresses. Last year I listed $240–$360. |
| Microsoft 365 Family | Family | **$129.99/year or $12.99/month** | Up to 6 | **2 TB shared across up to 6** for new subscriptions from 8 Oct 2026; older subscriptions keep 1 TB/person until renewal on/after 2 May 2027 | Copilot is bundled but licensed to the **subscription owner only**, not all six users. "Family Classic" without Copilot is a limited downgrade option for some existing subscribers, not a standard plan you can buy. Not usable with a custom domain. |
| Fastmail | Individual | $6/mo, or $5/mo billed yearly ($60/yr) | 1 | 60 GB total (50 GB mail/calendar/contacts + 10 GB files) | Custom domains included. |
| Fastmail | Duo | $10/mo, or $8/mo yearly ($96/yr) | 2 | 60 GB each (50 GB + 10 GB files) | Shared calendars and address book. |
| Fastmail | Family | $14/mo, or $11/mo yearly ($132/yr) | Up to 6 | 60 GB each (50 GB + 10 GB files) | Probably the best fit for my "6 users" case. |
| Fastmail | Business Standard / Professional | $6 / $10 per user monthly; $5 / $9 yearly | Per user | 60 GB / 150 GB total (100 GB mail + 50 GB files on Professional) | Basic ($4/$3) has 5 GB mail + 1 GB files and no custom domains of its own. |
| **Faivelo** | Starter | **$6/month, or $5/month billed yearly ($60/year)** | **Unlimited mailboxes** | 10 GB per plan | Up to 3 domains, no calendar. |
| **Faivelo** | Growth / Pro / Business | $12 / $24 / $49 monthly, or $10 / $20 / $40 per month billed yearly | Unlimited | 200 GB / 1 TB / 2 TB per plan | Unlimited domains, calendar included. |
| Cloudflare Email Routing | Free with a Cloudflare zone | Free | Per domain | None | You still need a mailbox somewhere. |

Notes on the new entry:

- Flat pricing is the whole pitch, so it looks best with many mailboxes. Its comparison page lists Google Workspace at $70/month for 10 users, which matches Google's $7/user annual price.
- The `/compare` page's footnote and table disagree on the **Microsoft 365** and **Proton** prices. Treat any vendor-written comparison as marketing and check the competitor directly. Faivelo's own prices are consistent: $6/month, or $5/month billed yearly.
- Storage is **per plan, not per mailbox**. Ten people sharing 200 GB is a different proposition than 10 × 30 GB.
- Every paid plan includes AI features (reply drafting, summaries, translation) in webmail and the CitrusMail desktop app. I couldn't find anything on whether your mail is used to train or improve them, which matters given my AI concerns above.
- I also couldn't find who operates Faivelo, where mail is stored, or any deliverability track record. The domain was registered in July 2025, so it's young. Don't move a primary domain over without a long trial and a migration backup.

---

## 8. Where Cloudflare fits

The patterns haven't changed:

- **Forwarding into Gmail, Outlook, Proton, or Fastmail.** Cloudflare handles MX and routes addresses. The real mailbox handles spam and sending.
- **Alias and catch-all front end.** Many addresses forward into one or a few real mailboxes.
- **Not a replacement for a real host.** You still need storage, search, calendar and sending somewhere else.

### One to watch: Cloudflare Email Sending

Cloudflare's [Email Sending](https://developers.cloudflare.com/email-service/) is a service of interest. It's in public beta (since 16 April 2026) and is the missing outbound half of Email Routing. You add a domain, Cloudflare sets up SPF, DKIM and DMARC, and you send through a Workers binding, a REST API or SMTP. Workers Paid includes 3,000 emails a month and charges [$0.35 per 1,000](https://developers.cloudflare.com/email-service/platform/pricing/) after that. On Workers Free you can only send to your own verified destination addresses.

It's aimed at application mail, not personal mailboxes. It has no inbox, and there's no published daily quota (new accounts start with a "conservative" one), and I found no independent deliverability data and nothing on IPv6 for outbound. See the [limits page](https://developers.cloudflare.com/email-service/platform/limits/). Pricing and limits may change before it leaves beta. **I haven't tested Email Sending at all.** Everything here comes from reading Cloudflare's public docs and blog, so treat it as unverified until someone (possibly me) sends real mail through it. Still, Routing plus Sending is the first time Cloudflare covers both directions of a domain's mail, so I'm keeping an eye on it.

One side benefit is that a Cloudflare MX in front of an IPv4-only provider like Proton or Fastmail gives senders an IPv6-reachable target.

---

## 9. Quick "best use" summary

- **Google Workspace** – Best for full business-grade hosting, collaboration, and admin for a family or small group, and the best IPv6 story of the full hosts.
- **Apple iCloud+** – Best for an all-Apple household that wants simple, cheap mail with a custom domain. Up to five domains, but weak on groups and catch-all.
- **Proton Family** – Best for privacy, encryption and Swiss jurisdiction. Limited to three domains and 90 addresses, and IPv4-only.
- **Microsoft 365 Family** – Best if you want the Office apps and 2 TB of shared storage. Not an option for a custom-domain mail setup.
- **Fastmail** – Best for power users who want standards-based email, strong filtering, and no ads. The Family plan fits a household of six.
- **Faivelo** – Worth a trial if you have many mailboxes or many domains and want one flat price. Check the calendar, storage, spam, AI and operator questions first.
- **Cloudflare Email Routing** – Best as a free front door for custom-domain addresses that forward into an existing mailbox.

---

For me, Google is still the clear winner, with the same "if the product is free, you're the product" caveat. Proton and Fastmail remain a close tie for second. Fastmail's Family plan at $132/year makes it the one I'd test first. Faivelo is interesting on price. It is a fairly new service, however, and I'd really like more information on the company background, ownership, and data privacy and curation.

_Last updated: December 20th, 2026. Added Faivelo, refreshed pricing for all providers, re-tested IPv6 on MX hosts, and corrected iCloud IPv6 and custom-domain details._

