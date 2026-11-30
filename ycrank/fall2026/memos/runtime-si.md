# Runtime

> Fast, Reliable Agentic Robotics

| Field | Value |
|-------|-------|
| Website | https://runtime.si/ |
| YC Page | https://www.ycombinator.com/companies/runtime-si |
| Batch | Fall 2026 |
| Industry | Industrials / Industrials -> Manufacturing and Robotics |
| Team Size | 5 |
| Location | San Francisco, CA, USA |
| Tags | Robotics, Infrastructure, AI |
| YC Partner | Aaron Epstein |
| Emails | lemonzhong001@163.com (Liam Zhong’s published professional contact, [founder site](https://nz-liam-zhong.github.io/)), founders@runtime.si (shared founders’ inbox, [Runtime website](https://runtime.si/)) |

## The Idea

- **Problem:** Robot builders and operators spend engineering and operator time collecting demonstrations or teleoperating robots when tasks, layouts, or hardware change ([Runtime website](https://runtime.si/)).
- **Approach:** Runtime builds a simulation from robot observations, searches candidate actions, executes a selected plan on hardware, and synchronizes the simulation with physical outcomes ([Launch YC, Nov 2026](https://www.ycombinator.com/launches/Wkk-runtime-fast-reliable-agentic-robotics)).
- **Differentiation:** Viper0 searches for strategies in simulation and executes the resulting policies without per-action model inference, while Generalist GEN-1.5 adapts from a demonstration and Sereact Cortex learns from production fleet data through centralized retraining ([Runtime on X, Nov 2026, mirrored](https://www.teapawt.org/runtimesi/status/2124328160003227754), [Generalist](https://generalistai.com/blog/gen-1.5), [Sereact](https://sereact.ai/posts/series-b)).
- **Business Model:** No public data found.
- **TAM/SAM:** Mordor Intelligence projects the broader industrial robot intelligence software market at $2.04B in 2026 with 9.83% CAGR through 2031, and no public TAM/SAM data was found for simulation-based robot control specifically ([Mordor Intelligence, 2026](https://www.mordorintelligence.com/industry-reports/industrial-robot-intelligence-software-market)).
- **GTM / Distribution:** Runtime invited robot builders and deployers to contact it through its site and announced January early access through its YC launch ([Launch YC, Nov 2026](https://www.ycombinator.com/launches/Wkk-runtime-fast-reliable-agentic-robotics)).

## Defensibility

- **Moat today:** Runtime reports that increasing exploration from 16 to 128 attempts raised success on unseen layouts from under 20% to over 80% in its experiments ([Runtime website, Nov 2026](https://runtime.si/)).
- **Future moat:** [Inferred]: Execution traces could improve simulation calibration across tasks, with the public evidence currently limited to Runtime’s experiments ([Runtime website](https://runtime.si/)).
- **Market structure:** No structural barrier identified at this stage.
- **Commoditization risk:** Robot developers can build on NVIDIA Isaac Lab’s open-source GPU simulation tooling, which supplies parallel physics and supports multiple simulation engines ([NVIDIA Isaac Lab documentation](https://developer.nvidia.com/isaac/lab)).

## Market & Traction

- **Traction signals:**
  - Viper0 completed 10/10 physical manipulation tasks in 17 minutes in a company-run comparison, versus 8/10 in 25 minutes for GPT-6 Astra and 3/10 in 24 minutes for Fable 5.2 ([Runtime on X, Nov 22, 2026, mirrored](https://www.teapawt.org/runtimesi/status/2124328160003227754)).
  - 222,853 views on the Nov 5 launch post and 429 followers for @runtimesi in the retrieved snapshot ([Runtime on X, Nov 2026, mirrored](https://www.nitter.cf/runtimesi)).
  - 3 listed San Francisco openings across robotics software infrastructure, electrical engineering, and mechatronics ([YC Jobs, Nov 2026](https://www.ycombinator.com/companies/runtime-si/jobs)).
  - Founderland covered the simulation-based policy launch ([Founderland, Nov 9, 2026](https://www.founderland.ai/articles/runtime-launches-robot-policy-that-plans-in-simulation-no-tu-mw9iuw9j)).
  - Funding databases list a $125K YC seed entry in September and a $500K round in October, with no public company announcement reconciling the entries ([Dealroom](https://app.dealroom.co/companies/runtime_si), [aVenture Research, Nov 2026](https://aventure.vc/companies/runtime-si-san-francisco-ca-us), [Founderland, Nov 2026](https://www.founderland.ai/articles/runtime-launches-robot-policy-that-plans-in-simulation-no-tu-mw9iuw9j)).
  - Earlier Lambda Robotics data-center effort cited early pilots in a sales job listing ([YC Founding GTM listing, 2026, via search snippet](https://www.ycombinator.com/companies/runtimesi/jobs/UFzIOBo-founding-gtm)).
  - Earlier evaluation tooling announced SimInfinity with 10,000 planned simulation tasks in October, before the November robot-policy launch ([Runtime on X, Oct–Nov 2026, mirrored](https://www.nitter.cf/runtimesi)).
- **Competitors:**
  - Generalist (>$500M disclosed by June 2026, revenue unknown): GEN-1.5 learns from demonstrations, with a reported ~$200M August extension led by 8VC expanding its Series B to ~$600M ([Generalist funding](https://generalistai.com/blog/accelerating-the-next-phase-of-physical-ai), [GEN-1.5](https://generalistai.com/blog/gen-1.5), [TechCrunch, Aug 2026](https://techcrunch.com/2026/08/25/robotics-startup-generalist-reaches-3b-valuation-sources-say/)).
  - Skild AI (~$2.2B reported raised, >$100M self-reported ARR): Skild Brain learns across robot types and uses deployment data for post-training, with a $1.4B SoftBank-led Series C in January 2026 ([Premier Alternatives](https://www.premieralts.com/companies/skild-ai/funding-rounds), [Skild AI Series C](https://www.skild.ai/blogs/series-c), [Skild AI ARR, Sep 2026](https://www.skild.ai/blogs/skild-crosses-100m-arr)).
  - Sereact (>$145M raised, revenue unknown): Cortex uses production fleet data to retrain a centralized model, with its Headline-led Series B extended to $116M in July 2026 when Zalando joined ([Sereact](https://sereact.ai/posts/series-b), [YPOG, Jul 2026](https://www.ypog.law/en/press/deal-update-sereact-passionfroot-cyanis-ai-vorwerk-ventures-und-operations1)).
- **Why now:** [Inferred]: The October 2026 release of NVIDIA Isaac Lab 3.0 with parallel Newton physics and deformable-object simulation makes it easier to test candidate manipulation strategies in software ([NVIDIA, Oct 2026](https://forums.developer.nvidia.com/t/nvidia-isaac-lab-3-0-now-available/387354)).

## Founders & Team

- **Chen Peng (Co-founder and CEO):**
  - Background: Penn physics BA, GRASP and Penn Medicine research, and former BlackRock investment analyst, with no public direct business email or exit data found ([FounderTrace](https://foundertrace.com/founders/chen-peng/), [Startuply](https://startuply.vc/article/lambda-robotics-puts-its-first-autonomous-robots-inside-the-ai-data-center-re6xdr), [Founderland](https://www.founderland.ai/articles/runtime-launches-robot-policy-that-plans-in-simulation-no-tu-mw9iuw9j)).
  - Twitter/X: @chennpeng, 87 followers ([X profile mirror, Nov 2026](https://www.nitter.cf/chennpeng)).
  - LinkedIn: [Public profile identified](https://www.linkedin.com/in/chen-peng-6737681bb), headline not retrievable.
  - GitHub: No public repos found.
- **Liam Zhong (Co-founder and CTO):**
  - Background: Sun Yat-sen University B.Eng. and Penn GRASP robotics M.S.E. studies focused on control, reinforcement learning, and vision, with published contact lemonzhong001@163.com ([founder site](https://nz-liam-zhong.github.io/), [YC founder profile](https://www.ycombinator.com/founders/ningze-zhong)).
  - Twitter/X: No public personal account found.
  - LinkedIn: [Public profile identified](https://www.linkedin.com/in/liam-zhong-a62917388), headline not retrievable.
  - GitHub: @NZ-Liam-Zhong, `Awesome_AI_for_Robotics_Learning_Notes`, 29 stars ([GitHub, Nov 2026](https://github.com/NZ-Liam-Zhong)).
- **Yim Ying (Co-founder):**
  - Background: Penn engineering and full-stack robotics work focused on manipulation, manufacturing, and bringing robots into production, with no public direct business email or exit data found ([YC founder profile](https://www.ycombinator.com/founders/qingyun-ying)).
  - Twitter/X: No public account found.
  - LinkedIn: Headline not retrievable, 93 followers ([LinkedIn, 2026 cached profile, via search snippet](https://www.linkedin.com/in/yim-ying-46558235b)).
  - GitHub: No public repos found.
- **Co-founder relationship:** The founders identify Penn’s GRASP Lab as their shared affiliation ([Launch YC, Nov 2026](https://www.ycombinator.com/launches/Wkk-runtime-fast-reliable-agentic-robotics)).
- **Founder-market fit:** The team reports research in vision, control, reinforcement learning, and robot foundation models, with backing from YC, Pareto Holdings, and angels affiliated with NVIDIA, OpenAI, Google, Lambda, and Jane Street ([Launch YC](https://www.ycombinator.com/launches/Wkk-runtime-fast-reliable-agentic-robotics), [Zhong founder site](https://nz-liam-zhong.github.io/), [Runtime website](https://runtime.si/)).

## Key Risks

- **Production cycle time:** Runtime identified live-operation latency as unfinished at launch and later showed execution without per-action model inference in a company-run trial ([Launch YC, Nov 2026](https://www.ycombinator.com/launches/Wkk-runtime-fast-reliable-agentic-robotics), [Viper0 trial, Nov 2026](https://www.teapawt.org/runtimesi/status/2124328160003227754)).
- **Transfer to physical environments:** [Inferred]: Physical conditions absent from the scene model can invalidate simulated plans, which Runtime addresses by synchronizing its simulation against real observations ([Launch YC](https://www.ycombinator.com/launches/Wkk-runtime-fast-reliable-agentic-robotics)).
- **Market substitution:** [Inferred]: Buyers seeking task adaptation without fine-tuning can also evaluate Generalist’s demonstration-based approach ([Generalist GEN-1.5](https://generalistai.com/blog/gen-1.5)).
- **Name collision:** YC also lists a payments-oriented Runtime at runtm.com, so the domain and batch are necessary to attribute public signals ([YC robotics company](https://www.ycombinator.com/companies/runtime-si), [YC payments company](https://www.ycombinator.com/companies/runtime)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | $2.04B broader industrial robot intelligence software market in 2026, 9.83% CAGR through 2031 ([Mordor Intelligence, 2026](https://www.mordorintelligence.com/industry-reports/industrial-robot-intelligence-software-market)) |
| SAM | No public data found |
| Traction | Viper0 completed 10/10 tasks in 17 minutes in a company-run test ([Runtime on X, Nov 2026, mirrored](https://www.teapawt.org/runtimesi/status/2124328160003227754)). 3 open roles ([YC Jobs, Nov 2026](https://www.ycombinator.com/companies/runtime-si/jobs)). Launch coverage ([Founderland, Nov 2026](https://www.founderland.ai/articles/runtime-launches-robot-policy-that-plans-in-simulation-no-tu-mw9iuw9j)). |
| Revenue Signal | No public data found |
| Founders | Chen Peng (CEO), Penn physics and former BlackRock analyst ([FounderTrace](https://foundertrace.com/founders/chen-peng/), [Startuply](https://startuply.vc/article/lambda-robotics-puts-its-first-autonomous-robots-inside-the-ai-data-center-re6xdr)). Liam Zhong (CTO), Penn GRASP and robot control ([founder site](https://nz-liam-zhong.github.io/)). Yim Ying (Co-founder), Penn engineering and robot manipulation ([YC](https://www.ycombinator.com/founders/qingyun-ying)). |
| Competitors | Generalist (>$500M disclosed by June, revenue unknown, demonstration-based adaptation) ([Generalist](https://generalistai.com/blog/accelerating-the-next-phase-of-physical-ai), [GEN-1.5](https://generalistai.com/blog/gen-1.5)). Skild AI (~$2.2B reported raised, >$100M ARR, multi-robot foundation model) ([Premier Alternatives](https://www.premieralts.com/companies/skild-ai/funding-rounds), [Skild AI](https://www.skild.ai/blogs/skild-crosses-100m-arr)). Sereact (>$145M raised, revenue unknown, fleet-data retraining) ([YPOG](https://www.ypog.law/en/press/deal-update-sereact-passionfroot-cyanis-ai-vorwerk-ventures-und-operations1), [Sereact](https://sereact.ai/posts/series-b)). |
| Moat Signals | Company-reported unseen-layout success rose from under 20% to over 80% as exploration increased from 16 to 128 attempts ([Runtime website, Nov 2026](https://runtime.si/)) |
| Risk Factors | Live-operation latency ([Launch YC](https://www.ycombinator.com/launches/Wkk-runtime-fast-reliable-agentic-robotics)), overlapping demonstration-based adaptation ([Generalist](https://generalistai.com/blog/gen-1.5)), shared company name ([YC](https://www.ycombinator.com/companies/runtime)) |
| Founder Reach | Chen Peng: 87 X followers ([X mirror, Nov 2026](https://www.nitter.cf/chennpeng)). Liam Zhong: 29 GitHub stars on top repo ([GitHub, Nov 2026](https://github.com/NZ-Liam-Zhong)). Yim Ying: 93 LinkedIn followers ([LinkedIn, 2026 cached profile, via search snippet](https://www.linkedin.com/in/yim-ying-46558235b)). |
| Distribution Signals | 222,853 launch-post views and 429 X followers ([X mirror, Nov 2026](https://www.nitter.cf/runtimesi)). January early access announced ([Launch YC, Nov 2026](https://www.ycombinator.com/launches/Wkk-runtime-fast-reliable-agentic-robotics)). |
| Emails | lemonzhong001@163.com (Liam Zhong’s published professional contact, [founder site](https://nz-liam-zhong.github.io/)), founders@runtime.si (shared founders’ inbox, [Runtime website](https://runtime.si/)) |
