# Cloudfield -- AGI Evaluation

**Action:** Pass  
**Evidence confidence:** Low

### Company case

Cloudfield addresses coordination for engineering teams already running coding agents in parallel. The company describes giving each session its own VM and Git branch, with live handoffs and messaging when agents edit overlapping files. Sandbox adoption has risen, and the memo identifies several sandbox providers. That establishes a growing workload, but the memo documents no shortage of usable environments, procurement delays, or performance limits that Cloudfield’s design would relieve. The building-block path scores zero. (The Idea, Market & Traction)

The company says teams coordinate overlapping changes manually and reports using Cloudfield internally. The memo gives no example of a team, task, or cadence that was previously uneconomic and became viable with Cloudfield. It also gives no comparison of coordination labor or cost per successful merge. The supported case is improved coordination for an existing workflow, so the industry-enabled path also scores zero. Both zeros trigger Pass. (The Idea, Market & Traction, Key Risks)

The GPL-licensed runtime and native platform overlap make value capture vulnerable to substitution. Repository notes and session history could raise switching costs, but that remains an inference. The observed 19 stars and four forks show interest, with no documented external trial or buyer commitment. The shipped desktop and Android artifacts demonstrate execution, while reliable conflict resolution at customer scale remains unverified. Users bear infrastructure and agent costs today, and the planned managed offering has no published pricing or delivery-cost data. (Defensibility, Market & Traction, Key Risks, Key Facts)

### Countercase

Cloudfield’s live handoffs and cross-agent messaging across third-party coding tools could make sustained parallel work viable for teams whose review and conflict-resolution workload currently limits concurrency. A shared coordination layer could still matter when teams have access to similarly capable models. The product design and reported internal use make that scenario plausible, but they do not establish that an external team crossed an economic threshold. The Pass gate still applies. (The Idea, Market & Traction, Key Risks)

### Dimension Scores

| Criterion | Score |
|-----------|-------|
| Building blocks of superintelligence | 0/50 |
| Industry enabled by superintelligence | 0/50 |
| Durable value capture | 4/20 |
| Customer demand | 4/15 |
| Team and execution | 6/10 |
| Scale economics | 2/5 |

**Total Score: 16/150** (Strong Pass)

### Decisive diligence question

Can an external team sustain a parallel coding cadence it previously ruled out on cost using Cloudfield? A paid pilot comparing Cloudfield with native isolated worktrees at comparable model capability would answer it if the team repeatedly met its affordability threshold on fully loaded cost per accepted merge, including compute, review, conflict resolution, and rework. That result would change the action to Reach out.
