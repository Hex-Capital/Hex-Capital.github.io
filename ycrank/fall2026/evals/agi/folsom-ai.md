# Folsom AI -- AGI Evaluation

**Action:** Watch  
**Evidence confidence:** Low

### Company case

Folsom has a plausible, weakly supported building-blocks path in model inference for repository-level coding agents. More delegated issue-to-PR work would consume more inference at a fixed number of attempts per task. Folsom uses prompt caching to reduce consumption and can switch across customer-configured credentials when a limit is hit. Its same-model, same-effort benchmark reproduction reported $3.96 versus $4.89 per attempt. That comparison leaves cost per accepted PR, buyer-level quota friction, and the time to obtain equivalent capacity unresolved. The scarcity case rests on company-reported usage limits. (The Idea, Defensibility, Key Risks)

The industry-enabled path scores zero. A customer testimonial describes Folsom surfacing nine issues and supplying reproduction steps, screenshots, and fixes. The old delivery model requires engineers to investigate issues and prepare fixes, and the agent could reduce that labor. The memo identifies no buyer previously unable to afford the work and no workflow now viable at a cadence that was previously uneconomic. (The Idea, Market & Traction)

Portable sessions and prompt-cache engineering give Folsom a specific operating advantage whose durability remains untested. The company reports 300 active customer Slack channels, and the testimonial gives a concrete example of use. Paid conversion and repeat demand remain unverified. The founders shipped Folsom’s agent and previously built the Ara IDE together, supporting seed-stage execution credit. Posted seat prices and benchmark cost per attempt leave contribution per accepted PR unresolved because paid utilization, retries, and company-borne delivery costs are unknown. (Defensibility, Market & Traction, Founders & Team, The Idea, Key Risks)

### Countercase

Subscription limits could reflect plan design, and failover draws on capacity the customer already has. Factory already routes across models to reduce token spend, while Cursor and Devin cover overlapping execution workflows. If buyers can promptly obtain equivalent inference or task throughput, the building-blocks path falls to zero and the two-zero gate triggers Pass. The reported limits and Folsom’s measured per-attempt savings support Watch while that assumption is tested. (The Idea, Defensibility, Key Risks)

### Dimension Scores

| Criterion | Score |
|-----------|-------|
| Building blocks of superintelligence | 3/50 |
| Industry enabled by superintelligence | 0/50 |
| Durable value capture | 6/20 |
| Customer demand | 7/15 |
| Team and execution | 7/10 |
| Scale economics | 2/5 |

**Total Score: 25/150** (Pass)

### Decisive diligence question

Can Folsom consistently deliver more accepted PRs under an inference quota that already delays a customer’s recurring work and that the customer cannot readily expand or replace? A representative deployment against the customer’s existing harness using the same model, with retries and failover counted, would answer it. A material throughput gain under a verified constraint would move the action to Reach out. Ready access to equivalent throughput would move it to Pass.
