# Jog -- AGI Evaluation

**Action:** Pass  
**Evidence confidence:** Medium

### Company case

Jog sells hosted Linux x64 runners for GitHub Actions. The building-blocks case is that coding agents generate more changes, increasing demand for timely CI validation. Jog’s documented fresh VMs and layered dependency cache address that workload. The founders report that Nobie spent about $50,000 per month on CI and cut costs by running its own machines. That workaround establishes a cost problem and shows that self-hosting was viable for that buyer. Several hosted competitors also accept the same runner-label swap. The memo identifies no sustained shortage of usable capacity across those alternatives as agent workloads grow, so the building-blocks path scores zero. (The Idea, Defensibility, Market & Traction)

The industry-enabled path also scores zero. Jog lowers the listed price of an existing validation workflow, and AI enters the case upstream through code generation. The memo identifies no previously excluded buyer or validation cadence that became viable because AI lowered the cost per successful validation. (The Idea, Market & Traction)

Jog’s cache design offers a plausible performance advantage, while easy switching and dependence on GitHub limit its ability to protect pricing. Dividend Solo reported 6,027 jobs and 187 CI hours, evidence of real use with payment and retention still unverified. The reported hundreds of customers and $1 million run rate are company claims. The founders shipped a working service and have relevant infrastructure experience, with dependable delivery under sustained demand still unverified. (Defensibility, Market & Traction, Key Facts, Founders & Team, Key Risks)

At list price, 1,000 billable standard runner minutes would bring in $1.20. The memo gives no fleet, cache, or utilization costs to establish contribution on those minutes, and included usage adds delivery cost without per-minute revenue. These gaps limit confidence in repeatable paid demand and scale economics. (The Idea)

### Countercase

Jog can put a standard 2-vCPU Linux runner behind an existing workflow at a listed price 80% below GitHub and 70% below Blacksmith before free allowances. Jog also documents onboarding waits and a capped one-minute start guarantee for qualifying accounts. If agent-driven bursts routinely push other providers and self-hosted fleets beyond buyers’ queue-time or cost limits, Jog could be relieving a genuine validation bottleneck. The observed wait concerns access to Jog, and the memo supplies no comparable evidence across alternatives. The zero-path Pass gate applies. (The Idea, Key Risks, Defensibility)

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

Can Jog keep a buyer’s agent-generated Linux CI jobs within its queue-time and cost limits during recurring peaks that its best available alternative cannot absorb? A matched buyer trial measuring peak queue times and fully loaded cost per successful run would answer it. Repeatable results showing that Jog clears a binding limit and the alternative cannot add equivalent capacity on the buyer’s timeline would move the action to Reach out. If the alternative can meet those limits, the action stays Pass.
