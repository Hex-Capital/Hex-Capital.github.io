# Fluid -- AGI Evaluation

**Action:** Watch  
**Evidence confidence:** Medium

### Company case

Fluid’s Winter 2027 case is a building-blocks investment in usable GPU time for long, checkpoint-compatible Python training and fine-tuning jobs. More deployments of these workloads would increase demand for GPU time that can carry a job to completion. Engineers can pay on-demand rates or maintain their own checkpoints. Fluid’s SOMA runtime captures and validates live Python state so a supported job can resume on a compatible machine across clouds. The founders report more than 2,000 Python jobs and average compute savings above 41% for reported production spot jobs versus equivalent on-demand machines. That supports a practical way to use interruptible capacity. The remaining assumption is that compatible replacement GPUs are available when jobs need them and that buyers face a recurring capacity constraint at their required budget and deadline. The memo gives no buyer procurement evidence that establishes that constraint. (*The Idea*, *Market & Traction*, *Key Risks*)

The industry-enabled path scores zero. The mechanism is software-based state recovery for an existing training workflow. The memo identifies no previously excluded buyer or use made viable by AI lowering the cost of delivering a distinct outcome. (*The Idea*, *Market & Traction*)

Fluid’s in-house migration engine gives it specific operating know-how, with pricing durability still untested. The shipped runtime and the founders’ checkpointing work support seed-stage execution credit. A named customer describes faster post-training on the predecessor Notebook product, while paid Fluid adoption and repeat demand remain unverified. The scale economics bridge is revenue per completed hosted job less GPU time, checkpoint and transfer overhead, and failed recovery costs. Listed rates and reported compute savings leave contribution per completed job unresolved. (*Defensibility*, *Founders & Team*, *Market & Traction*, *Key Facts*, *Key Risks*)

### Countercase

Application checkpoints may already let Fluid’s target buyers finish jobs on spot capacity within budget and on time. SkyPilot offers that recovery path, and AWS added single-H100 Spot capacity. Fluid also publishes its research code, and its own migration path can fail on unsupported live state or short reclaim warnings. The savings comparison uses on-demand machines as the baseline, leaving the strongest substitute untested. The reported runs support a concrete mechanism, while that unresolved substitution question warrants Watch. (*Market & Traction*, *Defensibility*, *Key Risks*)

### Dimension Scores

| Criterion | Score |
|-----------|-------|
| Building blocks of superintelligence | 22/50 |
| Industry enabled by superintelligence | 0/50 |
| Durable value capture | 8/20 |
| Customer demand | 6/15 |
| Team and execution | 7/10 |
| Scale economics | 2/5 |

**Total Score: 45/150** (Neutral)

### Decisive diligence question

Can Fluid reliably finish a buyer’s recurring fine-tuning jobs within its budget and deadline when its best available checkpoint-based setup cannot? Move to Reach out if a buyer-run comparison across repeated jobs and actual spot interruptions shows that Fluid meets both thresholds after counting checkpoint maintenance, retries, and failed jobs. Keep Watch if the comparison leaves that advantage unresolved.
