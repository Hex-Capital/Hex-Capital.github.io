# Tesser -- AGI Evaluation

**Action:** Pass  
**Evidence confidence:** Medium

### Company case

Tesser sells isolated development environments for running tests, builds, and dev servers across parallel coding-agent worktrees. The company describes laptop CPU contention and port conflicts, and its CLI addresses both by syncing each worktree to a snapshot-backed VM and forwarding ports to localhost. The memo documents that EC2 capacity or quota refusals can block launches, but leaves open how often teams encounter those refusals, how long they wait, and whether equivalent environments are readily available. Tesser’s support for hosted VMs, customer AWS accounts, and Linux hardware gives it several ways to route around local limits. The evidence supports a developer workflow improvement and leaves scarcity of the underlying execution capacity unestablished. (The Idea, Key Risks)

The prior workflow runs each branch’s services, tests, and builds on a shared laptop. Moving that work to preconfigured VMs could save setup and coordination time. The memo identifies no previously excluded buyer or development cadence that becomes economical through AI, and reports no change in cost per successful build or test. Tesser supplies a distinct execution environment even if buyers have access to comparable coding models, but that alone leaves the economic threshold for a newly viable use unproven. Both AGI paths score zero, which triggers Pass. (The Idea, Market & Traction)

For the existing developer-tools business, per-worktree sync and manifest-based service routing could create migration work once teams encode their workflows. That switching cost is inferred, and competing products already offer overlapping capabilities. The reported v1.0 release and the founders’ relevant engineering work support seed-stage execution credit, with launch reliability still open. The memo reports launch attention but gives no evidence of trials, paid use, or repeat usage. Published prices establish what Tesser charges. Utilization and delivery costs remain unknown, leaving contribution on the next unit unverified. (Defensibility, Market & Traction, Founders & Team, Key Risks, The Idea)

### Countercase

Rising coding-agent adoption could make ready-to-run environments for parallel builds and tests a constraint. The memo reports that the share of GitHub pull requests starting from an agent draft rose from 17% to over 40%, and Tesser reports roughly three-second VM startup from a prepared snapshot. If that adoption translates into more simultaneous worktrees, fast startup and automatic service routing could keep teams from queuing work. The adoption data does not measure concurrent execution demand, and the startup claim leaves performance under sustained load and buyer procurement delays unresolved. The countercase does not clear the building-blocks gate. (Market & Traction, Defensibility, Key Risks)

### Dimension Scores

| Criterion | Score |
|-----------|-------|
| Building blocks of superintelligence | 0/50 |
| Industry enabled by superintelligence | 0/50 |
| Durable value capture | 6/20 |
| Customer demand | 4/15 |
| Team and execution | 7/10 |
| Scale economics | 2/5 |

**Total Score: 19/150** (Strong Pass)

### Decisive diligence question

Can a representative engineering team use Tesser to sustain parallel agent builds and tests at a concurrency it cannot obtain on the required timeline through its existing setup or credible alternatives? A pilot measuring queue time and successful runs at the same target concurrency, backed by evidence of how long alternatives take to provision, would answer it. If Tesser reliably clears a material capacity shortfall, move to Reach out. If comparable capacity is readily available and Tesser mainly saves setup time, retain Pass.
