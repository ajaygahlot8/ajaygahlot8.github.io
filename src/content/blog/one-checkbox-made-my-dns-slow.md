---
title: "One checkbox made my home DNS twenty times slower"
description: "I moved my home's DNS from NextDNS to AdGuard Home on a Raspberry Pi, then asked my AI agent to audit it. A single security setting was adding 250 to 600 ms to most uncached lookups. Turning it off took the median from 327 ms to 14 ms."
pubDate: 2026-11-07
tags: ["homelab", "dns", "adguard", "raspberry-pi", "hermes"]
draft: true
---

Nothing at home was broken. The internet worked, pages loaded, and a speed test would have looked fine. I only found the problem because I asked my AI agent to audit my DNS server and it came back with latency percentiles.

The problem was one checkbox, and the numbers before and after are the most satisfying I have measured at home.

## Why I was running my own DNS at all

I had been using NextDNS for network-wide ad and tracker blocking. Every device at home used it through the router. It is a good service, and its free tier allows 300,000 queries a month.

In October my household used 339,000. Over the limit, NextDNS keeps answering queries, but blocking, logs and filters stop until the monthly reset. So the house still had internet, just without the reason I was using NextDNS in the first place.

I already had a Raspberry Pi 4 running a few home services, so I asked my agent, Hermes Agent, to move DNS onto it. It installed AdGuard Home in Docker and copied my setup across: the allow list, the deny list, the same HaGeZi Pro blocklist I had on NextDNS, the device tracker lists, safe search and malware protection. Then it pointed the router at the Pi, and kept a public resolver as the router's second DNS so the house would survive the Pi going down.

The move had one avoidable outage. When the agent saved the router's DNS change, the router asked to reboot, and the agent's browser script answered yes on its own. The internet was down for everyone at home for about two minutes. Nothing broke, but a script confirming a reboot nobody approved is a lesson about automation, not about DNS.

## The audit

Twelve days later I asked the agent to monitor AdGuard and recommend better settings. The first pass was read-only. It changed nothing and came back with this:

- **35,100 queries a day**, **19.4% blocked**, **64% answered from cache**.
- The Pi's Wi-Fi link was fine: about -50 dBm, no packet loss, around 5 ms to the router.
- AdGuard was on the newest stable release.

And then: about a quarter of lookups were taking roughly 300 ms longer than they should.

## The checkbox

AdGuard Home has a setting called **Browsing security**. When it is on, AdGuard checks lookups against AdGuard's own reputation service before answering. From my connection that service was about 320 ms away.

The effect was large and lopsided:

- **88% of uncached lookups** took 250 to 600 ms.
- Even **28% of cache hits** took that long, because the check still ran.
- **Blocked lookups answered in 0.4 ms**, because they never got that far.

So the irony was complete: ads and trackers were answered instantly, and real websites waited.

What did the setting buy me? Over 24 hours it caught **4 domains** that my local lists had not already blocked. The HaGeZi Threat Intelligence list I was already running covers about 2 million malware and phishing domains on the Pi itself. I was paying a third of a second on most new lookups for 4 extra blocks a day.

## Everything else the audit found

The checkbox was the headline, but the rest of the report was a good tour of how a home DNS server quietly goes wrong.

- **One upstream never answered.** Quad9 was configured as an upstream, and it could not be reached from my ISP's network on any of its addresses or ports. The traceroute stopped at the ISP's second hop, so this was a routing problem, not a Quad9 outage. It produced about 2.4 errors a second in the logs. From the Pi, Cloudflare answered in 33 ms and Google in 39 ms.
- **The rate limit was being hit.** AdGuard's default limit is 20 queries a second per client. Traffic reached it in 47 seconds of the day, peaking at 26 a second from one phone, and anything over the limit is dropped without a log line.
- **The log was eating the SD card.** The container log was 457 MB and growing about 57 MB a day, mostly from those Quad9 errors. The Pi's SD card was 88% full.
- **The TV would not take no for an answer.** It asked for one blocked logging domain 1,002 times in a day, because blocked answers were cached for only 10 seconds.
- **Some devices skipped AdGuard entirely.** The router was handing out the Pi and a public fallback resolver. Apple devices were upgrading the fallback to encrypted DNS, which AdGuard cannot see. Three of them looked up its address between 462 and 534 times each in a day. My Linux desktop had the fallback set by hand, so it had no ad blocking at all.

The agent also made one mistake worth admitting. It named the wrong ISP in its first report because it guessed from the Wi-Fi network's name. It corrected itself in the second. The Quad9 finding did not depend on the name, so it stood.

## The changes

I approved everything except the router change, which needs me to sign in and restarts the router. The agent:

- turned **Browsing security off**;
- replaced Quad9 with **Cloudflare and Google**, kept parallel queries, added a backup resolver and cut the upstream timeout from 10 seconds to 5;
- turned the **rate limit off**, which AdGuard's own documentation says is safe when port 53 is not reachable from the internet, and it is not;
- raised the time devices remember a block from **10 seconds to 300**, accepting that an unblock now takes up to five minutes to reach every device;
- set **log rotation** on the container, which freed 0.5 GB and took the SD card from 88% to 86% full;
- kept **7 days of statistics** instead of 1, so I could compare before and after.

Restarting the container took DNS down for 22 seconds. It did that while the router was still handing out the fallback resolver, so devices had somewhere to go.

## Before and after

One hour of real household traffic after the change:

| | Before | After |
|---|---|---|
| Uncached lookups, median | 327 ms | **14 ms** |
| Uncached lookups, slowest 1% | 1,044 ms | **84 ms** |
| Cached lookups, slowest 1% | 906 ms | **4 ms** |
| Lookups slower than 200 ms | about 26% | **4 of 2,997** |
| AdGuard error log lines | about 2.4 a second | **1 in the hour** |

The median uncached lookup got about 23 times faster, and the slowest 1% of cached lookups went from nearly a second to 4 ms.

## The decision I have not made yet

The router still hands out the public fallback as its second DNS. That is a real trade-off, not a loose end.

- **Keep the fallback** and the house survives the Pi dying, but some devices will keep using it and skip ad blocking.
- **Remove it** and every lookup goes through AdGuard, but when the Pi is down, the whole house has no DNS.

I have not picked one yet. A single Raspberry Pi on an SD card is not hardware I would call highly available, which argues for the fallback. Silent bypasses argue against it. Either way, it is now a choice I can see, not a side effect I discovered in a log.

The agent saved the audit as a reusable skill, so the next check runs the same queries and compares against these numbers instead of starting from scratch.

## What I learnt

- **Measure the tail, not the speed test.** The problem lived in DNS latency percentiles, which no speed test shows.
- **Every safety feature has a latency budget.** Browsing security cost hundreds of milliseconds on most new lookups to catch 4 domains a day that a local list mostly covered. Know what each layer costs and what it catches.
- **Check that every upstream actually answers.** A dead upstream does not fail loudly. It fills your logs and your disk.
- **Defaults are someone else's trade-offs.** The rate limit, the block cache time and the stats window were all sensible for someone. None of them fitted my house.
- **Read-only first, then change, then measure.** The before-and-after table is only possible because the first pass changed nothing.
- **Never let a script confirm a reboot.** Two minutes of downtime is cheap. The habit is not.

I lead engineers. I still build, and the homelab is where I relearn the lessons I would expect from my team at work: observability before opinions, and one measured change at a time.

<!--
Number sources (checked 2026-11-07):
- NextDNS free tier 300k/month, 339k used, behaviour over the limit, HaGeZi Pro and lists copied, router reboot auto-confirmed (~2 minutes down), public fallback as second router DNS: state.db session 20261012_144325_7ec8cd (2026-10-12).
- 35.1k queries/day, 19.4% blocked, 64% cached, -50 dBm / no loss / ~5 ms, latest stable, ~300 ms on about a quarter of lookups, ~320 ms to the reputation service, 88% uncached and 28% cached at 250-600 ms, 0.4 ms for blocked, 4 extra domains in 24 h, ~2M-domain Threat Intelligence list, Quad9 unreachable (traceroute stops at ISP second hop), ~2.4 errors/s, Cloudflare 33 ms / Google 39 ms, rate limit 20/s reached in 47 s peaking at 26/s, log 457 MB +57 MB/day, SD 88%, 1,002 requests for one blocked domain, block TTL 10 s, 462-534 lookups from three Apple devices, fallback set by hand on the Linux box, timeout 10 s to 5 s: session 20261024_033325_a17bd9, first report.
- Before/after table (327/1,044 to 14/84 ms; 906 to 4 ms; ~26% to 4 of 2,997; ~2.4/s to 1 in the hour), 0.5 GB freed, SD 88% to 86%, 22 s DNS outage on restart, 300 s block memory, 7-day stats, wrong ISP corrected, router change pending, skill saved: same session, second report.
- 327 / 14 = 23.4x ("about 23 times"; title says "twenty times").
- Skill file exists: ~/.hermes/skills/productivity/adguard-home-audit/SKILL.md (dated 2026-10-24).
-->
