# AgentWeb

> we build reliable web infrastructure for agents

| Field | Value |
|-------|-------|
| Website | https://www.agentweb.us |
| YC Page | https://www.ycombinator.com/companies/agentweb |
| Batch | Winter 2027 ([Y Combinator](https://www.ycombinator.com/companies/agentweb)) |
| Industry | B2B / B2B -> Infrastructure |
| Team Size | 4 |
| Founder Count | 2 |
| Location | London, England, United Kingdom |
| Tags | Infrastructure, APIs |
| YC Partner | Ankit Gupta ([Y Combinator](https://www.ycombinator.com/companies/agentweb)) |
| Emails | egor.kzmv@gmail.com, Egor Kuzmichev’s published Relay developer contact ([Chrome Web Store](https://chromewebstore.google.com/detail/agentweb-relay/mmmenkiiajagmejcnoganfjnkhfpkdfj)); support@agentweb.us, shared support and sales inquiries ([AgentWeb Pricing](https://www.agentweb.us/pricing)) |

## The Idea

- **Problem** — Developers building agents for websites without public APIs rely on browser automation to complete tasks behind a login, where changes to the interface can break workflows and completion is hard to verify ([Y Combinator](https://www.ycombinator.com/companies/agentweb)).
- **Approach** — AgentWeb converts supported website workflows into maintained Action Maps that agents call through MCP or REST, returning structured results and verification receipts ([AgentWeb](https://www.agentweb.us/)).
- **Differentiation** — AgentWeb pre-maps callable actions by site, while Browserbase provides cloud browser sessions, Browser Use drives browsers with hosted or open-source agents, TinyFish runs goal-driven workflows, and Kernel adds persistent logins and payments to browser sessions ([AgentWeb](https://www.agentweb.us/), [Browserbase Docs](https://docs.browserbase.com/welcome/introduction), [Browser Use Docs](https://docs.browser-use.com/cloud/quickstart), [TinyFish Docs](https://docs.tinyfish.ai/), [Kernel](https://www.kernel.sh/blog/series-b-announcement)).
- **Business Model** — AgentWeb quotes by workload and meters one credit per verified action, with free account creation and index browsing, up to 20 free page reads per hour, and no charge for failed actions ([AgentWeb Pricing](https://www.agentweb.us/pricing)).
- **TAM/SAM** — No public TAM/SAM data found for this specific segment.
- **GTM / Distribution** — AgentWeb distributes through the MCP Registry and public developer guides, while CEO Andrey Marey leads discovery calls for businesses seeking specific site coverage ([Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/us.agentweb%2Fagentweb/versions/latest), [AgentWeb Guides](https://www.agentweb.us/guides/), [AgentWeb Demo](https://www.agentweb.us/demo)).

## Defensibility

- **Moat today** — Anchor Terminal counted 1,792 maps covering 1,783 sites and 8,713 actions in the public directory, and AgentWeb says it monitors backend changes and re-indexes affected sites ([Anchor Terminal, Oct 23, 2026](https://www.anchorterminal.com/tools/agentweb), [AgentWeb Security](https://www.agentweb.us/security)).
- **Future moat** — [Inferred]: Reusing execution patterns and learning from failures could lower the cost of adding and maintaining maps, with no public measurements of that cost effect ([AgentWeb Engineering Journal](https://www.agentweb.us/blog/what-we-have-learned/)).
- **Market structure** — No structural barrier identified at this stage.
- **Commoditization risk** — [Inferred]: Browser Use already supports rerunning workflows deterministically and could package recurring workflows as callable tools, although matching AgentWeb’s site coverage would require maintaining those workflows as sites change ([Felicis](https://www.felicis.com/blog/investing-in-browser-use), [AgentWeb Security](https://www.agentweb.us/security)).

## Market & Traction

- **Traction signals**
  - 510,000+ agent runs, company-reported, with no usage window disclosed ([AgentWeb About, accessed Dec 3, 2026](https://www.agentweb.us/about)).
  - Current Action Maps product publicly introduced on Oct 29, 2026, with a founder-reported demo completing 47 of 47 tasks at a 1.9-second median and $3 in total execution cost ([Marey’s X launch post, mirrored by teapawt, Oct 29, 2026](https://www.teapawt.net/Andrey__HQ/status/2115820959567368367)).
  - Customer testimonial: Suneet Singh used AgentWeb to curate an audience and run LinkedIn outreach for a private dinner ([Singh’s X post, mirrored by teapawt, Nov 13, 2026](https://www.teapawt.net/suneet21/status/2121319655885443120)).
  - Pareto Holdings and Angel Invest confirmed backing, with no public investment amounts found ([Edward Lando, LinkedIn, 2026](https://www.linkedin.com/posts/edwardlando_pareto-first-check-activity-7482812323770900480-2OYO), [Angel Invest portfolio](https://angelinvest.ventures/portfolio/agent-web)).
  - Product review published by Anchor Terminal ([Anchor Terminal, Oct 2026](https://www.anchorterminal.com/tools/agentweb)).
  - 281 followers on company X account `@_agentweb` ([teapawt X mirror, accessed Dec 3, 2026](https://www.teapawt.net/_agentweb)).
  - 0 active YC job postings ([YC Jobs, Dec 3, 2026](https://www.ycombinator.com/companies/agentweb/jobs)).
  - Prior product, **AgentWeb Relay** — Chrome extension using existing browser sessions, updated Mar 19, 2026, with no ratings as of the research date ([Chrome Web Store, accessed Dec 3, 2026](https://chromewebstore.google.com/detail/agentweb-relay/mmmenkiiajagmejcnoganfjnkhfpkdfj)).
- **Competitors**
  - **Browserbase** ($67.5M raised, $45M annualized revenue estimated by Sacra for Oct 2026) — rents cloud browsers and offers Stagehand for browser control, with a $40M Series B led by Notable Capital in Jun 2025 ([Sacra](https://sacra.com/c/browserbase/), [Browserbase](https://www.browserbase.com/about), [Browserbase Docs](https://docs.browserbase.com/welcome/introduction)).
  - **Browser Use** ($17M raised, revenue unknown) — offers an open-source browser agent and hosted browser execution, with a $17M seed led by Felicis in Mar 2025 ([Felicis](https://www.felicis.com/blog/investing-in-browser-use), [Browser Use Docs](https://docs.browser-use.com/cloud/quickstart)).
  - **TinyFish** ($47M raised, revenue unknown) — accepts goals for managed enterprise web workflows, with a $47M Series A led by ICONIQ in Aug 2025 ([TinyFish](https://www.tinyfish.ai/blog/the-web-outgrew-the-browser), [SetterVC](https://settervc.com/company/tinyfish)).
  - **Kernel** ($82M raised, revenue unknown) — provides cloud browsers with persistent logins and payment integrations, with a $60M Series B led by Lightspeed Venture Partners in Dec 2026 ([Kernel](https://www.kernel.sh/blog/series-b-announcement)).
- **Why now** — [Inferred]: Anthropic’s Dec 2025 donation of MCP to the Agentic AI Foundation gave AgentWeb a shared integration standard across agent clients, reducing the need for client-specific connectors ([Anthropic](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation), [AgentWeb](https://www.agentweb.us/)).

## Founders & Team

- **Andrey Marey (Co-founder and CEO)**
  - **Background** — Studied mathematics and computer science at Santa Clara University, built fraud-detection models at Group-IB, worked on AI agents at Integrail, and reports winning an NVIDIA GTC hackathon (direct business email: No public data found) ([YC founder profile](https://www.ycombinator.com/founders/andrey-marey), [Marey’s work history](https://www.andreymarey.com/work.html)).
  - **Twitter/X** — `@Andrey__HQ`, 6.2K followers ([YC founder profile](https://www.ycombinator.com/founders/andrey-marey), [Zamantika X mirror, accessed Dec 3, 2026](https://zamantika.com/en/profile/Andrey__HQ)).
  - **LinkedIn** — “Stealth,” indexed profile title ([LinkedIn, via search snippet](https://www.linkedin.com/in/andreymarey)).
  - **GitHub** — No public repos found.
- **Egor Kuzmichev (Co-founder and CTO)**
  - **Background** — Lists first-class honours at King’s College London and developed AgentWeb Relay, whose publisher profile gives `egor.kzmv@gmail.com` as his developer contact ([LinkedIn, via search snippet](https://uk.linkedin.com/in/egor-kuzmichev1206), [KCL Tech](https://techsummit.kcltech.co.uk/speakers), [Chrome Web Store](https://chromewebstore.google.com/detail/agentweb-relay/mmmenkiiajagmejcnoganfjnkhfpkdfj)).
  - **Twitter/X** — `@egor_kzmv`, 138 followers ([AgentWeb About](https://www.agentweb.us/about), [teapawt X mirror, accessed Dec 3, 2026](https://www.teapawt.net/egor_kzmv)).
  - **LinkedIn** — “Stealth,” indexed profile title ([LinkedIn, via search snippet](https://uk.linkedin.com/in/egor-kuzmichev1206)).
  - **GitHub** — No public repos found.
- **Co-founder relationship** — Marey describes Kuzmichev as a childhood friend, and AgentWeb and Angel Invest identify both as co-founders ([Marey, LinkedIn](https://www.linkedin.com/posts/andreymarey_personal-update-i-started-a-company-and-activity-7472579921362640896-w1Ze), [AgentWeb About](https://www.agentweb.us/about), [Angel Invest](https://angelinvest.ventures/portfolio/agent-web)).
- **Founder-market fit** — Marey’s prior work building AI agents and Kuzmichev’s work on authenticated website automation relate directly to the product, and public backers include YC, Pareto Holdings and Angel Invest ([YC founder profile](https://www.ycombinator.com/founders/andrey-marey), [KCL Tech](https://techsummit.kcltech.co.uk/speakers), [Edward Lando, LinkedIn](https://www.linkedin.com/posts/edwardlando_pareto-first-check-activity-7482812323770900480-2OYO), [Angel Invest](https://angelinvest.ventures/portfolio/agent-web)).

## Key Risks

- **Site changes** — Changes to third-party websites can break mapped workflows, and AgentWeb says it monitors backend changes and re-indexes affected sites ([AgentWeb Security](https://www.agentweb.us/security)).
- **Platform restrictions** — AgentWeb advertises LinkedIn messaging, and LinkedIn’s user agreement permits account restrictions and prohibits unauthorized automated messaging ([AgentWeb Sites](https://www.agentweb.us/sites), [LinkedIn User Agreement](https://www.linkedin.com/legal/user-agreement)).
- **Technical feasibility** — [Inferred]: The founder’s launch demo leaves production success rates across the catalog unverified, and Anchor Terminal’s October review left performance and task success untested ([Marey’s X launch post, mirrored by teapawt](https://www.teapawt.net/Andrey__HQ/status/2115820959567368367), [Anchor Terminal](https://www.anchorterminal.com/tools/agentweb)).
- **Name overlap** — AgentWeb’s name is shared by products including Emma by AgentWeb and agentweb.pro, and the company lists its domain and legal entity on its About page to distinguish them ([AgentWeb About](https://www.agentweb.us/about)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | No public data found |
| SAM | No public data found |
| Traction | 510,000+ runs ([AgentWeb About, accessed Dec 3, 2026](https://www.agentweb.us/about)); 47/47 launch demo tasks ([Marey’s X post, teapawt mirror, Oct 29, 2026](https://www.teapawt.net/Andrey__HQ/status/2115820959567368367)); named outreach testimonial ([Singh’s X post, teapawt mirror, Nov 13, 2026](https://www.teapawt.net/suneet21/status/2121319655885443120)); third-party review ([Anchor Terminal, Oct 2026](https://www.anchorterminal.com/tools/agentweb)); 281 company X followers ([teapawt, Dec 3, 2026](https://www.teapawt.net/_agentweb)); 0 YC job postings ([YC Jobs, Dec 3, 2026](https://www.ycombinator.com/companies/agentweb/jobs)); prior AgentWeb Relay extension had no ratings ([Chrome Web Store, Dec 3, 2026](https://chromewebstore.google.com/detail/agentweb-relay/mmmenkiiajagmejcnoganfjnkhfpkdfj)) |
| Revenue Signal | Custom quotes, one credit per verified action, no failed-action charges ([AgentWeb Pricing, Dec 3, 2026](https://www.agentweb.us/pricing)) |
| Founders | Andrey Marey (CEO), Santa Clara University, Group-IB, Integrail ([YC founder profile](https://www.ycombinator.com/founders/andrey-marey)); Egor Kuzmichev (CTO), King’s College London and AgentWeb Relay ([LinkedIn, via search snippet](https://uk.linkedin.com/in/egor-kuzmichev1206), [AgentWeb About](https://www.agentweb.us/about), [KCL Tech](https://techsummit.kcltech.co.uk/speakers)) |
| Competitors | Browserbase ($67.5M raised, $45M estimated annualized revenue, cloud browsers and Stagehand) ([Sacra](https://sacra.com/c/browserbase/), [Browserbase Docs](https://docs.browserbase.com/welcome/introduction)); Browser Use ($17M raised, revenue unknown, open-source browser agent) ([Felicis](https://www.felicis.com/blog/investing-in-browser-use)); TinyFish ($47M raised, revenue unknown, managed enterprise workflows) ([TinyFish](https://www.tinyfish.ai/blog/the-web-outgrew-the-browser), [SetterVC](https://settervc.com/company/tinyfish)); Kernel ($82M raised, revenue unknown, browser sessions with logins and payments) ([Kernel](https://www.kernel.sh/blog/series-b-announcement)) |
| Moat Signals | 1,792 mapped workflows across 1,783 sites in the October directory snapshot, with company-described monitoring and re-indexing ([Anchor Terminal, Oct 23, 2026](https://www.anchorterminal.com/tools/agentweb), [AgentWeb Security](https://www.agentweb.us/security)) |
| Risk Factors | Third-party site changes ([AgentWeb Security](https://www.agentweb.us/security)), restrictions on automated messaging ([LinkedIn User Agreement](https://www.linkedin.com/legal/user-agreement)), limited independent task testing ([Anchor Terminal](https://www.anchorterminal.com/tools/agentweb)) |
| Founder Reach | Andrey Marey: X 6.2K, LinkedIn 4K ([Zamantika X mirror](https://zamantika.com/en/profile/Andrey__HQ), [LinkedIn, via search snippet](https://www.linkedin.com/in/andreymarey)); Egor Kuzmichev: X 138, LinkedIn 674 ([teapawt X mirror](https://www.teapawt.net/egor_kzmv), [LinkedIn, via search snippet](https://uk.linkedin.com/in/egor-kuzmichev1206)) |
| Distribution Signals | Listed in the Official MCP Registry in Oct 2026 ([Ext Ops Panel](https://extops.dev/plugins/mcp/us.agentweb/agentweb)); public integration repository ([AgentWeb GitHub](https://github.com/AgentWeb-Labs/agentweb-mcp)); CEO-led discovery calls ([AgentWeb Demo](https://www.agentweb.us/demo)) |
| Emails | egor.kzmv@gmail.com, Egor Kuzmichev’s published Relay developer contact ([Chrome Web Store](https://chromewebstore.google.com/detail/agentweb-relay/mmmenkiiajagmejcnoganfjnkhfpkdfj)); support@agentweb.us, shared support and sales inquiries ([AgentWeb Pricing](https://www.agentweb.us/pricing)) |
