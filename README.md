# System Design — Claude Code Skill

A [Claude Code](https://docs.claude.com/en/docs/claude-code) **skill** that puts system-design interview frameworks at your fingertips while you work. Ask a question or name a system, and the skill loads the right frameworks and reasoning on demand.

> **Study aid, not a substitute for the book.** The concepts, frameworks, and worked system designs originate from Alex Xu's **_System Design Interview — An Insider's Guide_ (Vol. 1 & 2)**. If you find this useful, **buy the books** and support the author: **https://bytebytego.com**.

## What it does

- **Core frameworks load instantly** — the 4-step interview method, back-of-envelope estimation, CAP + quorum, consistent hashing, fanout (write/read/hybrid), rate-limiting algorithms, money/correctness patterns, queues & streaming.
- **Topics load on demand** — ask about `consistent hashing`, `exactly-once`, `geohash`, etc., and the skill routes to the relevant chapter summary before answering.
- **Whole-system walkthroughs** — "design a URL shortener / chat system / payment system" runs the 4-step method against the right material.
- **Supporting references** — glossary, trade-off patterns, and a decision cheatsheet.

## Install

Copy the skill into your Claude Code skills directory:

```bash
cp -r .claude/skills/system-design ~/.claude/skills/
```

Or keep it project-local under `.claude/skills/` in any repo. Then invoke it in Claude Code with `/system-design` (or just ask a system-design question).

## Usage examples

```
explain consistent hashing
push vs pull for a feed with celebrities?
design a rate limiter
walk me through designing a payment system
ch11
what chapters do you have?
```

## Scope & limits

Interview-altitude reasoning and the trade-offs behind it — **not** production configuration. For real builds, pair the patterns here with current vendor documentation (Redis, DynamoDB, Kafka, AWS, etc.) for exact APIs, limits, and pricing.

## Attribution & copyright

All system-design **concepts and frameworks** are the intellectual property of **Alex Xu** (Vol. 2 with Sahn Lam) and ByteByteGo. This repository contains independently written summaries and structuring intended as a personal/educational study companion under fair-use principles. It does **not** include the book's text verbatim, its figures, or its diagrams.

If you are a rights holder and have a concern, please open an issue or contact the maintainer — I will respond promptly and remove anything on request.

See [NOTICE](NOTICE) for the full attribution and [LICENSE](LICENSE) for the terms covering the skill's original scaffolding and code.
