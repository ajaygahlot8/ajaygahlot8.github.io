---
title: "My agent audits its own logs. Here is what it found"
description: "I point my personal AI agent at its own session history, cron logs and process table a few times a month. The audits found jobs failing behind an \"ok\" label, 6 GB of orphaned processes and a self-improvement loop that improved nothing."
pubDate: 2026-11-07
tags: ["hermes", "ai-agents", "reliability", "observability"]
draft: true
---

I run a personal agent, Hermes Agent, on my own machine. It answers me on chat, runs scheduled jobs and fixes things on my homelab. After a few weeks I noticed that I had no idea whether it was actually working. Things seemed fine. "Seemed fine" is what every team says the week before an incident review.

So I started doing to the agent what I would do to any system my team owns: a read-only audit, with evidence, before anyone touches anything. The twist is that the agent does the audit itself. It reads its own session database, its cron execution log, its config and the process table, then writes a report. I approve or reject each recommendation.

This post covers four of those audits and what each one found.

## The prompt

The first audit, in August, started with a prompt I would give a new SRE:

> You are an AI systems analyst auditing a Hermes Agent deployment on a single 48 GB MacBook Pro. Identify evidence-backed process improvements, automation opportunities, and system optimizations.

Two rules made it useful. It could change nothing. And every claim had to be backed by something it had run: a SQL query, a `--help` page, a line of source code, or `ps`. The report opened with "no changes were applied; every recommendation below was verified against the live CLI, source, or running processes." That sentence is the whole method.

## Finding 1: the scheduler said "ok". 64 of 85 runs had failed

The cron list showed every job as healthy. The execution log told a different story: 64 of the last 85 runs had failed, a 75% failure rate.

The list was not lying, exactly. It showed the status of the last run, and the last run of each job had succeeded, usually because I had rerun it by hand. The history was invisible unless you queried it.

The failures had separate causes, and none of them was the model being clever or stupid:

- **25 runs were skipped by a spend guard.** One job had been created before I switched my default model provider, and it was not pinned to a model. The scheduler noticed the drift and refused to run it rather than spend money on a config I had not approved. Good guard. Terrible visibility.
- **About 27 runs failed because a browser login had expired.** Two scraping jobs depended on a session cookie that lasted a few days.
- **4 runs hit HTTP 429** from a single provider during a cluster of morning jobs, with no second provider to fall back to.
- **4 runs hit an idle timeout** while waiting on a slow response.

The recommended fixes were boring: pin the job to a model, add a login pre-flight that fails early with a clear message, and add a second provider for rate limits. Boring is the point. Today the log tells a different story. Of the last 1,000 cron executions, 988 completed, 11 failed and 1 ended in an unknown state. That is on a different machine and a bigger job list, so it is not a controlled comparison, but it is the number I now look at instead of the status column.

## Finding 2: 152 processes nobody asked for

The same audit counted processes. There were 152 orphaned MCP server processes using 6.0 GB of resident memory.

The cause was multiplication. Four Hermes parent processes were running at once: the messaging gateway, a local server, a second profile and a dashboard. Each one started its own copy of the full set of 19 MCP servers, including servers that only one profile ever used. Nobody had decided to spend 6 GB on that. It was the sum of four reasonable defaults.

The fix was to stop loading servers a profile does not use. As I write this, my default profile defines 33 MCP servers and enables 2. The others are a config line away when I need them.

## Finding 3: a workspace that only grew

Agents create files. Probes, one-off scripts, scraped JSON, half-finished experiments. A week later nobody remembers which ones matter, including the agent.

I asked for a clean-up with one rule: nothing gets deleted unless it is referenced by nothing. The agent cross-checked every candidate against the cron jobs, scripts, skills, plugins and running processes. The workspace went from about 1.5 GB to 124 MB, and from 44 items at the top level to 7. The single biggest item was 1.1 GB of Python virtual environments for a transcription task that had never produced a transcript.

That rule became a standing convention. New files go into a project or topic folder, throwaway probes go into a scratch directory that prunes itself after a day, and the top level is close to empty.

## Finding 4: the self-improvement loop that improved nothing

Hermes has a background review. Every so often it forks a cheap model to look at the recent conversation and decide whether anything should be saved to memory or turned into a skill. It is the feature that makes an agent feel like it learns.

I asked how often it had run. Between 27 August and 11 September it had run 81 times on my main profile, and all 81 runs wrote nothing. Twelve of them made no model call at all. A second profile had also run 81 reviews, and those saved something 13 times.

The cause was mundane. The agent's always-loaded memory file was 97% full. A review can add an entry only if there is room. Without room it can only propose a replacement, and unattended replacements wait for my approval. I had turned those notifications off. So every review ended at a full notebook and a silent queue, and I paid for most of them.

I switched the background review off until the memory had headroom. It is still off. The memory file is at 2,199 of its 2,200 characters, which tells me the real fix is not a bigger file but a stricter rule about what earns a place in it. Most facts now go to a separate long-term store that is searched on demand, not loaded on every turn.

## Smaller findings that added up

Later audits looked at tokens rather than failures. One found that the context compressor fired three times in seven minutes in a single chat. A hard token cap I had set months earlier was triggering at about a third of the model's window, and each large tool result pushed the chat straight back over it. I removed the cap. Compression now starts at 30% of the window instead of 50%, a deliberate trade I made after reading the numbers rather than guessing.

Another found that one email skill was 51 KB and loaded often, so its rarely used commands moved into a reference file and it shrank to 18 KB. The skill-creation nudge went from every 15 turns to every 40, because most of those nudges produced nothing.

None of these is dramatic. Each one is a line of config with a measured reason next to it.

## What I learnt

- **A status that shows the last run is not a health check.** Query the history. If 64 of 85 runs failed and the dashboard says "ok", the dashboard is the incident.
- **Read-only first.** An audit that cannot change anything gets honest answers, and a report I can approve line by line is easier to trust than a fix I find later.
- **Demand evidence for every claim.** "Verified against the live CLI, source, or running processes" turned a model's opinion into something I could check in a minute.
- **Defaults multiply.** Four sensible processes times 19 sensible servers is 152 processes. Count what is actually running, not what you configured.
- **Audit the auditor.** The loop meant to improve the agent had silently done nothing for two weeks. Every automated improvement process needs its own success metric.
- **Delete by reference, not by age.** "Nothing points to it" is a safer test than "nobody has touched it lately".

I lead engineers. I still build, and this is the part of building I enjoy most: not the demo, but the week after, when you find out what the system is really doing. The agent turned out to be a decent auditor of itself, as long as I asked the questions an engineering manager would ask of any team: show me the history, show me the evidence, and show me what you would change before you change it.

<!--
Number sources (checked 2026-11-07):
- 48 GB MacBook Pro, prompt text, "no changes were applied ...", 64 of 85 failed (75%), 25 config-drift skips, ~27 expired-login failures, 4 HTTP 429, 4 idle timeouts, 152 MCP processes / 6.0 GB RSS, 4 parent processes, 19 MCP servers: state.db session 20260820_002123_3aeb7f (2026-08-20).
- 988 completed / 11 failed / 1 unknown of last 1,000 executions (2026-10-25 to 2026-11-07): live query on ~/.hermes/cron/executions.db, read-only.
- 33 MCP servers defined, 2 enabled in default profile: live read of ~/.hermes/config.yaml mcp_servers.
- 1.5 GB to 124 MB, 44 items to 7, 1.1 GB venvs: session 20260825_235338_d990b2 (2026-08-25).
- 81 reviews 27 Aug-11 Sep, all result=none, 12 with zero API calls, second profile 81 runs / 13 saves, memory 97% full: session 20260911_231411_1448e3 (2026-09-11).
- Background review still disabled: live config auxiliary.background_review.enabled = false. Memory 2,199/2,200 chars: Hermes session header 2026-11-07.
- Compaction 3 times in 7 minutes, 160k cap at about a third of the window: session 20260912_201451_de0832 (2026-09-12).
- Compression threshold 0.5 to 0.3, 51 KB to 18 KB skill, nudge 15 to 40: session 20260923_152824_028568 (2026-09-23); live config compression.threshold = 0.3, skills.creation_nudge_interval = 40.
-->
