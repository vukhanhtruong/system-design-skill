# Chapter 3: A Framework For System Design Interviews

## Core Idea
A system design interview is a collaborative problem-solving simulation, not a quiz — navigate it with a disciplined 4-step framework: scope the problem, propose a high-level design, deep-dive into critical components, then wrap up.

## Frameworks Introduced
- **4-Step System Design Framework**:
  - When to use: any open-ended system design interview question.
  - How:
    1. **Understand the problem & establish scope** — ask clarifying questions, document assumptions; don't jump to solutions.
    2. **Propose high-level design & get buy-in** — draw box diagrams, do back-of-the-envelope math, walk through use cases, treat the interviewer as a teammate.
    3. **Design deep dive** — prioritize the critical components, discuss bottlenecks, balance detail (no over-engineering).
    4. **Wrap up** — recap decisions/trade-offs, identify bottlenecks, propose enhancements (e.g., 1M→10M users, error handling).

## Key Concepts
- **Design scope**: the agreed boundary of features and scale the system must handle.
- **Clarifying questions**: questions resolving ambiguity (most important features, scale, platform, constraints).
- **High-level design (blueprint)**: box diagram of clients, APIs, DBs, caches, CDNs.
- **Buy-in**: interviewer agreement on the high-level design before diving deeper.
- **Deep dive**: focused exploration of the components most central to the problem.
- **Bottleneck**: the limiting component that caps scale or performance.
- **Trade-off**: an explicit choice balancing competing goals (latency vs consistency, cost vs reliability).

## Mental Models
- Treat the interviewer as a collaborator, not an examiner — iterate the design together.
- Think "scope before solution": every minute clarifying requirements saves wasted design.
- Use back-of-the-envelope math early to prove the high-level design survives the stated scale.
- Prioritize depth where it counts — go deep on the component the problem hinges on (e.g., hash function for a URL shortener), not everything.

## Anti-patterns
- **Premature solutions**: designing before understanding requirements leads to wrong systems.
- **Going silent**: not narrating your thought process hides your reasoning from the interviewer.
- **Over-engineering**: unnecessary complexity / gold-plating instead of practical, scalable choices.
- **Unbounded deep dives**: spending all the time on a non-critical component.

## Reference Tables

Suggested time allocation (45-minute interview):

| Step | Activity | Time |
|---|---|---|
| 1 | Understand problem & scope | 3–10 min |
| 2 | High-level design & buy-in | 10–15 min |
| 3 | Design deep dive | 10–25 min |
| 4 | Wrap-up | 3–5 min |

Dos and Don'ts:

| Do | Don't |
|---|---|
| Ask clarifying questions | Design before understanding requirements |
| Communicate your thinking continuously | Go silent |
| Iterate with the interviewer | Treat it as a solo exam |
| Show flexibility / alternatives | Lock into one approach |
| Focus on critical components | Over-engineer |

## Worked Example
**Design a news feed system.**
Step 1 — clarify: mobile/web/both? max friends per user? media (images/video)? sort order (reverse chronological)?
Step 2 — high-level: split into two flows — (a) **Feed Publishing Flow**: write a post to DB and populate friends' feeds; (b) **Feed Retrieval Flow**: aggregate and display friends' posts in reverse chronological order. Validate with back-of-the-envelope QPS/storage.
Step 3 — deep dive: examine fan-out on publish, caching of feeds, retrieval aggregation, and bottlenecks.
Step 4 — wrap up: recap the two flows, discuss scaling from 1M to 10M users and handling server/network failures.

## Key Takeaways
1. Follow the 4 steps in order; don't skip scoping.
2. Get explicit buy-in on the high-level design before deep-diving.
3. Narrate continuously — communication is being evaluated.
4. Spend depth on the component the problem hinges on.
5. Close by recapping trade-offs and proposing concrete enhancements.

## Connects To
- **Ch 2**: the back-of-the-envelope math used in Step 2 buy-in.
- **Ch 1**: the scaling steps you propose during deep dive and wrap-up.
- **Ch 4 / Ch 6**: those chapters apply this exact 4-step structure to concrete designs.
