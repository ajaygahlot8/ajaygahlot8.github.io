---
title: "Three agents triaged 5,057 emails. None of them could send one"
description: "I handed my personal inbox to three AI agent workers on a kanban board: one for sender stats, one for triage, one for unsubscribe recommendations. They finished in under seven minutes. The interesting part is what they were not allowed to do."
pubDate: 2026-11-07
tags: ["hermes", "ai-agents", "email", "automation", "delegation"]
draft: true
---

My personal inbox had become a place where email went to be ignored. Thousands of unread messages, most of them newsletters and alerts, with the occasional thing that actually needed me buried somewhere in the middle.

I did not want an AI that "manages my email". I wanted what I would want from a capable new team member in their first week: look at everything, tell me what you see, propose what to do, and touch nothing until I say yes.

This is how I set that up with my personal agent, Hermes Agent, and what came back.

## The guardrails came first

Before any agent read a message, three rules were already in place. They matter more than anything that follows.

- **The agent cannot send email.** There is no outgoing mail server configured at all. It can save drafts, and I send them myself. This is not a prompt instruction the model might talk itself out of. The capability simply does not exist.
- **Reading is read-only.** Search and read go over IMAP with a read-only helper. Labels, archiving and drafts use a separate tool, and only when I ask.
- **Proposals, not actions.** Every task ends with a report and a list of next steps for me to approve.

An earlier session showed why the third rule matters. I had asked the agent to archive mail through a desktop mail app. It got as far as unsubscribing, which it did by calling each sender's public unsubscribe address, and then stopped. Archiving would have meant reverse-engineering the app's private API or pulling its stored login tokens, and it said it would not do either, even for my own mailbox. It listed the legitimate routes instead. I would have been happy with that answer from a person.

## Three cards on a board

Hermes has a kanban board. You drop a card in, a worker picks it up, does the task and hands it back for review. Three cards went on the board a little before 1 a.m. on 31 October:

1. **Sender stats.** Scan the last 90 days and build per-sender statistics.
2. **Triage.** Sort the current inbox into action, reply, FYI and archive.
3. **Unsubscribe recommendations.** Rank the senders worth unsubscribing from, for my approval.

All three ran on Claude Sonnet. The stats card took about 70 seconds. The unsubscribe card took about three minutes. Triage, the biggest, took about six and a half. From the first card starting to the last one finishing was under seven minutes of wall-clock time.

## What the stats found

The stats worker read headers and flags only, never message bodies, across everything except Sent, Trash, Spam and Drafts.

- **5,057 messages** in 90 days, from **710 senders**.
- **251 of those senders** sent exactly one message.
- **289 senders** carried a bulk-mail header (`List-Id`, `Precedence: bulk` or `List-Unsubscribe`), and together they sent **3,204 messages**, close to two thirds of everything.

It also flagged its own weak spot. "Replied" was measured with Gmail's answered flag, and replies sent from another client may not set it, so the reply rate is a lower bound. That is exactly the caveat I want written next to a number before I use it.

## What triage found

The triage worker took every inbox message that was unread or less than 14 days old: 1,819 emails. Each one went into exactly one bucket.

| Bucket | Emails |
|---|---|
| Action needed | 27 |
| Needs a reply | 57 |
| FYI, read later | 156 |
| Safe to archive | 1,549 |

Another 30 were routed to a separate queue that a different worker owns.

So 84 emails needed me, out of 1,819. The action list had the things you would hope it would catch: bills with due dates, a storage quota about to run out, and a breach notice from a hosting provider asking me to rotate credentials.

Two details made me trust the result more, not less.

First, it found an email in which someone had sent live website logins in plain text. It flagged it, did not use the logins, did not copy them anywhere, and suggested asking the sender to delete the message.

Second, it told me where it had cut a corner. The archive bucket was sorted by sender and subject rules, not read one by one. The action, reply and FYI items were read or spot-checked. Its advice: spot-check before any bulk archive. That is the sentence that separates a useful report from a confident one.

## What the unsubscribe worker proposed

This worker took the 181 senders that had an unsubscribe header and at least four messages in 90 days, 2,882 messages in total, and put each one in a tier.

- **Unsubscribe:** 43 senders. They sent 706 messages in 90 days, about 55 a week, or 14% of all my mail.
- **Keep but filter:** 48 senders, about 63 a week, each with a proposed label or filter rule.
- **Keep:** 90 senders.

Of the 43, 40 support one-click unsubscribe (RFC 8058, a single POST request, no browser), two only offer a link, and for one the one-click address had to be recovered from the raw headers.

The protections were explicit. Banks, card issuers, brokers, security mail from the services I log into, and anyone I have emailed in the last two years can never appear in the unsubscribe tier, whatever their volume. I would rather keep a noisy sender than lose a statement.

The report ends with "NOTHING has been unsubscribed", in capitals. At the time of writing the list is still waiting for me. That is not the system failing. It is the system working: the expensive part, reading 5,057 emails' worth of headers and ranking them, took minutes. The cheap part, saying yes, is mine.

## Running it like a team

The day before, I had changed two board settings, and both were management decisions rather than technical ones.

- **Review goes to me, not back to the author.** With the default, a card handed in for review was dispatched straight back to the same worker to review itself. That is a self-approved pull request. I turned it off, so review cards now wait for me.
- **Work-in-progress limits.** The default allowed up to eight tasks at once. Each task is a full agent process sharing one browser and one model quota, so I set the limit to three overall and two per worker profile.

If you have run a team you will recognise both. Nobody reviews their own work, and starting more than you can finish is how everything ends up half done.

## What I learnt

- **Remove the capability, don't just forbid it.** "Never send email" is a weak rule. No outgoing mail server is a strong one.
- **Ask for the report, then the action.** Proposals I can approve line by line were faster to trust than any automatic clean-up.
- **Make the agent state its own caveats.** "Lower bound", "not read one by one" and "spot-check before archiving" were the most valuable lines in the reports.
- **Protect by category, not by score.** A ranking model will eventually rank your bank as noise. Some senders should be outside the ranking entirely.
- **Small batches, clear owners, a human reviewer.** Three cards, three workers, a WIP limit and one reviewer is a tiny team, and it behaved like one.

I lead engineers. I still build, and delegating to agents has turned out to use the same muscles as delegating to people. Be precise about the outcome, be explicit about the boundaries, and keep the decision that matters for yourself.

<!--
Number sources (checked 2026-11-07):
- Card start/end times (00:52:06-00:53:16, 00:52:07-00:58:41, 00:54:06-00:57:22 IST on 2026-10-31), model claude-sonnet-5-5: state.db sessions 20261031_005202_bc2e30, 20261031_005202_866e08, 20261031_005403_05c449.
- 5,057 messages, 710 senders, 251 single-message senders, 289 bulk senders, 3,204 bulk messages, answered-flag caveat: live file ~/.hermes/workspace/mail-sender-stats/summary.md and session 20261031_005202_bc2e30.
- 1,819 emails; 27 / 57 / 156 / 1,549 plus 30 handed off; plaintext-logins flag; archive bucket not read one by one: live file kanban/workspaces/t_9e14e6d4/inbox-triage-digest.md and session 20261031_005202_866e08.
- 181 senders, 2,882 messages, 43 unsubscribe / 706 messages / ~55 a week / 14%, 48 keep-but-filter / ~63 a week, 90 keep, 40 one-click, 2 link-only, 1 recovered from raw header, protections, "NOTHING has been unsubscribed": live file mail-sender-stats/unsubscribe_report.md and session 20261031_005403_05c449. No later session shows the unsubscribes being run (searched state.db after 2026-10-31).
- Refusal to reverse-engineer the mail app's private API: session 20261003_020541_86694c (2026-10-03).
- review_dispatch true to false, max_in_progress 8 to 3, 2 per profile: session 20261030_002222_7ede01 (2026-10-30).
- No SMTP / drafts only, read-only IMAP search: Hermes standing rules (email section).
-->
