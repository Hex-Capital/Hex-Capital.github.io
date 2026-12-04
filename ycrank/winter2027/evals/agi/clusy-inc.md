# Clusy Inc. -- AGI Evaluation

**Action:** Watch  
**Evidence confidence:** Medium

### Company case

Fluid’s building-blocks case is that interruptible GPUs can supply more usable training time for long, stateful Python jobs. Reclamation can erase hours of progress, and a job that outgrows its GPU may need to move to another machine. AWS’s addition of Spot-eligible GPUs shows that teams have more hardware they could use if they can recover reliably. Clusy’s own benchmark reported moving a running job from AWS Spot to Lambda and back with zero steps lost. The seed-stage inference is that more training jobs would increase demand for GPU hours that teams can use without sacrificing completed work. The memo demonstrates a way to recover that work in a defined setting and leaves the scarcity of economically equivalent capacity unverified. (The Idea, Market & Traction)

The industry-enabled path scores zero. Fluid reduces the compute cost of an existing training workflow. The memo establishes neither a previously excluded buyer or use made viable by AI nor a reduction in the cost of AI-delivered labor. (The Idea, Market & Traction)

Application-level state reconstruction gives Clusy a specific technical advantage today. Broader runtime coverage could strengthen it, though incumbent snapshot tooling and the lack of a documented structural barrier limit confidence in durable pricing power. Clusy reports more than 2,000 Portal jobs, and Zilix’s CEO describes using the earlier Notebook for post-training. That supports early usage, with paid conversion and repeat Fluid demand still unverified. The team shipped the standalone runtime and brings relevant distributed-training checkpoint experience. Dependable recovery across production workloads remains open. (Defensibility, Market & Traction, Founders & Team, Key Risks)

Using 41% gross compute savings as a scenario assumption from Clusy’s reported spot cohort, a Team customer would need about $2,930 in equivalent monthly on-demand spend to cover the $1,200 monthly fee before migration, failures, or operator time. The savings hurdle is higher for a buyer already using spot with checkpoints. Cloud usage is billed separately, and the memo supplies no Clusy-side delivery costs to establish contribution economics. (The Idea, Market & Traction)

### Countercase

Existing checkpoints may recover enough work at lower total cost for the buyers Fluid targets. SkyPilot, Modal, and Anyscale already offer checkpoint-based recovery. Fluid can miss the window for a durable checkpoint, open sockets and native execution can block migration, and the founders observed changed model outputs after a GPU swap despite preserving stored state. Those limits make the on-demand savings comparison insufficient for outreach. The demonstrated handoff supports a concrete mechanism, keeping Clusy at Watch. (The Idea, Market & Traction, Key Risks)

### Dimension Scores

| Criterion | Score |
|-----------|-------|
| Building blocks of superintelligence | 23/50 |
| Industry enabled by superintelligence | 0/50 |
| Durable value capture | 8/20 |
| Customer demand | 6/15 |
| Team and execution | 7/10 |
| Scale economics | 2/5 |

**Total Score: 46/150** (Neutral)

### Decisive diligence question

Can a paying Fluid customer complete a recurring training workload on interruptible GPUs at a lower fully loaded cost per successful run than with its existing checkpoint setup? A customer-verified comparison across repeated runs with actual interruptions would move the action to Reach out if savings hold after the subscription fee, migration overhead, failed runs, and operator time, while meeting the buyer’s numerical tolerances.
