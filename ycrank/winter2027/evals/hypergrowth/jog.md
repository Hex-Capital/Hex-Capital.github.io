# Jog -- Hypergrowth Evaluation

**Action:** Reach out  
**Evidence confidence:** Medium

### Company case

Assuming strong product-market fit with engineering teams running frequent Linux CI jobs in GitHub Actions, Jog can serve the same recurring job across markets through a GitHub App and a change to the workflow’s `runs-on` label. The documented Ubuntu runner and cache stack are reusable across compatible workloads. Missing preinstalled tools and restrictions on some public-repository jobs narrow the workloads Jog can serve. (The Idea, Key Risks)

Jog documents self-serve installation, migration guides, and prepaid usage billing. The founder reports that the first ten customers found Jog through X. That establishes an early discovery channel, while the onboarding waitlist can delay first value. Frequent builds create a recurring reason to use Jog, and per-second metering lets retained teams spend more as they run more jobs or shift a larger share of CI to Jog. Expansion could offset churn, although the free allowance and the ease of switching runners make that outcome uncertain. (The Idea, Defensibility, Key Risks)

Jog’s two founders reported reaching a $1 million run rate within three weeks of launch. That is a meaningful early signal for a team of two. The memo leaves the run-rate calculation undefined, and the reported millions of jobs and hundreds of customer companies do not distinguish paid from free usage. Gain AI’s account corroborates real production use for overflow and reports savings from combining Jog with self-hosted runners. (Founders & Team, Market & Traction, Key Facts)

At the listed base rate of $0.0012 per paid runner-minute, incremental revenue must cover the cost of serving both paid minutes and the included allowance, along with attributable support and additional capacity. Jog’s shared caching offers a concrete way to reduce remote cache transfers. Whether that lever can support healthy contribution at realistic utilization remains open. (The Idea, Defensibility, Key Risks)

### Countercase

Jog could remain an overflow provider whose customers route jobs among interchangeable runners. Gain AI’s deployment shows how buyers can capture savings while keeping their own runners, and switching providers can be as simple as changing a workflow label. GitHub controls third-party runner billing, so a future fee could compress customer savings. Jog’s waitlist also shows that demand can outrun available capacity. The structural downside gate clears because the documented rollout is reusable and the memo leaves open a credible path to positive incremental contribution as capacity expands. (Market & Traction, Defensibility, Key Risks)

### Dimension Scores

| Criterion | Score |
|-----------|-------|
| Global buyer demand | 21/25 |
| Repeatable acquisition and onboarding | 17/25 |
| Retention economics | 16/20 |
| Initial traction | 14/20 |
| Cost economics | 5/10 |

**Total Score: 73/100** (Invest)

### Decisive diligence question

Does Jog earn positive incremental contribution when it adds enough runner capacity to admit waitlisted teams at ordinary utilization? A representative capacity expansion would answer this by comparing revenue from consumed credits with the hardware, infrastructure, and support costs of serving paid and included minutes. Positive contribution would sustain Reach out. Persistently negative contribution across realistic utilization levels, with no supported improvement lever, would change the action to Pass. (The Idea, Defensibility, Key Risks)
