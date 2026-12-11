# Tesser -- AGI Evaluation

**Action:** Pass  
**Evidence confidence:** Medium

### Company case

Tesser’s strongest commercial case is a managed development environment for teams running coding agents in parallel. Tesser describes a CLI that syncs each Git worktree to an isolated VM, restores dependencies and caches from a snapshot, and routes services back to localhost. This design plausibly relieves the laptop CPU and port conflicts Tesser identifies for concurrent dev servers, tests, and builds. The workload is specific, but the memo documents several cloud execution alternatives and leaves scarcity of suitable remote capacity unestablished. The building-blocks path scores zero. (*The Idea*, *Market & Traction*, *Key Risks*)

The prior workflow runs each branch’s development stack locally. Tesser could make additional parallel branches easier to run, but the memo identifies no previously excluded team or workflow that became economical through AI. The VM and worktree integration would still do useful work under model parity, while comparable cloud environments give teams other ways to get the outcome. The enabled-industry path scores zero. Both zeroes trigger Pass. (*The Idea*, *Defensibility*, *Key Risks*)

- **Durable value capture.** Existing-checkout sync and customer-owned compute give teams reasons to choose Tesser. Snapshot and CI integration could create switching costs if teams standardize on them. That remains an inference, and the memo documents overlapping snapshot, routing, and cloud execution features. (*The Idea*, *Defensibility*, *Key Risks*)
- **Customer demand.** One user’s launch-thread testimonial supports early use. Paid conversion and repeat team usage remain unverified. (*Market & Traction*)
- **Team and execution.** The founders shipped a publicly accessible product and have relevant developer-tool and infrastructure experience. In a benchmark, 23 of 100 default-machine wakes exceeded the 60-second deadline, leaving a concrete reliability gap for interactive use. (*Founders & Team*, *Market & Traction*, *Key Risks*)
- **Scale economics.** Published awake-hour rates establish what Tesser charges. The memo leaves hosting, control-plane, and support costs per successful run unknown, so the absent-evidence default applies. (*The Idea*)

### Countercase

As a seed-stage scenario, a team could use coding agents to attempt changes it previously could not afford to pursue and use Tesser to run those branches concurrently. The memo documents parallel worktrees as a first-party agent workflow, and Tesser’s design could relieve the local execution limits that emerge with concurrency. That case depends on additional branches producing enough successful work to cross a real cost threshold. The testimonial does not establish that threshold, and existing cloud execution products are credible alternatives. The countercase does not clear either path gate. (*The Idea*, *Market & Traction*, *Key Risks*)

### Dimension Scores

| Criterion | Score |
|-----------|-------|
| Building blocks of superintelligence | 0/50 |
| Industry enabled by superintelligence | 0/50 |
| Durable value capture | 4/20 |
| Customer demand | 5/15 |
| Team and execution | 6/10 |
| Scale economics | 2/5 |

**Total Score: 17/150** (Strong Pass)

### Decisive diligence question

Can a paid team repeatedly complete a class of changes it previously skipped on cost grounds by running parallel coding agents on Tesser? A representative trial should compare fully loaded cost per successfully completed change across the prior workflow, Tesser, and a credible cloud alternative using the same agents. Include engineer intervention, wake delays, and failed runs. Repeated paid use below the team’s prior cost threshold, with evidence that Tesser’s worktree integration helps it cross that threshold, would move the action to Reach out.
