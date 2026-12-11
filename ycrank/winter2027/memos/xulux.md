# Xulux

> Prepare your devtool for agents

| Field | Value |
|-------|-------|
| Website | https://xulux.ai/ |
| YC Page | https://www.ycombinator.com/companies/xulux |
| Batch | Winter 2027 |
| Industry | B2B / B2B -> Engineering, Product and Design |
| Team Size | 2 |
| Founder Count | 2 |
| Location | San Francisco, CA, USA |
| Tags | Developer Tools, Reinforcement Learning, AI |
| YC Partner | Brad Flora |
| Emails | josh@xulux.ai ([Xulux product inquiries](https://xulux.ai/llms.txt)), service@xulux.ai ([Crunchbase company contact](https://www.crunchbase.com/organization/xulux)) |

## The Idea

- **Problem:** Developer-tool vendors can lose adoption when coding agents abandon setup or implementation, and teams currently investigate such failures with in-house harnesses and manual trace reviews ([Y Combinator](https://www.ycombinator.com/companies/xulux), [Apify event brief](https://luma.com/apify-agent-evals)).
- **Approach:** Xulux builds product-specific tasks and outcome verifiers, runs them across agent harnesses and interfaces such as CLI, MCP and skills, and traces failures to proposed fixes while adding regression cases as the product changes ([Xulux product notes](https://xulux.ai/llms.txt)).
- **Differentiation:** Xulux offers to build tests around a vendor’s workflows and propose fixes, while Scope tests pre-release use across UI, API, CLI and MCP, Oqoqo gives coding agents a framework to build evals, MCPJam gates MCP releases, and Braintrust ties evals to production traces ([Xulux](https://xulux.ai/llms.txt), [Swift Ventures](https://blog.swift.vc/humans-wont-use-your-software-agents-will-85b34c1fcb40), [Oqoqo](https://oqoqo.ai/), [Braintrust](https://www.braintrust.dev/blog/announcing-series-b)).
- **Business Model:** Xulux offers product-specific engagements with a 30-day refund window ([Xulux product notes](https://xulux.ai/llms.txt)). Website not accessible at time of research.
- **TAM/SAM:** Intel Market Research estimated the broader global AI agent evaluation and benchmarking software market at $21.8M in 2026, with 23.7% projected annual growth through 2034, and the report gives no separate estimate for developer-tool compatibility testing ([Intel Market Research, Nov 2026](https://www.intelmarketresearch.com/ai-agent-evaluationbenchmarking-software-market-66936)).
- **GTM / Distribution:** Xulux invites vendors to book a workflow-discovery call and distributes benchmark findings through LinkedIn, Hacker News and developer events ([Xulux](https://xulux.ai/llms.txt), [LinkedIn](https://www.linkedin.com/company/xulux-ai/), [Hacker News via Algolia](https://hn.algolia.com/api/v1/search?query=xulux), [Apify](https://luma.com/apify-agent-evals)).

## Defensibility

- **Moat today:** assistant-ui’s repository documents product-specific tasks, verifiers and a results grid for Claude Code, Codex and Cursor CLI ([assistant-ui GitHub, Sep 2026](https://github.com/assistant-ui/coding-agent-evals)).
- **Future moat:** [Inferred]: A growing library of validated failure cases could make a customer’s regression suite costly to recreate, but public evidence covers implementation and does not establish retention or reuse across customers ([assistant-ui GitHub](https://github.com/assistant-ui/coding-agent-evals)).
- **Market structure:** No structural barrier identified at this stage.
- **Commoditization risk:** Vercel publishes an agent-eval walkthrough that teams can implement with its AI Gateway and Sandbox, and MCPJam offers open-source cross-client testing ([Vercel](https://vercel.com/blog/agent-evals), [MCPJam](https://www.mcpjam.com/pricing)).

## Market & Traction

- **Traction signals:**
  - Current evals: Xulux’s first assistant-ui eval package landed in the customer’s public repository ([assistant-ui GitHub](https://github.com/assistant-ui/coding-agent-evals/commit/6c6c41c109d41dcab3e0a5ee42c507f2754cf230), [FinnaFund, Sep 1, 2026](https://finnafund.com/companies/xulux/timeline)).
  - Current evals: Xulux reported 179 benchmark runs comparing Claude Code and Codex on Apify, Bright Data and Firecrawl ([FinnaFund, Sep 2026](https://finnafund.com/companies/xulux/timeline)).
  - Prior AI Builder playground: assistant-ui merged the integration June 1, 2026, and Xulux reported about 800 app builders over seven days at the July rollout ([assistant-ui GitHub](https://github.com/assistant-ui/assistant-ui/pull/4019), [Xulux LinkedIn, Jul 2026](https://www.linkedin.com/posts/xulux-ai_excited-to-launch-with-assistant-ui-yc-w25-activity-7477484533135867905-c3o_)).
  - Customer testimonial: assistant-ui founder Simon Farshid said the prior AI Builder playground increased landing-page conversions, and Xulux separately reported 20% conversion versus about 4% for the docs-and-terminal flow ([FinnaFund’s review of Xulux’s case study, Nov 2026](https://finnafund.com/companies/xulux/claims)).
  - Financing: Employbl reported a $200K pre-seed dated October 6, 2026, Crunchbase lists Character on a pre-seed entry, and CB Insights lists $500K with YC as an investor ([Employbl, via search snippet](https://www.employbl.com/companies/xulux), [Crunchbase](https://www.crunchbase.com/organization/xulux), [CB Insights](https://www.cbinsights.com/company/xulux)).
  - Company reach: 71 LinkedIn followers, 6 X followers in a November mirror snapshot, and 543 estimated monthly website visits in Crunchbase’s November snapshot ([LinkedIn, Dec 2026](https://www.linkedin.com/company/xulux-ai/), [Teapawt, Nov 2026](https://www.teapaw.org/xulux_ai), [Crunchbase, Nov 2026](https://www.crunchbase.com/organization/xulux)).
  - YC directory listing dated November 9, 2026 by FinnaFund, with 0 jobs listed in December ([FinnaFund](https://finnafund.com/companies/xulux/timeline), [Y Combinator](https://www.ycombinator.com/companies/xulux)).
- **Competitors:**
  - **Scope** (funding undisclosed, revenue unknown): diagnoses pre-release agent failures across UI, API, CLI and MCP, with a June 2026 seed investment from Swift Ventures ([CB Insights](https://www.cbinsights.com/investor/swift-ventures), [Swift Ventures](https://blog.swift.vc/humans-wont-use-your-software-agents-will-85b34c1fcb40)).
  - **Oqoqo** (funding undisclosed, revenue unknown): provides managed infrastructure for teams’ coding agents to create and run benchmarks, with Sterling Road listed on its February 2026 seed ([Oqoqo](https://oqoqo.ai/), [CB Insights](https://www.cbinsights.com/company/oqoqo/financials)).
  - **MCPJam** (funding undisclosed, revenue unknown): provides MCP inspection, OAuth debugging and CI release gates, with Swift Ventures disclosing its investment in August 2026 ([MCPJam](https://www.mcpjam.com/), [Swift Ventures](https://blog.swift.vc/humans-wont-use-your-software-agents-will-85b34c1fcb40)).
  - **Braintrust** ($125M raised by summing disclosed amounts, revenue unknown): focuses on production tracing and evals, with an $80M Series B led by ICONIQ in February 2026 ([Frontier Ratings](https://emergingtechrisk.com/Frontier-Ratings/vendors/braintrust), [Braintrust](https://www.braintrust.dev/blog/announcing-series-b)).
- **Why now:** [Inferred]: Anthropic’s December 2025 donation of MCP to the Linux Foundation gave agent clients a shared standard for calling external tools, increasing the value of testing a vendor’s integration across clients ([Linux Foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation)).

## Founders & Team

- **Joshua Chung (Founder/CTO):** josh@xulux.ai is published for product inquiries ([Xulux](https://xulux.ai/llms.txt)).
  - **Background:** Studied applied mathematics at UC Berkeley, founded Polis, co-founded Primitiv and co-authored the assistant-ui playground integration ([YC](https://www.ycombinator.com/founders/joshua-chung), [FounderTrace](https://foundertrace.com/founders/joshua-chung/), [assistant-ui GitHub](https://github.com/assistant-ui/assistant-ui/pull/4019)).
  - **Twitter/X:** @joshychung, count not retrievable ([YC](https://www.ycombinator.com/founders/joshua-chung)).
  - **LinkedIn:** Profile linked by YC, headline not retrievable ([YC](https://www.ycombinator.com/founders/joshua-chung)).
  - **GitHub:** @ttokttokttok, assistant-ui fork with 1 star ([GitHub, Dec 2026](https://github.com/ttokttokttok)).
- **Vivek Shukla (Founder):** Direct business email — No public data found.
  - **Background:** Studied engineering at Jabalpur Engineering College and earned a PGDM at XLRI Jamshedpur, founded oneShotCodeGen, built telecom tooling at Amdocs and reports 1M downloads and 10× paid-user growth as founding PM at Cipla Digital Health ([YC founder profile](https://www.ycombinator.com/founders/vivek-shukla), [FounderTrace](https://foundertrace.com/founders/vivek-shukla/)).
  - **Twitter/X:** @weebhek, 149 followers ([Teapawt mirror, Dec 2026](https://www.nitter.cf/weebhek)).
  - **LinkedIn:** Xulux is the visible affiliation, with 2K followers and 500+ connections in the public snapshot ([LinkedIn, Jul 2026](https://www.linkedin.com/in/vivek-shukla-354977163)).
  - **GitHub:** @vivek100, oneShotCodeGen with 251 stars and AgenticGenUI with 103 stars ([GitHub, Dec 2026](https://github.com/vivek100)).
- **Co-founder relationship:** No public data on co-founder history.
- **Founder-market fit:** YC lists Chung and Shukla as the two active founders, and their joint assistant-ui integration pairs Chung’s prior software founding work with Shukla’s developer tooling and product experience ([YC](https://www.ycombinator.com/companies/xulux), [FounderTrace](https://foundertrace.com/companies/xulux/), [assistant-ui GitHub](https://github.com/assistant-ui/assistant-ui/pull/4019)).

## Key Risks

- **Repair validation:** YC describes automatic fixes, while Xulux’s product notes describe an illustrative workflow with a proposed fix and GitHub pull request, leaving production repair accuracy unverified ([YC](https://www.ycombinator.com/companies/xulux), [Xulux](https://xulux.ai/llms.txt)).
- **Benchmark coverage:** [Inferred]: Results may change across model, harness and interface combinations, and the assistant-ui suite mitigates this by comparing multiple configurations against shared tasks ([assistant-ui GitHub](https://github.com/assistant-ui/coding-agent-evals)).
- **Substitution:** [Inferred]: Vendors can use Vercel’s published workflow to build their own tests or use MCPJam’s release gates for MCP regressions, reducing the scope they need from a separate provider ([Vercel](https://vercel.com/blog/agent-evals), [MCPJam](https://www.mcpjam.com/)).
- **Name ambiguity:** An earlier XULUX GUI project used xulux.org, while YC identifies this company by xulux.ai and its founder roster ([Wolf Paulus](https://wolfpaulus.com/pdfs/TS-7122.pdf), [YC](https://www.ycombinator.com/companies/xulux)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | Broader AI agent evaluation and benchmarking software: $21.8M globally in 2026, 23.7% projected CAGR through 2034 ([Intel Market Research, Nov 2026](https://www.intelmarketresearch.com/ai-agent-evaluationbenchmarking-software-market-66936)) |
| SAM | No public data found |
| Traction | assistant-ui eval package ([GitHub, Sep 2026](https://github.com/assistant-ui/coding-agent-evals)), 179 self-reported benchmark runs ([FinnaFund, Sep 2026](https://finnafund.com/companies/xulux/timeline)), prior AI Builder playground with about 800 app builders in seven days and 20% reported conversion versus about 4% ([Xulux LinkedIn, Jul 2026](https://www.linkedin.com/posts/xulux-ai_excited-to-launch-with-assistant-ui-yc-w25-activity-7477484533135867905-c3o_), [FinnaFund, Nov 2026](https://finnafund.com/companies/xulux/claims)) |
| Revenue Signal | No public data found |
| Founders | Joshua Chung (Founder/CTO), UC Berkeley applied math, Polis and Primitiv ([YC](https://www.ycombinator.com/founders/joshua-chung), [FounderTrace](https://foundertrace.com/founders/joshua-chung/)); Vivek Shukla (Founder), XLRI, Cipla Digital Health and Amdocs ([YC](https://www.ycombinator.com/founders/vivek-shukla)) |
| Competitors | Scope (funding undisclosed, revenue unknown, pre-release agent testing) and MCPJam (funding undisclosed, revenue unknown, MCP release gates) ([Swift Ventures](https://blog.swift.vc/humans-wont-use-your-software-agents-will-85b34c1fcb40)), Oqoqo (funding undisclosed, revenue unknown, agent-operated benchmarks) ([Oqoqo](https://oqoqo.ai/), [CB Insights](https://www.cbinsights.com/company/oqoqo/financials)), Braintrust ($125M raised, revenue unknown, production observability) ([Frontier Ratings](https://emergingtechrisk.com/Frontier-Ratings/vendors/braintrust)) |
| Moat Signals | Product-specific tasks, verifiers and cross-harness reporting ([assistant-ui GitHub, Sep 2026](https://github.com/assistant-ui/coding-agent-evals)) |
| Risk Factors | Illustrative repair workflow ([Xulux](https://xulux.ai/llms.txt)), published harness-specific coverage ([assistant-ui GitHub](https://github.com/assistant-ui/coding-agent-evals)), overlapping self-service eval tooling ([Vercel](https://vercel.com/blog/agent-evals), [MCPJam](https://www.mcpjam.com/)) |
| Founder Reach | Chung: assistant-ui fork 1 star ([GitHub](https://github.com/ttokttokttok)); Shukla: X 149, LinkedIn 2K, oneShotCodeGen 251 stars ([Teapawt](https://www.nitter.cf/weebhek), [LinkedIn](https://www.linkedin.com/in/vivek-shukla-354977163), [GitHub](https://github.com/vivek100/oneShotCodeGen)) |
| Distribution Signals | Hacker News benchmark submission, 3 points ([Algolia, Sep 2026](https://hn.algolia.com/api/v1/search?query=xulux)), Apify’s Agent Evals Night speaker listing ([Apify, Nov 2026](https://luma.com/apify-agent-evals)), Ratel, AWS and Apify event speaker listing ([Luma, Dec 2026](https://luma.com/7cbss2mu)) |
| Emails | josh@xulux.ai ([Xulux product inquiries](https://xulux.ai/llms.txt)), service@xulux.ai ([Crunchbase company contact](https://www.crunchbase.com/organization/xulux)) |
