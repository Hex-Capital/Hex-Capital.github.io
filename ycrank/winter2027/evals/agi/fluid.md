# Fluid -- AGI Evaluation

**Action:** Watch  
**Evidence confidence:** Medium

### Company case

Fluid has a supported building-blocks mechanism for long-running Python training jobs that can resume on compatible GPUs. These jobs need affordable GPU hours that translate into completed training. Cloud preemption can erase progress, so engineers periodically checkpoint or pay for on-demand capacity. Fluid’s runtime reconstructs supported Python and file state on another machine and keeps the source running if a planned handoff fails. If training volume grows among teams that depend on spot pricing, reliable migration could make more of the existing spot pool usable. That assumes compatible replacement GPUs are available when needed. (The Idea, Key Risks)

The founders report more than 2,000 Python jobs and average compute savings above 41% for the reported spot-job cohort versus equivalent on-demand instances. That supports early feasibility. The memo leaves open whether teams face a persistent shortage of usable GPU hours and whether Fluid improves cost per completed job over conventional spot checkpointing. The industry-enabled path scores zero because the memo describes infrastructure that reduces the cost of an existing training workflow. It identifies neither an AI-driven reduction in delivery labor nor a previously excluded buyer or use that became viable. (The Idea, Market & Traction)

The shipped runtime and the founders’ distributed-training and migration work support execution credit. The in-house engine provides specific operating know-how, though documented alternatives and state compatibility limits leave its durability untested. Existing checkpoint workarounds establish buyer need, while the runtime job count leaves paid adoption and repeat use unresolved. Posted GPU and subscription prices establish how Fluid charges, but the memo gives no cost basis for the next paid GPU job after capacity, failed transfers, and runtime credits. (Defensibility, Founders & Team, The Idea, Market & Traction, Key Facts, Key Risks)

### Countercase

Conventional spot checkpointing may already get the same jobs done at a comparable cost. SkyPilot restores application checkpoints, and Fluid’s reported savings use on-demand instances as the benchmark. Sudden Azure reclamation can still erase progress since the last checkpoint, while open sockets and running threads limit which sessions Fluid can move intact. These gaps warrant Watch. Evidence that existing recovery tools readily meet the same cost and completion requirements across the compatible workload would remove the remaining AGI path and trigger Pass. (Market & Traction, Key Risks)

### Dimension Scores

| Criterion | Score |
|-----------|-------|
| Building blocks of superintelligence | 20/50 |
| Industry enabled by superintelligence | 0/50 |
| Durable value capture | 9/20 |
| Customer demand | 6/15 |
| Team and execution | 7/10 |
| Scale economics | 2/5 |

**Total Score: 44/150** (Pass)

### Decisive diligence question

Can Fluid repeatedly complete a buyer’s long-running training jobs within a budget and deadline that conventional spot checkpointing misses? A paid pilot on matched jobs through actual preemptions would move the action to Reach out if Fluid meets both limits after accounting for its fees, transfer time, retries, and lost work. (The Idea, Market & Traction, Key Risks)
