# Clusy Inc. -- Exit Evaluation

**Action:** Watch  
**Evidence confidence:** Low

### Company case

Fluid’s strongest route is a strategic sale to a GPU execution platform such as Modal. Owning Fluid could let a platform recover more interrupted training jobs on lower-cost spot capacity while preserving live Python state. Clusy reports more than 2,000 jobs on Portal and average compute savings above 41% in its spot cohort versus equivalent on-demand machines. That result supports the potential value of spot recovery. The incremental savings over a platform’s existing checkpoint workflow remain unmeasured. (*The Idea*, *Market & Traction*)

The memo records a standalone launch and a Dedicated deployment option. Those make a software acquisition plausible, with IP ownership, license assignments, and any required customer consents still unverified. Clusy’s own AWS Spot–Lambda round trip reportedly lost zero steps. A paid production pilot on a platform’s distributed workloads is a plausible next milestone, though the memo leaves its budget and funding open. Posted subscription prices establish an offer, and the memo provides no realized revenue, transaction comparables, or buyer pricing to support an exit valuation. It supplies no evidence for an independent liquidity route. (*The Idea*, *Market & Traction*, *Key Risks*, *Key Facts*)

The benchmark assumes a $500,000 check at a $10 million post-money valuation, with 5% ownership diluted to 3% and no follow-ons. A 5× gross cash return within eight years requires $2.5 million to the holder, or about $83.3 million in distributable equity value at 3%. The sale cases below are illustrative sensitivities. Both assume $5 million in net debt and other deal adjustments, a full cash sale within eight years, eligibility to sell the entire stake, and a pro rata waterfall with no separate senior preference deduction.

| Scenario | Enterprise value to distributable equity | Cash to holder |
|---|---|---|
| Modest sale | $50M less $5M = $45M | $1.35M (2.7×) |
| Strong sale | $100M less $5M = $95M | $2.85M (5.7×) |
| Prolonged private | Continued operation with cash reinvested and no share purchase or distribution | $0 realized within eight years |

Under those assumptions, the sale needs about $88.3 million in enterprise value. At 2% ownership, even the strong case pays only $1.9 million. The memo leaves both the realizable price and the actual holder terms open.

### Countercase

A platform could meet enough of its customers’ needs with existing checkpoints and snapshot tooling. Fluid can also fail to move jobs with open sockets or native execution, and the founders observed changed model outputs after one cross-GPU move despite preserving stored state. These limits could shrink the workloads for which buying Fluid beats extending existing tooling. The memo leaves buyer economics unresolved, so neither a structural block nor a supported price ceiling triggers Pass. (*The Idea*, *Defensibility*, *Key Risks*)

### Dimension Scores

| Criterion | Score |
|-----------|-------|
| Counterparty rationale or source of cash | 18/30 |
| Plausible investor proceeds | 8/30 |
| Milestones and capital needed | 12/20 |
| Transaction feasibility | 6/10 |
| Independent alternatives | 2/10 |

**Total Score: 46/100** (Neutral)

### Decisive diligence question

Would a GPU platform’s paid production pilot show enough incremental value over its existing checkpoint workflow to justify buying Fluid at a price that clears the holder’s cash hurdle? Buyer-validated savings and recovery reliability on representative distributed jobs, coupled with a credible buy-versus-build valuation above the applicable hurdle, would move the action from Watch to Reach out.
