# Folsom AI

> Folsom is world's most effective agent on cost per task

| Field | Value |
|-------|-------|
| Website | https://folsom.ai |
| YC Page | https://www.ycombinator.com/companies/folsom-ai |
| Batch | Fall 2026 ([YC directory](https://www.ycombinator.com/companies/folsom-ai)) |
| Industry | B2B / B2B -> Productivity |
| Team Size | 2 |
| Location | San Francisco, CA, USA |
| Tags | Developer Tools, Enterprise Software, Cloud Computing |
| YC Partner | Aaron Epstein ([YC directory](https://www.ycombinator.com/companies/folsom-ai)) |
| Emails | adi@reasonmachines.com (CEO, [Adi Singh](https://www.adisingh.com/)), sven@reasonmachines.com (co-founder, [Sven Myhre on LinkedIn](https://www.linkedin.com/in/svemyh), via search snippet), founders@reasonmachines.com (investor inquiries, [Launch YC](https://www.ycombinator.com/launches/XUY-reason-the-most-efficient-agent-harness)), contact@reasonmachines.com (general and enterprise inquiries, [Folsom Contact](https://folsom.ai/contact)), founders@ara.so (prior Ara product feedback, [Ara Launch YC](https://www.ycombinator.com/launches/Qcm-ara-the-world-s-first-self-driving-ide)) |

## The Idea

- **Problem:** Engineering teams using coding agents such as Codex, Cursor, or Devin face inference bills and usage limits when delegating work that requires repository and infrastructure access ([Launch YC, Nov 2026](https://www.ycombinator.com/launches/XUY-reason-the-most-efficient-agent-harness)).
- **Approach:** Folsom keeps session state outside the execution sandbox, runs tool calls in parallel, and attaches to cloud VMs or local machines to turn issues or Slack requests into tested pull requests ([Blaxel, Sep 2026](https://blaxel.ai/blog/reason-machines-built-autonomous-swe-on-blaxel), [Folsom 1.1, Oct 2026](https://folsom.ai/blog/introducing-reason-agent-1-1), [YC directory](https://www.ycombinator.com/companies/folsom-ai)).
- **Differentiation:** Folsom emphasizes portable sessions and automatic failover across customer-supplied keys and subscriptions, while Cursor offers an editor with cloud agents and Devin offers event-triggered workflows and auto-triage; Folsom’s own benchmark reproduction reported $3.96 per attempt versus $4.89 for Codex at the same model and effort ([Launch YC](https://www.ycombinator.com/launches/XUY-reason-the-most-efficient-agent-harness), [Cursor](https://prod.cursor.com/blog/agent-computer-use), [Cognition](https://cognition.com/blog/series-e), [Folsom benchmarks, Dec 2026](https://folsom.ai/benchmarks)).
- **Business Model:** Folsom offers a free first task, Pro at $40 and Max at $200 per seat per month, a 20% annual discount, and metered API usage above plan allowances ([Folsom Pricing, Dec 2026](https://folsom.ai/pricing)).
- **TAM/SAM:** Menlo Ventures estimated $34B in enterprise AI coding spend in 2026, up 7.7× year over year, as a broader market proxy, with no public SAM estimate found ([Menlo Ventures, Nov 2026](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/)).
- **GTM / Distribution:** Folsom offers self-serve access via web, desktop, CLI, and Slack, promoted a $1,000 credit for YC companies, and is recruiting a GTM engineer for technical content, SEO, and community outreach ([Folsom marketing page](https://folsom.ai/?view=marketing), [Launch YC, Nov 2026](https://www.ycombinator.com/launches/XUY-reason-the-most-efficient-agent-harness), [YC job posting](https://www.ycombinator.com/companies/reason-machines/jobs/Sd6rTgj-gtm-engineer)). Website not accessible at time of research at the bare URL; the linked marketing page loaded.

## Defensibility

- **Moat today:** The engineering evidence includes cross-environment session state, a harness designed to reuse cached prompts, and an open-source agent networking repository with 1.8K stars ([Blaxel, Sep 2026](https://blaxel.ai/blog/reason-machines-built-autonomous-swe-on-blaxel), [Folsom 1.1, Oct 2026](https://folsom.ai/blog/introducing-reason-agent-1-1), [GitHub, Dec 2026](https://github.com/reason-machines/reason-network)).
- **Future moat:** [Inferred]: Saved instructions, recurring workflows, and connected tools could raise switching costs as teams configure them, with retention and migration costs still unquantified publicly ([Folsom seed announcement](https://folsom.ai/blog/announcing-our-5m-seed)).
- **Market structure:** No structural barrier identified at this stage.
- **Commoditization risk:** Cursor already runs agents on cloud computers, Devin can trigger work from Slack and GitHub, and Factory routes tasks across models to reduce token spend ([Cursor](https://prod.cursor.com/blog/agent-computer-use), [Cognition](https://cognition.com/blog/series-e), [Factory](https://factory.com/news/5-billion-valuation)).

## Market & Traction

- **Traction signals:**
  - $5M seed announced December 1, 2026, led by Base10 Partners with Inception Fund, Robinhood Ventures, Liquid 2 Ventures, YC, Spot VC, and Ritual Capital participating ([Folsom seed announcement](https://folsom.ai/blog/announcing-our-5m-seed)).
  - Reason, the current agent’s launch name, crossed 10,000 users in 14 days and reached 300 active customer Slack channels ([Adi Singh’s X post, mirrored Oct 22, 2026](https://nitter.gq/xadisingh/status/2113376154103247221)).
  - 20,000 users, 14,000 X followers, and 3M+ impressions reported four weeks after Reason launched ([Launch YC, Nov 2026](https://www.ycombinator.com/launches/XUY-reason-the-most-efficient-agent-harness)).
  - 15.2K X followers on @reasonmachines and 2,649 LinkedIn company followers ([X profile mirror, late Nov 2026](https://nitter.cf/reasonmachines), [LinkedIn, Dec 2026](https://www.linkedin.com/company/reasonmachines)).
  - 1.8K stars for the open-source `reason-network` repository ([GitHub, Dec 2026](https://github.com/reason-machines/reason-network)).
  - Customer testimonial: Collins reported that the agent surfaced nine issues and supplied reproduction steps, screenshots, and fixes ([Folsom homepage, Oct 21, 2026 testimonial](https://folsom.ai/?view=marketing)).
  - Databricks, Zoom, Docker, and ByteDance appear in Folsom’s engineer-adoption banner ([Folsom homepage, Dec 2026](https://folsom.ai/?view=marketing)).
  - Four open San Francisco roles across infrastructure, evaluations, GTM engineering, and video ([YC Jobs, Dec 2026](https://www.ycombinator.com/companies/folsom-ai/jobs)).
  - Reason ranked #8 for the day on October 14, 2026, following the prior Ara IDE launches, including Ara’s separate #8 daily finish on May 8, 2026 ([Product Hunt daily leaderboard](https://www.producthunt.com/leaderboard/daily/2026/10/14), [Ara on Product Hunt](https://www.producthunt.com/products/dereference-the-100x-ide/launches/ara-4), [Ara Launch YC](https://www.ycombinator.com/launches/Qcm-ara-the-world-s-first-self-driving-ide)).
- **Competitors:**
  - **Cursor** ($3.38B raised, $4B annualized revenue reported in June 2026): Editor with cloud agents and remote desktops, with a $2.3B Series D co-led by Accel and Coatue in November 2025 before SpaceX acquired it in August 2026 ([PitchBook](https://pitchbook.com/profiles/company/519419-89), [Forbes](https://www.forbes.com/sites/richardnieva/2026/06/08/cursor-4-billion-annualized-revenue/), [Cursor](https://prod.cursor.com/blog/agent-computer-use), [Institutional Investor](https://www.institutionalinvestor.com/article/coatue-joins-23-billion-bet-hot-ai-coding-platform)).
  - **Cognition / Devin** ($3.596B raised, $1B annualized revenue run rate in September 2026): Offers incident auto-triage and event-driven automations, with a Series E of over $2B led by a16z and Accel in September 2026 ([CB Insights, via search snippet](https://www.cbinsights.com/company/cognition-ai/financials), [Cognition Series E](https://cognition.com/blog/series-e), [Cognition revenue disclosure](https://cognition.com/blog/1b-run-rate)).
  - **Factory** (over $400M raised, $60M annualized revenue estimated for March 2026): Offers model routing and air-gapped deployments, with $200M raised in September 2026 from investors including Blackstone and Khosla Ventures ([Factory](https://factory.com/news/5-billion-valuation), [Sacra estimate](https://sacra.com/c/factory/)).
- **Why now:** Menlo Ventures identified Anthropic’s November 2025 release of Claude Opus 4.5 as a catalyst for delegating complex, multi-step tasks with limited human oversight ([Menlo Ventures, Nov 2026](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/)).

## Founders & Team

- **Adi Singh (Co-founder and CEO)** ([Blaxel on LinkedIn](https://www.linkedin.com/company/reasonmachines))
  - **Background:** Studied NLP, math, and computer science at UC Berkeley and EECS at NTNU, worked in applied ML at Scale AI, and co-founded Dereference to build a Rust IDE ([Adi Singh](https://www.adisingh.com/), [Launch YC](https://www.ycombinator.com/launches/XUY-reason-the-most-efficient-agent-harness)).
  - **Twitter/X:** @xadisingh, 3,223 followers ([PumpGTM, Nov 26, 2026](https://pumpgtm.com/x-chart/xadisingh)).
  - **LinkedIn:** “Building the future at reasonmachines.ai,” 5K followers, with direct business email adi@reasonmachines.com ([LinkedIn, via search snippet](https://www.linkedin.com/in/adisinghlink), [Adi Singh](https://www.adisingh.com/)).
  - **GitHub:** @adisinghstudent, with the company’s `reason-network` pinned at 1.8K stars ([GitHub, Dec 2026](https://github.com/adisinghstudent)).
- **Sven Myhre (Co-founder)** ([YC founder profile](https://www.ycombinator.com/founders/sveinung-myhre))
  - **Background:** Studied EECS at UC Berkeley as a NORAM Scholar and cybernetics and robotics at NTNU, worked at Equinor, Q-Free, and Wärtsilä, and chaired Cogito NTNU ([YC founder profile](https://www.ycombinator.com/founders/sveinung-myhre), [Sven Myhre](https://www.myhre.co/)).
  - **Twitter/X:** @svemyh, 5.0K followers ([OffMedian, Dec 2026](https://offmedian.com/kol/svemyh)).
  - **LinkedIn:** Reason Machines affiliation, 4K followers, and direct business email sven@reasonmachines.com ([LinkedIn, via search snippet](https://www.linkedin.com/in/svemyh)).
  - **GitHub:** @svemyh, with `DiscoverDCP` at two stars ([GitHub, Dec 2026](https://github.com/svemyh/DiscoverDCP)).
- **Co-founder relationship:** Both studied at UC Berkeley and NTNU and built the Ara IDE together ([Adi Singh](https://www.adisingh.com/), [Sven Myhre](https://www.myhre.co/), [Ara Launch YC](https://www.ycombinator.com/launches/Qcm-ara-the-world-s-first-self-driving-ide)).
- **Founder-market fit:** Singh’s IDE and applied-ML work and Myhre’s production ML experience cover the editor and execution problems behind Folsom’s agent, with backing from Base10 Partners and YC ([Launch YC](https://www.ycombinator.com/launches/XUY-reason-the-most-efficient-agent-harness), [Folsom seed announcement](https://folsom.ai/blog/announcing-our-5m-seed)).

## Key Risks

- **Provider dependency:** Model limits and third-party service changes can interrupt workflows, with automatic failover across configured credentials available to handle usage limits ([Launch YC](https://www.ycombinator.com/launches/XUY-reason-the-most-efficient-agent-harness), [Folsom Terms](https://folsom.ai/terms-of-service)).
- **Benchmark transfer:** [Inferred]: Reported cost savings may vary across workloads, since the published comparison uses a company-run reproduction of an older benchmark suite and sends readers to raw runs and scoring rules for verification ([Folsom benchmarks, Dec 2026](https://folsom.ai/benchmarks)).
- **Data governance:** Sessions can access granted local folders and send code or prompts to providers, with permissions scoped by the user and stored secrets encrypted at rest ([Folsom Download](https://folsom.ai/download), [Folsom Privacy Policy](https://folsom.ai/privacy-policy)).
- **Name ambiguity:** Startup Folsom uses “Folsom AI Meet Up” for a Sacramento-area event, creating a risk of attributing event activity to the San Francisco startup ([Granite City](https://granitecity.io/sessions/aws-startup-programs/), [YC directory](https://www.ycombinator.com/companies/folsom-ai)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | $34B enterprise AI coding spend in 2026, up 7.7× year over year ([Menlo Ventures, Nov 2026](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/)) |
| SAM | No public data found |
| Traction | 20,000 Reason users in four weeks ([Launch YC, Nov 2026](https://www.ycombinator.com/launches/XUY-reason-the-most-efficient-agent-harness)), 300 active customer Slack channels ([Adi Singh’s X post, mirrored Oct 2026](https://nitter.gq/xadisingh/status/2113376154103247221)), $5M seed ([Folsom, Dec 2026](https://folsom.ai/blog/announcing-our-5m-seed)) |
| Revenue Signal | Free first task, Pro $40 and Max $200 per seat per month, metered API overages ([Folsom Pricing, Dec 2026](https://folsom.ai/pricing)) |
| Founders | Adi Singh, co-founder and CEO, Scale AI and Dereference ([Blaxel on LinkedIn](https://www.linkedin.com/company/reasonmachines), [Adi Singh](https://www.adisingh.com/)). Sven Myhre, co-founder, UC Berkeley and Q-Free ([YC](https://www.ycombinator.com/founders/sveinung-myhre), [Sven Myhre](https://www.myhre.co/)). |
| Competitors | Cursor ($3.38B raised, $4B annualized revenue, editor and cloud agents, [PitchBook](https://pitchbook.com/profiles/company/519419-89), [Forbes](https://www.forbes.com/sites/richardnieva/2026/06/08/cursor-4-billion-annualized-revenue/), [Cursor](https://prod.cursor.com/blog/agent-computer-use)). Cognition ($3.596B raised, $1B annualized revenue run rate, incident triage, [CB Insights, via search snippet](https://www.cbinsights.com/company/cognition-ai/financials), [Cognition](https://cognition.com/blog/1b-run-rate), [Devin](https://cognition.com/blog/series-e)). Factory (over $400M raised, $60M estimated annualized revenue, air-gapped deployment, [Factory](https://factory.com/news/5-billion-valuation), [Sacra](https://sacra.com/c/factory/)). |
| Moat Signals | Persistent cross-environment sessions and 1.8K stars on the open-source network repository ([Blaxel, Sep 2026](https://blaxel.ai/blog/reason-machines-built-autonomous-swe-on-blaxel), [GitHub, Dec 2026](https://github.com/reason-machines/reason-network)) |
| Risk Factors | Third-party service dependence, benchmark transfer, connected-data governance ([Folsom Terms](https://folsom.ai/terms-of-service), [Folsom benchmarks](https://folsom.ai/benchmarks), [Folsom Privacy Policy](https://folsom.ai/privacy-policy)) |
| Founder Reach | Singh, X 3,223 and LinkedIn 5K ([PumpGTM](https://pumpgtm.com/x-chart/xadisingh), [LinkedIn, via search snippet](https://www.linkedin.com/in/adisinghlink)). Myhre, X 5.0K and LinkedIn 4K ([OffMedian](https://offmedian.com/kol/svemyh), [LinkedIn, via search snippet](https://www.linkedin.com/in/svemyh)). |
| Distribution Signals | Reason #8 daily ([Product Hunt, Oct 2026](https://www.producthunt.com/leaderboard/daily/2026/10/14)), 15.2K X followers ([X profile mirror, late Nov 2026](https://nitter.cf/reasonmachines)), 2,649 LinkedIn followers ([LinkedIn, Dec 2026](https://www.linkedin.com/company/reasonmachines)) |
| Emails | adi@reasonmachines.com (CEO, [Adi Singh](https://www.adisingh.com/)), sven@reasonmachines.com (co-founder, [Sven Myhre on LinkedIn](https://www.linkedin.com/in/svemyh), via search snippet), founders@reasonmachines.com (investor inquiries, [Launch YC](https://www.ycombinator.com/launches/XUY-reason-the-most-efficient-agent-harness)), contact@reasonmachines.com (general and enterprise inquiries, [Folsom Contact](https://folsom.ai/contact)), founders@ara.so (prior Ara product feedback, [Ara Launch YC](https://www.ycombinator.com/launches/Qcm-ara-the-world-s-first-self-driving-ide)) |
