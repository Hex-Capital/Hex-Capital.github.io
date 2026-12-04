# Clusy Inc.

> Portable, stateful compute for AI training

| Field | Value |
|-------|-------|
| Website | https://fluid.sh/ |
| YC Page | https://www.ycombinator.com/companies/clusy-inc |
| Batch | Winter 2027 |
| Industry | B2B / B2B -> Infrastructure |
| Team Size | 0 |
| Founder Count | 3 |
| Location | San Francisco, CA, USA |
| Tags | AIOps, Infrastructure |
| YC Partner | Vivian Midha Shen |
| Emails | ju@clusy.io (CEO), fouzil@clusy.io (CPO), eldar@clusy.io (CTO) ([SOMA author affiliations](https://arxiv.org/html/2611.35142v1), Nov 2026), hi@clusy.io (product feedback) ([Fluid launch post](https://www.clusy.io/blog/portal-is-live), Nov 2026), support@clusy.io (support), legal@clusy.io (legal), privacy@clusy.io (privacy), security@clusy.io (security) ([Clusy Terms](https://www.clusy.io/terms-of-use)) |

## The Idea

- **Problem:** ML teams running long Python jobs can lose hours of in-memory state when spot capacity is reclaimed or a job outgrows its GPU, so they use on-demand capacity or write checkpoint and restart logic ([Clusy launch post](https://www.clusy.io/blog/portal-is-live), Nov 2026).
- **Approach:** Fluid captures Python objects, tensors, random state, files and loop position at supported pause points, then verifies the restored state before transferring execution to a compatible machine in the same or another cloud ([SOMA preprint](https://arxiv.org/html/2611.35142v1), Nov 2026).
- **Differentiation:** Fluid captures live Python state across machines, while SkyPilot restarts jobs from user-managed checkpoints, Modal’s long-training guide restores model checkpoints from a volume, and Anyscale’s mid-epoch recovery uses Ray Train checkpoints ([Fluid](https://fluid.sh/), [SkyPilot Docs](https://docs.skypilot.ai/en/latest/examples/managed-jobs.html), [Modal Docs](https://modal.com/docs/examples/long-training), [Anyscale Docs](https://docs.anyscale.com/runtime/mid-epoch-resumption)).
- **Business Model:** Fluid offers a free single-process tier, Team at $1,200/month or $10,000/year for distributed training, and custom Dedicated deployments, with cloud usage billed separately by providers ([Fluid Pricing](https://fluid.sh/#pricing), Dec 2026).
- **TAM/SAM:** The broader global GPU cluster scheduling and brokering software market is estimated at $145.2M in 2026, with 26.0% CAGR through 2034, and no public SAM was found for live Python migration ([Intel Market Research](https://www.intelmarketresearch.com/gpu-cluster-schedulingbrokering-software-market-66770), 2026).
- **GTM / Distribution:** Fluid distributes through self-serve signup, a CLI and coding-agent setup for Claude Code, Codex and Cursor, with founder-led onboarding on Team ([Fluid](https://fluid.sh/), Dec 2026).

## Defensibility

- **Moat today:** The founders’ SOMA preprint documents a recoverable handoff protocol and tests across CPU and GPU runtimes, including a T4–CPU–A100 sequence that preserved parameter bytes and optimizer step counts ([SOMA preprint](https://arxiv.org/html/2611.35142v1), Nov 2026).
- **Future moat:** [Inferred]: Experience handling more runtime and framework combinations could improve migration reliability, while published benchmarks cover a defined set of workloads and hardware ([SOMA preprint](https://arxiv.org/html/2611.35142v1), Nov 2026).
- **Market structure:** No structural barrier identified at this stage.
- **Commoditization risk:** [Inferred]: NVIDIA’s CPU/GPU memory snapshot tooling and Modal’s GPU snapshots give infrastructure vendors components for checkpoint and restore, while Fluid’s cross-architecture handoff also requires application-level reconstruction ([NVIDIA Snapshot](https://developer.nvidia.com/blog/start-and-restore-gpu-workloads-in-seconds-with-nvidia-snapshot), [Modal Docs](https://modal.com/docs/guide/memory-snapshots), [SOMA preprint](https://arxiv.org/html/2611.35142v1)).

## Market & Traction

- **Traction signals:**
  - Fluid’s earlier Portal release recorded 2,000+ Python jobs and average compute savings above 41% in the reported spot cohort versus equivalent on-demand machines (company-authored [SOMA preprint](https://arxiv.org/html/2611.35142v1), Nov 2026).
  - Clusy Notebook, the earlier product that supplied Fluid’s underlying technology, recorded 15,000+ sessions (company-authored [SOMA preprint](https://arxiv.org/html/2611.35142v1), Nov 2026).
  - Clusy Notebook ranked #23 on launch day and received 109 points ([Product Hunt](https://www.producthunt.com/products/clusy), July 2026 launch).
  - Customer testimonial: Zilix’s CEO reported using Clusy Notebook to post-train open-weight models and shorten its manual workflow ([Clusy Notebook](https://www.clusy.io/notebook), accessed Dec 2026).
  - Clusy announced the standalone runtime as Portal in November and subsequently published it under the Fluid name ([Clusy launch post](https://www.clusy.io/blog/portal-is-live), Nov 2026).
  - Clusy’s own Fluid benchmark moved a running job from AWS Spot to Lambda and back with zero steps lost ([Fluid case studies](https://fluid.sh/cases), accessed Dec 2026).
  - 15,075 estimated monthly visits to `clusy.io`, the corporate and notebook domain ([Probedex](https://probedex.ai/domain/clusy.io), Oct 2026).
  - 213 company X followers at @clusyio and 139 company LinkedIn followers ([teapawt X mirror](https://xitter.cf/clusyio), [LinkedIn](https://www.linkedin.com/company/clusy-io), accessed Dec 2026).
  - Fluid product coverage by [Legit.Show](https://legit.show/s/fluid-sh/2026-12-02) (Dec 2026).
  - Zero open YC job listings ([YC Jobs](https://www.ycombinator.com/companies/clusy-inc/jobs), Dec 2026).
- **Competitors:**
  - **SkyPilot** ($20M raised, revenue unknown): Multi-cloud spot recovery restarts from persisted job checkpoints ($20M seed led by Lux Capital, July 2026, [SkyPilot announcement](https://skypilot.ai/news/skypilot-launches-with-20m), [SkyPilot Docs](https://docs.skypilot.ai/en/latest/examples/managed-jobs.html)).
  - **Modal** (approximately $1.2B raised, $1B+ annualized run rate): Serverless GPU execution with volume-backed training checkpoints ($750M Series D led by Accel, Oct 2026, [Modal announcement](https://modal.com/blog/1-billion-annualized-run-rate-series-d), [aVenture](https://aventure.vc/companies/modal-labs-new-york-city-ny-us/fundraising), [Modal Docs](https://modal.com/docs/examples/long-training)).
  - **Anyscale** ($259.6M raised, revenue unknown): Ray Train restores dataset iteration state from checkpoints ($99M Series C extension co-led by Addition and Intel Capital, Aug 2022, [Anyscale announcement](https://www.anyscale.com/press/anyscale-unveils-ray-2-0-and-anyscale-innovations-at-ray-summit-2022-adds-an-additional-99m-funding-from-existing-investors), [CB Insights](https://www.cbinsights.com/company/anyscale/financials), [Anyscale Docs](https://docs.anyscale.com/runtime/mid-epoch-resumption)).
- **Why now:** [Inferred]: AWS’s November 2026 release of Spot-eligible G7 bare-metal GPUs expanded the hardware pool for workloads that can recover from an interruption ([AWS](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-g7-metal-size/), Nov 2026).

## Founders & Team

- **Ju Lin (Founder/CEO):**
  - Background: Imperial MSc in applied computational science and engineering, Hong Kong Polytechnic aviation engineering, former EmoBay co-founder and CTO, and satellite navigation research ([Ju Lin](https://julin.org/), [Clusy About](https://www.clusy.io/about)).
  - Twitter/X: @urjr1, 504 followers ([YC founder profile](https://www.ycombinator.com/founders/ju-lin), [Riveter, via search snippet](https://ycbatchwatch.com/founder/ju-lin), Dec 2026).
  - LinkedIn: Profile found, headline not retrievable ([LinkedIn, via search snippet](https://www.linkedin.com/in/linju)).
  - GitHub: @Thorkee, `FusionFly` has 7 stars, and his published business email is ju@clusy.io ([GitHub](https://github.com/Thorkee/FusionFly), [SOMA preprint](https://arxiv.org/html/2611.35142v1)).
- **Fouzil Ali (Founder/CPO):**
  - Background: Imperial MSc in applied computational science and engineering, HKUST BEng in computer engineering, former HSBC Technology software engineer, and computational fluid dynamics research ([YC founder profile](https://www.ycombinator.com/founders/fouzil-ali)).
  - Twitter/X: @fouzil_ali, 118 followers ([teapawt X mirror](https://xitter.cf/fouzil_ali), accessed Dec 2026).
  - LinkedIn: Profile found, headline not retrievable ([LinkedIn, via search snippet](https://uk.linkedin.com/in/fouzilali)).
  - GitHub: No public personal repos found, and his published business email is fouzil@clusy.io ([SOMA preprint](https://arxiv.org/html/2611.35142v1)).
- **Eldar Hasanov (Founder/CTO):**
  - Background: UC Berkeley computer science, Imperial MSc in computing, distributed training research with NVIDIA, LLM architecture research at USC, and machine learning research on interstellar dust ([YC founder profile](https://www.ycombinator.com/founders/eldar-hasanov), [Hasanov CV](https://eldarhasanov.org/curriculum-vitae/)).
  - Twitter/X: @eldar_hsnv, 586 followers ([teapawt X mirror](https://www.nitter.gq/eldar_hsnv), accessed Dec 2026).
  - LinkedIn: Profile found, headline not retrievable ([LinkedIn, via search snippet](https://www.linkedin.com/in/eldar-hasanov)).
  - GitHub: @eldarhasanov079, pinned `NetMLSim/checkwork` has 1 star, and his published business email is eldar@clusy.io ([GitHub profile](https://github.com/eldarhasanov079), [CheckWork](https://github.com/NetMLSim/checkwork), [Hasanov website](https://eldarhasanov.org/)).
- **Co-founder relationship:** YC lists all three as active founders, and Founders, Inc. says they met during their master’s studies at Imperial College London ([YC company profile](https://www.ycombinator.com/companies/clusy-inc), [Founders, Inc.](https://f.inc/portfolio/clusy/)).
- **Founder-market fit:** The three founders co-authored the migration system behind Fluid, Hasanov previously published on distributed-training checkpoint overhead, and Founders, Inc. lists Clusy in its portfolio ([SOMA preprint](https://arxiv.org/html/2611.35142v1), [CheckWork](https://github.com/NetMLSim/checkwork), [Founders, Inc.](https://f.inc/portfolio/clusy/)).

## Key Risks

- **Technical feasibility:** Fluid’s launch documentation says open sockets and native execution can block a move, and spot recovery depends on finishing a durable checkpoint before the machine disappears ([Clusy launch post](https://www.clusy.io/blog/portal-is-live), [SOMA preprint](https://arxiv.org/html/2611.35142v1)).
- **Numerical reproducibility:** The founders observed different model outputs after a T4-to-A100 move despite preserving stored state, with a smaller deviation after disabling TF32 ([SOMA preprint](https://arxiv.org/html/2611.35142v1)).
- **Hosted credential exposure:** The hosted service can access workspace data and connected cloud credentials, while the Dedicated offering provides for deployment inside the customer’s environment ([Clusy Security](https://www.clusy.io/security), [Fluid Pricing](https://fluid.sh/#pricing)).
- **Name ambiguity:** [Inferred]: Searches for Fluid can surface CNCF’s unrelated Kubernetes data-access project, while Clusy’s product is identified by `fluid.sh` ([CNCF Fluid](https://www.cncf.io/projects/fluid/), [Clusy Fluid](https://fluid.sh/)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | $145.2M global GPU cluster scheduling and brokering software in 2026, 26.0% CAGR through 2034 ([Intel Market Research](https://www.intelmarketresearch.com/gpu-cluster-schedulingbrokering-software-market-66770), 2026) |
| SAM | No public data found |
| Traction | Portal, 2,000+ Python jobs and above 41% average compute savings in the reported spot cohort. Clusy Notebook, 15,000+ sessions ([SOMA preprint](https://arxiv.org/html/2611.35142v1), Nov 2026). Clusy Notebook, Zilix post-training testimonial ([Clusy Notebook](https://www.clusy.io/notebook), accessed Dec 2026). Founders, Inc. backing ([Founders, Inc.](https://f.inc/portfolio/clusy/)). |
| Revenue Signal | Fluid Free $0, Team $1,200/month or $10,000/year, Dedicated custom ([Fluid Pricing](https://fluid.sh/#pricing), Dec 2026). Clusy Notebook $0–$200/month ([Clusy Notebook Pricing](https://www.clusy.io/pricing), Dec 2026). |
| Founders | Ju Lin (CEO), Imperial MSc and former EmoBay CTO. Fouzil Ali (CPO), Imperial MSc and former HSBC engineer. Eldar Hasanov (CTO), Berkeley CS and distributed training research with NVIDIA ([YC](https://www.ycombinator.com/companies/clusy-inc), [Ju Lin](https://julin.org/)). |
| Competitors | SkyPilot ($20M raised, revenue unknown, checkpoint-based spot recovery) ([SkyPilot](https://skypilot.ai/news/skypilot-launches-with-20m), [docs](https://docs.skypilot.ai/en/latest/examples/managed-jobs.html)). Modal (~$1.2B raised, $1B+ annualized run rate, serverless GPUs with volume-backed checkpoints) ([aVenture](https://aventure.vc/companies/modal-labs-new-york-city-ny-us/fundraising), [Modal](https://modal.com/blog/1-billion-annualized-run-rate-series-d), [docs](https://modal.com/docs/examples/long-training)). Anyscale ($259.6M raised, revenue unknown, Ray Train checkpoint recovery) ([CB Insights](https://www.cbinsights.com/company/anyscale/financials), [Anyscale Docs](https://docs.anyscale.com/runtime/mid-epoch-resumption)). |
| Moat Signals | Transactional Python-state handoff tested across CPU and GPU runtimes ([SOMA preprint](https://arxiv.org/html/2611.35142v1), Nov 2026) |
| Risk Factors | Checkpoint timing and unsupported process state, hardware-dependent numerical results, hosted credential exposure ([SOMA preprint](https://arxiv.org/html/2611.35142v1), [Clusy Security](https://www.clusy.io/security)) |
| Founder Reach | Ju Lin: X 504, LinkedIn 1,521, FusionFly 7 stars ([Riveter, via search snippet](https://ycbatchwatch.com/founder/ju-lin), [GitHub](https://github.com/Thorkee/FusionFly)). Fouzil Ali: X 118, LinkedIn 544 ([teapawt](https://xitter.cf/fouzil_ali), [LinkedIn, via search snippet](https://uk.linkedin.com/in/fouzilali)). Eldar Hasanov: X 586, LinkedIn 1,415, CheckWork 1 star ([teapawt](https://www.nitter.gq/eldar_hsnv), [Riveter, via search snippet](https://ycbatchwatch.com/founder/eldar-hasanov), [GitHub](https://github.com/NetMLSim/checkwork)). |
| Distribution Signals | Clusy Notebook Product Hunt #23 on launch day, 109 points ([Product Hunt](https://www.producthunt.com/products/clusy), July 2026 launch). `clusy.io` estimated 15,075 monthly visits ([Probedex](https://probedex.ai/domain/clusy.io), Oct 2026). Company X 213 followers and LinkedIn 139 followers ([teapawt](https://xitter.cf/clusyio), [LinkedIn](https://www.linkedin.com/company/clusy-io), accessed Dec 2026). |
| Emails | ju@clusy.io (CEO), fouzil@clusy.io (CPO), eldar@clusy.io (CTO) ([SOMA author affiliations](https://arxiv.org/html/2611.35142v1), Nov 2026), hi@clusy.io (product feedback) ([Fluid launch post](https://www.clusy.io/blog/portal-is-live), Nov 2026), support@clusy.io (support), legal@clusy.io (legal), privacy@clusy.io (privacy), security@clusy.io (security) ([Clusy Terms](https://www.clusy.io/terms-of-use)) |
