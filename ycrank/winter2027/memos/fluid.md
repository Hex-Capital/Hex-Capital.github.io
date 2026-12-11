# Fluid

> Portable, stateful compute for AI workloads

| Field | Value |
|-------|-------|
| Website | https://fluid.sh/ |
| YC Page | https://www.ycombinator.com/companies/fluid |
| Batch | Winter 2027 ([Y Combinator](https://www.ycombinator.com/companies/fluid)) |
| Industry | B2B / B2B -> Infrastructure |
| Team Size | 3 ([Y Combinator](https://www.ycombinator.com/companies/fluid)) |
| Founder Count | 3 |
| Location | San Francisco, CA, USA |
| Tags | AIOps, Infrastructure |
| YC Partner | Vivian Midha Shen ([Y Combinator](https://www.ycombinator.com/companies/fluid)) |
| Emails | ju@clusy.io (CEO), eldar@fluid.sh and eldar@clusy.io (CTO), fouzil@clusy.io (CPO) ([SOMA paper](https://arxiv.org/html/2611.35142v1), [Eldar Hasanov](https://eldarhasanov.org/)), hi@fluid.sh (general), hi@clusy.io (press), support@clusy.io (support), legal@clusy.io (legal), privacy@clusy.io (privacy), security@clusy.io (security) ([Fluid Contact](https://fluid.sh/contact), [rebrand announcement](https://www.clusy.io/blog/clusy-is-now-fluid), [Fluid Terms](https://fluid.sh/terms-of-use)) |

## The Idea

- **Problem:** ML engineers running long Python training jobs on discounted spot GPUs can lose work when a cloud reclaims a machine, so they use periodic checkpoints or pay for on-demand capacity ([Fluid](https://fluid.sh/), [AWS Managed Spot Training](https://docs.aws.amazon.com/en_us/sagemaker/latest/dg/model-managed-spot-training.html)).
- **Approach:** Fluid captures supported Python objects, files, and environment state, reconstructs the running session on a compatible machine, and keeps the source running if a planned handoff fails ([SOMA paper, Nov 2026](https://arxiv.org/html/2611.35142v1)).
- **Differentiation:** Fluid moves supported live Python sessions across clouds, while SkyPilot recovers jobs from application checkpoints, Modal documents training recovery from checkpoints on its volumes, and Runpod offers GPU pods with persistent storage ([Fluid Docs](https://fluid.sh/docs), [SkyPilot Docs](https://docs.skypilot.ai/en/latest/examples/managed-jobs.html), [Modal Docs](https://modal.com/docs/guide/volumes), [Runpod Docs](https://docs.runpod.io/pods/storage/types)).
- **Business Model:** Fluid Compute sells prepaid GPU time billed by the minute with a five-minute minimum, while bring-your-own-cloud plans offer Free, Team at $1,200/month or $10,000/year, and custom Dedicated pricing ([Fluid Pricing, Dec 2026](https://fluid.sh/pricing)).
- **TAM/SAM:** Mordor Intelligence estimates the broader GPU orchestration market at $2.31B in 2026 with 28.71% projected CAGR through 2031, with no public TAM/SAM data found for the specific live-migration segment ([Mordor Intelligence, Sep 2026](https://www.mordorintelligence.com/industry-reports/gpu-orchestration-market)).
- **GTM / Distribution:** Fluid offers self-serve signup through its CLI and coding-agent integrations, direct checkout for Team, and demos for Dedicated deployments ([Fluid Quickstart](https://fluid.sh/docs/getting-started/quickstart), [Fluid Pricing](https://fluid.sh/pricing)).

## Defensibility

- **Moat today:** Fluid built its migration engine in-house, and ACM Middleware lists the founders’ paper describing transactional handoff across heterogeneous runtimes on its industry track ([Fluid About](https://fluid.sh/about), [ACM Middleware 2026 program](https://middleware-conf.github.io/2026/program/full-program/)).
- **Future moat:** [Inferred]: Supporting more framework and hardware combinations could make the runtime harder to replicate, while Fluid’s current documentation lists limits on which Python state it can move ([Fluid Docs](https://fluid.sh/docs)).
- **Market structure:** No structural barrier identified at this stage.
- **Commoditization risk:** SkyPilot already handles spot-job recovery with application checkpoints, and Modal supports GPU memory snapshots, giving buyers alternatives for parts of Fluid’s workflow ([SkyPilot Docs](https://docs.skypilot.ai/en/latest/examples/managed-jobs.html), [Modal Docs](https://modal.com/docs/guide/memory-snapshots)).

## Market & Traction

- **Traction signals:**
  - Fluid’s runtime launched as Portal on Oct 30, 2026, Clusy Inc. rebranded around Fluid on Dec 5, and Clusy Notebook remains available separately ([company rebrand announcement](https://www.clusy.io/blog/clusy-is-now-fluid), [Fluid changelog](https://fluid.sh/docs/help/changelog)).
  - Portal, the runtime now sold as Fluid, ran 2,000+ Python jobs, with over 41% average compute savings versus equivalent on-demand instances in the reported spot-job cohort ([founders’ SOMA paper, Nov 25, 2026](https://arxiv.org/html/2611.35142v1)).
  - Clusy Notebook recorded 15,000+ sessions ([founders’ SOMA paper, Nov 25, 2026](https://arxiv.org/html/2611.35142v1)).
  - Customer testimonial: Zilix CEO Brandon Tautuan says Clusy Notebook shortened its workflow for post-training open-weight models ([Clusy Notebook](https://www.clusy.io/notebook), undated).
  - Clusy Notebook ranked #23 on Product Hunt’s daily leaderboard ([Product Hunt](https://www.producthunt.com/products/clusy), [Hunted.space, Jul 1, 2026](https://www.hunted.space/product/clusy)).
  - Backed by Y Combinator and Founders, Inc. (round size and terms undisclosed in [Fluid About](https://fluid.sh/about) and [Founders, Inc.](https://founders.inc/portfolio/clusy/), Dec 2026).
  - YC admission covered by [Tech.az, Dec 7, 2026](https://tech.az/en/posts/azerbaijani-entrepreneur-eldar-hasanov-s-co-founded-startup-fluid-joins-y-combinator-7372) and [Dealroom News, Dec 8, 2026](https://dealroom.co/news/179842-azerbaijani-co-founded-fluid-joins-y-combinator-s-w27-batch/).
  - 458 company LinkedIn followers ([LinkedIn, Dec 11, 2026](https://www.linkedin.com/company/fluid-compute/)).
  - 0 open YC job postings ([YC Jobs, Dec 11, 2026](https://www.ycombinator.com/companies/fluid/jobs)).
- **Competitors:**
  - **SkyPilot** (over $20M raised, revenue unknown): Schedules jobs across clouds and clusters and restores application checkpoints after preemption, with a $20M seed led by Lux Capital ([SkyPilot, Jul 2026](https://skypilot.ai/blog/skypilot-the-company), [SkyPilot Docs](https://docs.skypilot.ai/en/latest/examples/managed-jobs.html)).
  - **Modal** (approximately $1.22B raised, over $1B annualized run rate): Offers managed GPU training clusters and snapshots to speed container startup, with a $750M Series D led by Accel ([Sacra](https://sacra.com/c/modal-labs/), [Modal, Oct 2026](https://modal.com/blog/1-billion-annualized-run-rate-series-d), [Modal Docs](https://modal.com/docs/guide/memory-snapshots)).
  - **Runpod** ($120.25M raised, over $325M ARR): Offers GPU pods and storage across its own cloud, with a $100M growth round led by Summit Partners ([CB Insights, via search snippet](https://www.cbinsights.com/company/runpod/financials), [Runpod funding, Jun 2026](https://www.runpod.io/press/runpod-raises-100m-summit-partners), [Runpod ARR, Oct 2026](https://www.runpod.io/press/runpod-325m-arr-new-cfo)).
- **Why now:** [Inferred]: AWS documented spot access to Blackwell training instances in June 2026, extending the opportunity for interruption recovery to workloads using that GPU generation ([AWS, Jun 2026](https://aws.amazon.com/blogs/machine-learning/optimize-model-training-on-amazon-sagemaker-ai-with-nvidia-blackwell/)).

## Founders & Team

- **Ju Lin (CEO):**
  - Background: Studied aerospace at Hong Kong Polytechnic University and earned an MSc in Applied Computational Science and Engineering at Imperial College London, co-founded EmoBay as CTO, and researched AI-assisted sensor-data processing ([Fluid About](https://fluid.sh/about), [Ju Lin](https://julin.org/)).
  - Twitter/X: @urjr1, 482 followers in a third-party snapshot ([YC founder profile](https://www.ycombinator.com/founders/ju-lin), [LaunchVideo](https://www.launchvideo.com/directory?page=4&sub=ai-infra-mlops-evals)).
  - LinkedIn: Headline unavailable in the public view, which lists Clusy Inc. and 1K followers ([LinkedIn, via search snippet](https://www.linkedin.com/in/linju)).
  - GitHub: @Thorkee, FusionFly, 7 stars ([GitHub, Dec 2026](https://github.com/Thorkee/FusionFly)).
  - Email: ju@clusy.io ([SOMA paper](https://arxiv.org/html/2611.35142v1)).
- **Eldar Hasanov (CTO):**
  - Background: Studied computer science at UC Berkeley, earned an MSc in Computing at Imperial, worked with NVIDIA Research on distributed training, and conducted research at USC and NASA ([YC founder profile](https://www.ycombinator.com/founders/eldar-hasanov), [Eldar Hasanov](https://eldarhasanov.org/)).
  - Twitter/X: @eldar_hsnv, 576 followers in a third-party snapshot ([YC founder profile](https://www.ycombinator.com/founders/eldar-hasanov), [teapawt, Nov 2026](https://www.nitter.gq/eldar_hsnv)).
  - LinkedIn: Headline unavailable in the public view, which lists Clusy Inc. and 1K followers ([LinkedIn, via search snippet](https://www.linkedin.com/in/eldar-hasanov)).
  - GitHub: @eldarhasanov079, CheckWork, 1 star ([GitHub profile](https://github.com/eldarhasanov079), [CheckWork repository, Dec 2026](https://github.com/NetMLSim/checkwork)).
  - Email: eldar@fluid.sh, eldar@clusy.io ([Eldar Hasanov](https://eldarhasanov.org/), [SOMA paper](https://arxiv.org/html/2611.35142v1)).
- **Fouzil Ali (CPO):**
  - Background: Earned a BEng in Computer Engineering at HKUST and an MSc at Imperial, built low-latency transaction systems at HSBC Technology, and researched physics models for computational fluid dynamics ([YC founder profile](https://www.ycombinator.com/founders/fouzil-ali), [Fluid About](https://fluid.sh/about)).
  - Twitter/X: @fouzil_ali, 102 followers in a third-party snapshot ([YC founder profile](https://www.ycombinator.com/founders/fouzil-ali), [Instalker, Nov 2026](https://instalker.org/fouzil_ali)).
  - LinkedIn: Headline unavailable in the public view, which lists clusy.io and 544 followers ([LinkedIn, via search snippet](https://uk.linkedin.com/in/fouzilali)).
  - GitHub: No public repos found.
  - Email: fouzil@clusy.io ([SOMA paper](https://arxiv.org/html/2611.35142v1)).
- **Co-founder relationship:** YC lists Lin, Hasanov, and Ali as its three active founders, all studied at Imperial College London, and older Clusy Inc. affiliations reflect the company’s former name ([YC roster](https://www.ycombinator.com/companies/fluid), [Fluid About](https://fluid.sh/about), [rebrand announcement](https://www.clusy.io/blog/clusy-is-now-fluid)).
- **Founder-market fit:** All three founders co-authored the live-migration research behind Fluid, Hasanov previously researched distributed training with NVIDIA, and Y Combinator and Founders, Inc. back the company ([SOMA paper](https://arxiv.org/html/2611.35142v1), [Fluid About](https://fluid.sh/about)).

## Key Risks

- **Runtime compatibility:** Open sockets, running threads, and files outside the working directory cannot travel in a checkpoint, limiting which jobs Fluid can resume intact ([Fluid Docs](https://fluid.sh/docs)).
- **Interruption recovery:** Azure Container Apps can reclaim a job without warning, losing progress after the last checkpoint, while Fluid Compute credits lost runtime if its automatic transfer fails ([Fluid changelog](https://fluid.sh/docs/help/changelog), [Fluid](https://fluid.sh/)).
- **Enterprise procurement:** Fluid handles connected-cloud credentials and has a SOC 2 Type I report available under confidentiality, with Type II outstanding ([Fluid Security, Dec 2026](https://fluid.sh/security)).
- **Name confusion:** [Inferred]: Vercel markets a serverless product called Fluid Compute, creating a risk of confusion in searches for Fluid’s hosted GPU service ([Vercel](https://vercel.com/fluid), [Fluid Pricing](https://fluid.sh/pricing)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | Broader GPU orchestration market of $2.31B in 2026, 28.71% projected CAGR through 2031 ([Mordor Intelligence, Sep 2026](https://www.mordorintelligence.com/industry-reports/gpu-orchestration-market)) |
| SAM | No public data found |
| Traction | Portal: 2,000+ Python jobs and over 41% average spot compute savings in the reported cohort. Clusy Notebook: 15,000+ sessions ([SOMA paper, Nov 2026](https://arxiv.org/html/2611.35142v1)). YC admission coverage ([Tech.az](https://tech.az/en/posts/azerbaijani-entrepreneur-eldar-hasanov-s-co-founded-startup-fluid-joins-y-combinator-7372), [Dealroom News](https://dealroom.co/news/179842-azerbaijani-co-founded-fluid-joins-y-combinator-s-w27-batch/), Dec 2026). |
| Revenue Signal | Fluid Compute GPU rates of $0.49–$3.00/hour, billed by the minute. Team at $1,200/month or $10,000/year. Dedicated on quote ([Fluid Pricing, Dec 2026](https://fluid.sh/pricing)). Reported revenue: No public data found. |
| Founders | Ju Lin (CEO), Imperial MSc and EmoBay co-founder/CTO. Eldar Hasanov (CTO), UC Berkeley and NVIDIA distributed-training research. Fouzil Ali (CPO), Imperial MSc and HSBC transaction systems ([YC](https://www.ycombinator.com/companies/fluid), [Fluid About](https://fluid.sh/about)). |
| Competitors | SkyPilot (over $20M raised, revenue unknown, checkpoint-based job recovery) ([SkyPilot](https://skypilot.ai/blog/skypilot-the-company), [SkyPilot Docs](https://docs.skypilot.ai/en/latest/examples/managed-jobs.html)). Modal (about $1.22B raised, over $1B annualized run rate, managed GPU clusters) ([Sacra](https://sacra.com/c/modal-labs/), [Modal](https://modal.com/blog/1-billion-annualized-run-rate-series-d)). Runpod ($120.25M raised, over $325M ARR, GPU pods) ([CB Insights, via search snippet](https://www.cbinsights.com/company/runpod/financials), [Runpod](https://www.runpod.io/press/runpod-325m-arr-new-cfo)). |
| Moat Signals | In-house migration engine and accepted ACM Middleware industry-track paper on transactional Python session migration ([Fluid About](https://fluid.sh/about), [ACM Middleware 2026 program](https://middleware-conf.github.io/2026/program/full-program/)) |
| Risk Factors | Checkpoint compatibility and provider-specific interruption behavior ([Fluid Docs](https://fluid.sh/docs), [Fluid changelog](https://fluid.sh/docs/help/changelog)), SOC 2 Type II outstanding ([Fluid Security](https://fluid.sh/security)) |
| Founder Reach | Ju Lin: X 482, LinkedIn 1K, FusionFly 7 stars ([LaunchVideo](https://www.launchvideo.com/directory?page=4&sub=ai-infra-mlops-evals), [LinkedIn, via search snippet](https://www.linkedin.com/in/linju), [GitHub](https://github.com/Thorkee/FusionFly)). Eldar Hasanov: X 576, LinkedIn 1K, CheckWork 1 star ([teapawt](https://www.nitter.gq/eldar_hsnv), [LinkedIn, via search snippet](https://www.linkedin.com/in/eldar-hasanov), [GitHub](https://github.com/NetMLSim/checkwork)). Fouzil Ali: X 102, LinkedIn 544 ([Instalker](https://instalker.org/fouzil_ali), [LinkedIn, via search snippet](https://uk.linkedin.com/in/fouzilali)). |
| Distribution Signals | 458 company LinkedIn followers ([LinkedIn, Dec 2026](https://www.linkedin.com/company/fluid-compute/)). Company X @fluid_sh, count not retrievable ([FinnaFund, Dec 2026](https://finnafund.com/companies/fluid)). Clusy Notebook #23 daily on Product Hunt ([Product Hunt](https://www.producthunt.com/products/clusy), [Hunted.space, Jul 2026](https://www.hunted.space/product/clusy)). |
| Emails | ju@clusy.io (CEO), eldar@fluid.sh and eldar@clusy.io (CTO), fouzil@clusy.io (CPO) ([SOMA paper](https://arxiv.org/html/2611.35142v1), [Eldar Hasanov](https://eldarhasanov.org/)). hi@fluid.sh (general), hi@clusy.io (press), support@clusy.io (support), legal@clusy.io (legal), privacy@clusy.io (privacy), security@clusy.io (security) ([Fluid Contact](https://fluid.sh/contact), [rebrand announcement](https://www.clusy.io/blog/clusy-is-now-fluid), [Fluid Terms](https://fluid.sh/terms-of-use)). |
