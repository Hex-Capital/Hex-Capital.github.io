# Fluid

> Portable, stateful compute for AI workloads

| Field | Value |
|-------|-------|
| Website | https://fluid.sh/ |
| YC Page | https://www.ycombinator.com/companies/fluid |
| Batch | Winter 2027 ([YC directory](https://www.ycombinator.com/companies/fluid)) |
| Industry | B2B / B2B -> Infrastructure |
| Team Size | 3 |
| Founder Count | 3 |
| Location | San Francisco, CA, USA |
| Tags | AIOps, Infrastructure |
| YC Partner | Vivian Midha Shen ([YC directory](https://www.ycombinator.com/companies/fluid)) |
| Emails | ju@clusy.io (CEO), fouzil@clusy.io (CPO), eldar@clusy.io (CTO) ([SOMA](https://arxiv.org/html/2611.35142v1), Nov 2026), hi@clusy.io (product feedback) ([Portal launch](https://www.clusy.io/blog/portal-is-live), Nov 2026), support@clusy.io (support), legal@clusy.io (legal), privacy@clusy.io (privacy), security@clusy.io (security) ([Fluid Terms](https://fluid.sh/terms-of-use)) |

## The Idea

- **Problem:** ML engineers running long Python training, fine-tuning, or simulation jobs can lose progress when spot GPUs are reclaimed, so they pay on-demand rates or maintain application checkpoints ([Fluid](https://fluid.sh/), [SOMA](https://arxiv.org/abs/2611.35142), Nov 2026).
- **Approach:** Fluid pools spare GPUs across clouds and uses its SOMA runtime to capture a job’s Python objects, loop position, files, and environment, then validates the restored state before handing execution to a compatible machine ([Fluid](https://fluid.sh/), [SOMA](https://arxiv.org/html/2611.35142v1), Nov 2026).
- **Differentiation:** Fluid moves supported live Python state across providers and GPU types, while SkyPilot restarts from application-written checkpoints, Modal snapshots are worker-type-specific, and Runpod rents interruptible GPU pods ([SOMA](https://arxiv.org/html/2611.35142v1), [SkyPilot Docs](https://docs.skypilot.ai/en/stable/examples/managed-jobs.html), [Modal Docs](https://modal.com/docs/guide/memory-snapshots), [Runpod Docs](https://docs.runpod.io/sdks/graphql/manage-pods)).
- **Business Model:** Fluid bills hosted GPU compute by the minute at $0.53–$5.84 per GPU-hour with a five-minute minimum, and offers free, $1,200/month or $10,000/year Team, and custom Dedicated plans for customer infrastructure ([Fluid Pricing](https://fluid.sh/pricing), Dec 2026).
- **TAM/SAM:** Mordor Intelligence estimates the broader GPU orchestration market at $2.31B in 2026 with 28.71% CAGR through 2031 ([Mordor Intelligence](https://www.mordorintelligence.com/industry-reports/gpu-orchestration-market), 2026). No public TAM/SAM data found for this specific segment.
- **GTM / Distribution:** Fluid offers self-serve CLI and coding-agent onboarding alongside enterprise demos and founder-led cloud setup ([Fluid Docs](https://fluid.sh/docs), [Fluid Pricing](https://fluid.sh/pricing), Dec 2026).

## Defensibility

- **Moat today:** Fluid built its migration engine in-house, and its founders published experiments on preserving Python state across CPU architectures, GPUs, and cloud runtimes ([Fluid About](https://fluid.sh/about), [SOMA](https://arxiv.org/html/2611.35142v1), Nov 2026).
- **Future moat:** [Inferred]: Repeated migrations could help Fluid predict which workloads fit each provider’s capacity and interruption window, but public sources do not establish an exclusive dataset or a measured advantage from accumulating runs ([Fluid Limits](https://fluid.sh/docs/reference/limits), [SOMA](https://arxiv.org/html/2611.35142v1)).
- **Market structure:** No structural barrier identified at this stage.
- **Commoditization risk:** SkyPilot already handles multi-cloud spot recovery, Modal offers memory snapshots, and Fluid publishes its research code, giving competitors building blocks for overlapping features ([SkyPilot Docs](https://docs.skypilot.ai/en/stable/examples/managed-jobs.html), [Modal Docs](https://modal.com/docs/guide/memory-snapshots), [SOMA GitHub](https://github.com/clusy-io/soma)).

## Market & Traction

- **Traction signals:**
  - Clusy Inc. shifted focus from Clusy Notebook to its migration infrastructure in late 2026, launching the standalone runtime as Portal on Oct 30 and subsequently branding it Fluid ([Eldar Hasanov](https://eldarhasanov.org/clusy/), [Doomers AI](https://doomers.ai/launches/clusy), [Fluid Privacy Policy](https://fluid.sh/privacy-policy)).
  - Portal, now Fluid: 2,000+ Python jobs and over 41% average compute savings for reported production spot jobs versus equivalent on-demand machines ([founders’ SOMA preprint](https://arxiv.org/abs/2611.35142), Nov 25, 2026).
  - Clusy Notebook: 15,000+ users reported by the CTO and 15,000+ notebook sessions supported by SOMA ([Eldar Hasanov](https://eldarhasanov.org/clusy/), accessed Dec 2026, [SOMA](https://arxiv.org/abs/2611.35142), Nov 2026).
  - Customer testimonial: Zilix CEO Brandon Tautuan said Clusy Notebook sped up post-training open-weight models for its coding agent ([Clusy Notebook](https://www.clusy.io/notebook), accessed Dec 2026).
  - Portal launch post: 122K X views ([Doomers AI](https://doomers.ai/launches/clusy), Nov 13, 2026 snapshot).
  - Clusy Notebook: #23 daily with 109 votes shown on the July 1 leaderboard ([Product Hunt](https://www.producthunt.com/leaderboard/daily/2026/7/1), Jul 2026, via search snippet).
  - Clusy.io notebook site: 15,075 estimated monthly visits ([Probedex](https://probedex.ai/domain/clusy.io), Oct 2026).
  - Company accounts: 163 LinkedIn followers, 213 X followers for @clusyio in a public mirror, and zero YC job postings ([LinkedIn](https://uk.linkedin.com/company/fluid-compute), [Teapawt](https://www.teapawt.org/clusyio), [YC Jobs](https://www.ycombinator.com/companies/fluid/jobs), accessed Dec 2026).
  - Y Combinator and Founders, Inc. invested, with amounts undisclosed ([Fluid About](https://fluid.sh/about), [Founders, Inc.](https://f.inc/portfolio/clusy/), Dec 2026).
  - Fluid company profile published by FinnaFund ([FinnaFund](https://finnafund.com/companies/fluid), Nov 30, 2026, via search snippet).
- **Competitors:**
  - SkyPilot ($20M disclosed, revenue unknown): Multi-cloud spot recovery uses application checkpoints, with a $20M seed led by Lux Capital ([SkyPilot](https://skypilot.ai/news/skypilot-launches-with-20m), Jul 2026, [SkyPilot Docs](https://docs.skypilot.ai/en/stable/examples/managed-jobs.html)).
  - Modal (~$1.22B raised, $1B+ annualized run rate): Worker-specific snapshots support its serverless platform, and Accel led its $750M Series D ([Sacra](https://sacra.com/c/modal-labs/), [Modal](https://modal.com/blog/1-billion-annualized-run-rate-series-d), Oct 2026, [Modal Docs](https://modal.com/docs/guide/memory-snapshots)).
  - Runpod (~$122M raised, $325M+ ARR): Rents GPU pods and provides serverless execution, with a $100M Series A led by Summit Partners ([Well Run](https://www.wellrun.so/runpod), via search snippet, [Runpod funding](https://www.runpod.io/press/runpod-raises-100m-summit-partners), Jun 2026, [Runpod ARR](https://www.runpod.io/press/runpod-325m-arr-new-cfo), Oct 2026).
- **Why now:** [Inferred]: AWS’s August 2025 launch of single-H100 instances with Spot availability in listed regions gave single-GPU training jobs another interruptible option for Fluid to orchestrate ([AWS](https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-p5-single-gpu-instances-now-available/), [Fluid Pricing](https://fluid.sh/pricing)).

## Founders & Team

- **Ju Lin (Founder/CEO):**
  - Background: Imperial MSc, Hong Kong PolyU aeronautics, former EmoBay co-founder/CTO, and applied AI and sensing research, with business email ju@clusy.io ([Fluid About](https://fluid.sh/about), [SOMA](https://arxiv.org/html/2611.35142v1)).
  - Twitter/X: @urjr1, 509 followers ([YC](https://www.ycombinator.com/founders/ju-lin), [TwStalker](https://kyawgyii.twstalker.com/urjr1), Dec 2026 snapshot).
  - LinkedIn: Public page title “Ju Lin - Clusy Inc.”, headline unavailable ([LinkedIn](https://www.linkedin.com/in/linju), via search snippet).
  - GitHub: @Thorkee, FusionFly, 7 stars ([GitHub](https://github.com/Thorkee), Dec 2026).
- **Fouzil Ali (Founder/CPO):**
  - Background: Imperial MSc in applied computational science and engineering, HKUST computer engineering, and low-latency transaction software at HSBC, with business email fouzil@clusy.io ([Fluid About](https://fluid.sh/about), [SOMA](https://arxiv.org/html/2611.35142v1)).
  - Twitter/X: @fouzil_ali, 119 followers ([YC](https://www.ycombinator.com/founders/fouzil-ali), [Teapawt](https://www.teapawt.org/fouzil_ali), Dec 2026 snapshot).
  - LinkedIn: Public page title “Fouzil Ali - clusy.io”, headline unavailable ([LinkedIn](https://uk.linkedin.com/in/fouzilali), via search snippet).
  - GitHub: @fouzilali, carpark-server, 0 stars ([GitHub](https://github.com/fouzilali/carpark-server), Dec 2026).
- **Eldar Hasanov (Founder/CTO):**
  - Background: Imperial MSc in computing, UC Berkeley computer science, distributed training research with NVIDIA, and ML research at USC and NASA, with business email eldar@clusy.io ([Fluid About](https://fluid.sh/about), [SOMA](https://arxiv.org/html/2611.35142v1)).
  - Twitter/X: @eldar_hsnv, 585 followers ([YC](https://www.ycombinator.com/founders/eldar-hasanov), [Teapawt](https://www.teapawt.org/eldar_hsnv), Dec 2026 snapshot).
  - LinkedIn: Public page title “Eldar Hasanov - Clusy Inc.”, headline unavailable ([LinkedIn](https://www.linkedin.com/in/eldar-hasanov), via search snippet).
  - GitHub: @eldarhasanov079, CheckWork checkpointing research artifact, 1 star ([GitHub](https://github.com/eldarhasanov079), Dec 2026).
- **Co-founder relationship:** All three attended Imperial College London, where Hasanov met Lin at a hackathon awards ceremony and Lin and Ali were coursemates ([Fluid About](https://fluid.sh/about), [Eldar Hasanov](https://eldarhasanov.org/clusy/)).
- **Founder-market fit:** The YC-listed founders coauthored SOMA after encountering migration problems in their notebook product, and Hasanov previously studied distributed training checkpoints with NVIDIA collaborators ([YC](https://www.ycombinator.com/companies/fluid), [SOMA](https://arxiv.org/html/2611.35142v1), [Eldar Hasanov](https://eldarhasanov.org/clusy/)).

## Key Risks

- **Checkpoint compatibility:** Live sockets, threads, and child processes can prevent state transfer, and Fluid checks job state for unsupported objects before migration ([Fluid Docs](https://fluid.sh/docs), [Fluid Limits](https://fluid.sh/docs/reference/limits)).
- **Spot recovery:** A provider can reclaim capacity before a checkpoint finishes, and Fluid’s placement rules exclude spot offers whose warning window is too short for the measured state ([Fluid Limits](https://fluid.sh/docs/reference/limits)).
- **Enterprise procurement:** Buyers requiring SOC 2 Type II face a gap because Fluid offers a Type I report on request and lists Type II as pending ([Fluid Security](https://fluid.sh/security), Nov 2026).
- **Name collision:** Founders, Inc. also lists an unrelated VR startup called Fluid, so company records require matching fluid.sh, Clusy Inc., and the YC roster ([Founders, Inc. VR portfolio entry](https://f.inc/portfolio/fluid/), [YC](https://www.ycombinator.com/companies/fluid)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | Broader GPU orchestration proxy of $2.31B in 2026, 28.71% CAGR through 2031 ([Mordor Intelligence](https://www.mordorintelligence.com/industry-reports/gpu-orchestration-market), 2026) |
| SAM | No public data found |
| Traction | Portal: 2,000+ Python jobs, over 41% average compute savings on reported spot jobs ([SOMA](https://arxiv.org/abs/2611.35142), Nov 2026). Clusy Notebook: 15,000+ users ([Eldar Hasanov](https://eldarhasanov.org/clusy/), accessed Dec 2026). YC and Founders, Inc. backing ([Fluid About](https://fluid.sh/about), Dec 2026). |
| Revenue Signal | Hosted GPU rates of $0.53–$5.84/hour billed by the minute, Team at $1,200/month or $10,000/year, Dedicated custom ([Fluid Pricing](https://fluid.sh/pricing), Dec 2026). Actual revenue: No public data found. |
| Founders | Ju Lin (CEO), Imperial, former EmoBay CTO. Fouzil Ali (CPO), Imperial, former HSBC engineer. Eldar Hasanov (CTO), UC Berkeley, distributed training research with NVIDIA ([Fluid About](https://fluid.sh/about)). |
| Competitors | SkyPilot ($20M raised, revenue unknown, application checkpoints) ([SkyPilot](https://skypilot.ai/news/skypilot-launches-with-20m), [SkyPilot Docs](https://docs.skypilot.ai/en/stable/examples/managed-jobs.html)). Modal (~$1.22B raised, $1B+ annualized run rate, worker-specific snapshots) ([Sacra](https://sacra.com/c/modal-labs/), [Modal Docs](https://modal.com/docs/guide/memory-snapshots)). Runpod (~$122M raised, $325M+ ARR, GPU pod rentals) ([Well Run](https://www.wellrun.so/runpod), via search snippet, [Runpod](https://www.runpod.io/press/runpod-325m-arr-new-cfo)). |
| Moat Signals | In-house transactional Python state migration engine with cross-runtime experiments ([Fluid About](https://fluid.sh/about), [SOMA](https://arxiv.org/html/2611.35142v1), Nov 2026). |
| Risk Factors | Unsupported live state, short spot reclaim windows ([Fluid Limits](https://fluid.sh/docs/reference/limits)), SOC 2 Type II pending ([Fluid Security](https://fluid.sh/security), Nov 2026). |
| Founder Reach | Ju Lin: X 509, LinkedIn 1K, FusionFly 7 stars ([TwStalker](https://kyawgyii.twstalker.com/urjr1), [LinkedIn](https://www.linkedin.com/in/linju), via search snippet, [GitHub](https://github.com/Thorkee)). Fouzil Ali: X 119, LinkedIn 544, carpark-server 0 stars ([Teapawt](https://www.teapawt.org/fouzil_ali), [LinkedIn](https://uk.linkedin.com/in/fouzilali), via search snippet, [GitHub](https://github.com/fouzilali/carpark-server)). Eldar Hasanov: X 585, LinkedIn 1K, CheckWork 1 star ([Teapawt](https://www.teapawt.org/eldar_hsnv), [LinkedIn](https://www.linkedin.com/in/eldar-hasanov), via search snippet, [GitHub](https://github.com/eldarhasanov079)). |
| Distribution Signals | Portal launch post 122K views ([Doomers AI](https://doomers.ai/launches/clusy), Nov 2026), company LinkedIn 163 followers ([LinkedIn](https://uk.linkedin.com/company/fluid-compute), Dec 2026), @clusyio 213 X followers ([Teapawt](https://www.teapawt.org/clusyio), accessed Dec 2026), Clusy Notebook Product Hunt #23 ([Product Hunt](https://www.producthunt.com/leaderboard/daily/2026/7/1), Jul 2026, via search snippet). |
| Emails | ju@clusy.io (CEO), fouzil@clusy.io (CPO), eldar@clusy.io (CTO) ([SOMA](https://arxiv.org/html/2611.35142v1), Nov 2026), hi@clusy.io (product feedback) ([Portal launch](https://www.clusy.io/blog/portal-is-live), Nov 2026), support@clusy.io (support), legal@clusy.io (legal), privacy@clusy.io (privacy), security@clusy.io (security) ([Fluid Terms](https://fluid.sh/terms-of-use)). |
