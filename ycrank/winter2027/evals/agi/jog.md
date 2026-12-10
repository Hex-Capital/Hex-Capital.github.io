# Jog -- AGI Evaluation

**Action:** Pass  
**Evidence confidence:** Medium

### Company case

Jog’s strongest commercial case is lower-cost Linux CI for engineering teams with variable build and test demand. GitHub reported 124 million Actions jobs per day, more than triple the prior year’s volume, alongside a shift toward longer-running coding-agent workflows. Jog’s documented design uses fresh Ubuntu VMs on its own hardware and reuses caches across hosts. The relevant input for the building-blocks path is Linux runner capacity that can start agent-generated validation jobs within buyers’ latency and cost limits. The memo shows rising usage and several drop-in or self-hosted options. It supplies no evidence that comparable capacity is persistently scarce across providers or slow to add. That leaves the building-blocks path at zero. (The Idea, Defensibility, Market & Traction)

The industry-enabled path also scores zero. Jog’s disclosed cost levers are runner pricing, per-second billing, and cache reuse. The memo identifies no buyer or validation cadence that AI made economically viable by reducing the labor required per successful outcome. Gain AI reported that its monthly CI bill fell from $1,700 to under $450 after it combined self-hosting with Jog for overflow. That supports demand for cheaper supplemental capacity, with Jog’s standalone contribution and repeat paid usage still uncertain. Jog’s founders report hundreds of customers, millions of jobs within roughly three weeks, and a $1 million run rate. (The Idea, Market & Traction, Key Facts)

The founders shipped a usable runner and previously worked together on the CI workloads that prompted it. Cross-host caching could improve performance, but the memo leaves its effect on retention and pricing unverified. Buyers can switch runners by changing a workflow label, and GitHub controls scheduling and third-party runner billing. Jog’s base price of $0.0012 per minute establishes a revenue input. The memo gives no utilization or delivery-cost data to assess contribution from the next increment of capacity. (Founders & Team, Defensibility, Key Risks, Key Facts)

### Countercase

Affordable burst capacity could become a bottleneck as coding agents generate more concurrent validation jobs. The founders report spending over $50,000 per month on CI at Nobie and using MacBooks as self-hosted runners. Jog also documents onboarding waitlists and a paid guaranteed-start option. These are concrete signs of cost and queue pressure. Their scope is one team’s workaround and one provider’s capacity, so they leave the market-wide constraint unresolved and the Pass gate in effect. (The Idea, Key Risks)

### Dimension Scores

| Criterion | Score |
|-----------|-------|
| Building blocks of superintelligence | 0/50 |
| Industry enabled by superintelligence | 0/50 |
| Durable value capture | 4/20 |
| Customer demand | 9/15 |
| Team and execution | 7/10 |
| Scale economics | 2/5 |

**Total Score: 22/150** (Pass)

### Decisive diligence question

Can Jog meet the peak start-time and cost requirements of agent-heavy Linux CI workloads that buyers repeatedly struggle to meet with comparable runners? Buyer queue and procurement records, paired with a matched peak-load trial against hosted and self-hosted alternatives, would answer it. Recurring unmet demand across buyers and a representative trial showing Jog can serve it would change the action to Reach out.
