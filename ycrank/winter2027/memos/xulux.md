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
| Emails | service@xulux.ai (company contact, [Crunchbase](https://www.crunchbase.com/organization/xulux)) |

## The Idea

- **Problem:** Xulux says developer-tool vendors lose prospective customers when coding agents fail to implement their tools, and Anthropic documents an in-house alternative in which teams write tasks, run agents in test environments, and grade the results ([Y Combinator](https://www.ycombinator.com/companies/xulux), [Anthropic, Jan 2026](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)).
- **Approach:** Xulux generates YAML app-building tests from product features, runs them across models and agent harnesses, uses task-specific checks to trace failures, and reruns workflows as customers ship changes ([Xulux website, via search snippet](https://xulux.ai/), [Y Combinator](https://www.ycombinator.com/companies/xulux)).
- **Differentiation:** Xulux emphasizes generating and refreshing product-specific regression tests, while Lightsage publishes cross-agent rankings and endpoint scores, Amplifying benchmarks which products agents choose, Alpic bundles agent testing with MCP deployment, and MCPJam focuses on MCP server debugging and CI ([Xulux website, via search snippet](https://xulux.ai/), [Lightsage](https://lightsage.com/agent-usability), [Amplifying](https://amplifying.ai/), [Alpic](https://alpic.ai/about), [MCPJam](https://www.mcpjam.com/)).
- **Business Model:** No public data found (Website not accessible at time of research).
- **TAM/SAM:** No public TAM/SAM data found for this specific segment.
- **GTM / Distribution:** Xulux invites prospects to book a call so its team can identify workflows and build an evaluation suite, and it has shared a public benchmark comparing how coding agents use scraping tools ([Xulux website, via search snippet](https://xulux.ai/), [Xulux LinkedIn](https://www.linkedin.com/company/xulux-ai/)).

## Defensibility

- **Moat today:** No defensibility signals found in public sources.
- **Future moat:** [Inferred]: Customer-specific regression suites could accumulate failure histories that take time to recreate, but public evidence of accumulated coverage or switching costs is unavailable ([Xulux website, via search snippet](https://xulux.ai/)).
- **Market structure:** No structural barrier identified at this stage.
- **Commoditization risk:** [Inferred]: Developer-tool teams can assemble baseline evaluations using Anthropic’s published approach, while vendors that already run cross-agent tests, such as Lightsage, can extend their coverage into feature-level regression testing ([Anthropic, Jan 2026](https://www.anthropic.com/research/demystifying-evals-for-ai-agents), [Lightsage](https://lightsage.com/agent-usability)).

## Market & Traction

- **Traction signals:**
  - **Current product, agent evaluations:** Mantis dates Xulux’s YC directory debut to Nov 9, 2026, and the YC profile describes the evaluations product ([Mantis](https://mantisai.in/new-products/y-combinator), [Y Combinator](https://www.ycombinator.com/companies/xulux)).
  - **Current product, public benchmark:** Xulux tested Apify, Firecrawl, and Bright Data with Claude Code and Codex (Sep 2026, [Xulux LinkedIn](https://www.linkedin.com/company/xulux-ai/), [Vivek Shukla on X, mirrored by Teapawt](https://www.teapawt.net/weebhek)).
  - **Prior product, AI Playgrounds:** Xulux introduced the product in Jun 2026 and reported that about 800 assistant-ui playground users built an app in the seven days leading up to its Jul 6 update ([Xulux on X, mirrored by Teapawt](https://www.teapaw.org/xulux_ai), [assistant-ui Playground](https://www.assistant-ui.com/playground)).
  - **Prior product, AI Playgrounds:** Xulux reported that 20% of assistant-ui playground users reached a working prototype and downloaded the code ([Xulux on X, mirrored by Teapawt, Jul 2026](https://www.teapaw.org/xulux_ai)).
  - **Prior product, AI Playgrounds:** Customer testimonial: assistant-ui founder Simon Farshid said Xulux helped increase landing-page conversions ([Xulux on X, mirrored by Teapawt, Jul 2026](https://www.teapaw.org/xulux_ai)).
  - **Funding:** CB Insights lists $500K raised and names Y Combinator as an investor, and Crunchbase separately lists Character as a pre-seed investor (Nov 2026 snapshots, [CB Insights](https://www.cbinsights.com/company/xulux), [Crunchbase](https://www.crunchbase.com/organization/xulux)).
  - **Company reach:** 62 LinkedIn followers, 8 X followers, and 543 estimated monthly website visits ([LinkedIn, Dec 2026](https://www.linkedin.com/company/xulux-ai/), [Teapawt X mirror, Nov 2026](https://www.teapaw.org/xulux_ai), [Crunchbase, Nov 2026 snapshot](https://www.crunchbase.com/organization/xulux)).
  - **Hiring:** 0 open roles on YC (Dec 2026, [Y Combinator](https://www.ycombinator.com/companies/xulux)).
- **Competitors:**
  - **Lightsage** ($4M raised, revenue unknown): Sandboxed API, MCP, and CLI testing with endpoint scores and public rankings, funded by a Sep 2026 seed round led by Nexus Venture Partners ([Lightsage product](https://lightsage.com/agent-usability), [Lightsage funding announcement](https://lightsage.com/blog/lightsage-raises-4m-to-build-agent-led-growth-platform), [CB Insights](https://www.cbinsights.com/company/lightsage/financials)).
  - **Alpic** ($6M raised, revenue unknown): Agent-readiness testing alongside MCP infrastructure and app deployment, funded by a Sep 2025 pre-seed round led by Partech ([Alpic](https://alpic.ai/about), [Partech](https://partechpartners.com/news/alpic-raises-6-million-in-pre-seed-funding-to-build-the-first-mcp-native-cloud-platform)).
  - **Amplifying** (funding unknown, revenue unknown): Benchmarks which products coding agents select and analyzes what agents build ([Amplifying](https://amplifying.ai/)).
  - **MCPJam** ($6K in disclosed Catalyst program support, total raised unknown, revenue unknown): Open-source MCP inspection, cross-client testing, and CI checks ([MCPJam](https://www.mcpjam.com/), [Open Core Ventures, Sep 2025](https://opencoreventures.com/insights/postman-for-mcp-mcpjam-launches/)).
- **Why now:** [Inferred]: Claude Code’s May 2025 general release brought agent-driven implementation into IDEs and GitHub Actions, giving tool vendors a new environment in which to test onboarding and integration failures ([Anthropic, May 2025](https://www.anthropic.com/news/claude-4)).

## Founders & Team

- **Vivek Shukla (Co-founder and CEO):**
  - **Background:** Shukla studied engineering at Jabalpur Engineering College and earned a PGDM at XLRI Jamshedpur, built internal tools at Amdocs, was a founding PM at Cipla Digital Health, and founded oneShotCodeGen ([Y Combinator](https://www.ycombinator.com/founders/vivek-shukla), [FounderTrace](https://foundertrace.com/founders/vivek-shukla/), [Fundraising Fox, CEO title](https://fundraisingfox.com/companies/xulux)). Direct business email — No public data found.
  - **Twitter/X:** @weebhek, 146 followers ([YC founder profile](https://www.ycombinator.com/founders/vivek-shukla), [Teapawt X mirror, Dec 2026, via search snippet](https://www.teapawt.net/weebhek)).
  - **LinkedIn:** Xulux affiliation and 2K followers ([LinkedIn public profile, via search snippet](https://www.linkedin.com/in/vivek-shukla-354977163)); headline unavailable.
  - **GitHub:** @vivek100, oneShotCodeGen with 251 stars ([GitHub, Dec 2026](https://github.com/vivek100/oneShotCodeGen)).
- **Joshua Chung (Co-founder and CTO):**
  - **Background:** Chung studied applied mathematics at UC Berkeley, founded POLIS, co-founded Primitiv, and published cross-agent benchmark findings at Xulux ([Y Combinator](https://www.ycombinator.com/founders/joshua-chung), [FounderTrace](https://foundertrace.com/founders/joshua-chung/), [Xulux LinkedIn](https://www.linkedin.com/company/xulux-ai/)). Direct business email — No public data found.
  - **Twitter/X:** @joshychung, count not retrievable ([YC founder profile](https://www.ycombinator.com/founders/joshua-chung)).
  - **LinkedIn:** Profile linked by YC, headline and follower count not retrievable ([YC founder profile](https://www.ycombinator.com/founders/joshua-chung)).
  - **GitHub:** No public repos found.
- **Co-founder relationship:** No public data on co-founder history.
- **Founder-market fit:** Shukla built developer tools and led product growth at Cipla Digital Health, while Chung has run cross-agent benchmarks at Xulux, whose YC primary partner is Brad Flora ([YC founder profile](https://www.ycombinator.com/founders/vivek-shukla), [Xulux LinkedIn](https://www.linkedin.com/company/xulux-ai/), [YC company profile](https://www.ycombinator.com/companies/xulux)).

## Key Risks

- **Technical feasibility:** [Inferred]: Model and harness changes can invalidate a passing test or alter the apparent cause of a failure, which Xulux addresses with cross-harness runs, task-specific checks, and regression reruns ([Xulux website, via search snippet](https://xulux.ai/), [Anthropic, Jan 2026](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)).
- **Substitution:** [Inferred]: Buyers can get overlapping agent testing from Lightsage or buy it alongside MCP deployment through Alpic ([Lightsage](https://lightsage.com/agent-usability), [Alpic](https://alpic.ai/about)).
- **Conversion evidence:** [Inferred]: The assistant-ui results measure use of the earlier AI Playgrounds product, leaving the effect of the current evaluations product on customer conversion unmeasured in public sources ([Xulux LinkedIn](https://www.linkedin.com/company/xulux-ai/), [Y Combinator](https://www.ycombinator.com/companies/xulux)).
- **Name ambiguity:** The Xulux name is shared with a Lucerne energy consultancy at xulux.ch, so matching records by name alone can attribute them to the wrong company ([XULUX GmbH](https://www.xulux.ch/), [Y Combinator](https://www.ycombinator.com/companies/xulux)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | No public data found |
| SAM | No public data found |
| Traction | Current product: public scraping-tool benchmark ([Xulux LinkedIn](https://www.linkedin.com/company/xulux-ai/), Sep 2026). Prior product, AI Playgrounds: about 800 assistant-ui app builders in seven days and 20% prototype-and-code-download rate ([Xulux on X, Teapawt mirror](https://www.teapaw.org/xulux_ai), Jul 2026). |
| Revenue Signal | No public data found |
| Founders | Vivek Shukla (Co-founder and CEO), Cipla Digital Health founding PM and oneShotCodeGen founder ([YC](https://www.ycombinator.com/founders/vivek-shukla), [FounderTrace](https://foundertrace.com/founders/vivek-shukla/), [Fundraising Fox](https://fundraisingfox.com/companies/xulux)). Joshua Chung (Co-founder and CTO), UC Berkeley applied mathematics and prior POLIS founder ([YC](https://www.ycombinator.com/founders/joshua-chung), [FounderTrace](https://foundertrace.com/founders/joshua-chung/)). |
| Competitors | Lightsage ($4M raised, revenue unknown, endpoint scores and rankings) ([Lightsage](https://lightsage.com/agent-usability), [CB Insights](https://www.cbinsights.com/company/lightsage/financials)). Alpic ($6M raised, revenue unknown, MCP deployment and testing) ([Alpic](https://alpic.ai/about), [Partech](https://partechpartners.com/news/alpic-raises-6-million-in-pre-seed-funding-to-build-the-first-mcp-native-cloud-platform)). Amplifying (funding and revenue unknown, product-selection benchmarks) ([Amplifying](https://amplifying.ai/)). MCPJam ($6K in program support, total funding and revenue unknown, MCP debugging and CI) ([Open Core Ventures](https://opencoreventures.com/insights/postman-for-mcp-mcpjam-launches/), [MCPJam](https://www.mcpjam.com/)). |
| Moat Signals | No public data found |
| Risk Factors | Cross-harness regression testing, overlapping agent-testing products, shared company name ([Xulux website, via search snippet](https://xulux.ai/), [Lightsage](https://lightsage.com/agent-usability), [XULUX GmbH](https://www.xulux.ch/)). |
| Founder Reach | Vivek Shukla: 146 X followers, 2K LinkedIn followers, 251 GitHub stars on oneShotCodeGen ([Teapawt, via search snippet](https://www.teapawt.net/weebhek), [LinkedIn, via search snippet](https://www.linkedin.com/in/vivek-shukla-354977163), [GitHub](https://github.com/vivek100/oneShotCodeGen)). Joshua Chung: @joshychung, count not retrievable ([YC founder profile](https://www.ycombinator.com/founders/joshua-chung)). |
| Distribution Signals | 62 LinkedIn followers ([LinkedIn](https://www.linkedin.com/company/xulux-ai/), Dec 2026), 8 X followers ([Teapawt mirror](https://www.teapaw.org/xulux_ai), Nov 2026), 543 estimated monthly website visits ([Crunchbase](https://www.crunchbase.com/organization/xulux), Nov 2026 snapshot). |
| Emails | service@xulux.ai (company contact, [Crunchbase](https://www.crunchbase.com/organization/xulux)) |
