# AgentWeb

> Reliable web infrastructure for agents

| Field | Value |
|-------|-------|
| Website | https://www.agentweb.us |
| YC Page | https://www.ycombinator.com/companies/agentweb |
| Batch | Winter 2027 ([YC directory](https://www.ycombinator.com/companies/agentweb)) |
| Industry | B2B / B2B -> Infrastructure |
| Team Size | 4 ([YC directory](https://www.ycombinator.com/companies/agentweb)) |
| Founder Count | 1 |
| Location | London, England, United Kingdom |
| Tags | Infrastructure, APIs |
| YC Partner | Ankit Gupta ([YC directory](https://www.ycombinator.com/companies/agentweb)) |
| Emails | egor@agentweb.us, Egor Kuzmichev’s SDK maintainer address ([npm registry](https://registry.npmjs.org/@agentweb-labs%2Fpartner)), egor.kzmv@gmail.com, his AgentWeb Relay publisher contact ([Chrome Web Store](https://chromewebstore.google.com/detail/agentweb-relay/mmmenkiiajagmejcnoganfjnkhfpkdfj)), support@agentweb.us, shared support inbox ([AgentWeb About](https://www.agentweb.us/about)) |

## The Idea

- **Problem:** Developers building agents for signed-in workflows such as bookings and form submissions use browser automation when vendor APIs are unavailable, and page changes can break workflows or leave completion hard to verify ([YC directory](https://www.ycombinator.com/companies/agentweb), [AgentWeb](https://www.agentweb.us/)).
- **Approach:** AgentWeb maintains site-specific Action Maps with typed inputs and permission scopes, exposes them through MCP and REST, and returns structured results with verification receipts ([AgentWeb](https://www.agentweb.us/), [AgentWeb Security](https://www.agentweb.us/security)).
- **Differentiation:** AgentWeb packages predefined workflows with completion receipts, Browserbase supplies managed browsers and the Stagehand SDK, and Browser Use supplies an open-source agent that navigates websites step by step ([AgentWeb comparison](https://www.agentweb.us/alternatives/browserbase-alternatives/), [Browserbase](https://www.browserbase.com/blog/series-b-and-beyond), [TechCrunch](https://techcrunch.com/2025/03/23/browser-use-the-tool-making-it-easier-for-ai-agents-to-navigate-websites-raises-17m/)).
- **Business Model:** AgentWeb quotes by workload, meters one credit per verified completed step, includes up to 20 free page reads per account per hour, and waives charges for failed actions ([AgentWeb Pricing](https://www.agentweb.us/pricing), Dec 2026).
- **TAM/SAM:** No public TAM/SAM data found for this specific segment
- **GTM / Distribution:** AgentWeb publishes setup guides for ChatGPT, Claude, Codex and Cursor, distributes a partner SDK through npm, and routes business inquiries to CEO-led demos ([AgentWeb platform guides](https://www.agentweb.us/for/), [npm registry](https://registry.npmjs.org/@agentweb-labs%2Fpartner), [AgentWeb Demo](https://www.agentweb.us/demo)).

## Defensibility

- **Moat today:** AgentWeb reported 1,462 mapped sites on Oct 20, 2026, and describes monitoring for backend changes and re-indexing affected sites ([AgentWeb comparison](https://www.agentweb.us/alternatives/browserbase-alternatives/), [AgentWeb Security](https://www.agentweb.us/security)).
- **Future moat:** [Inferred]: A history of site changes and verified outcomes could help AgentWeb repair mappings faster, but the company publishes no comparative repair-time data ([AgentWeb Security](https://www.agentweb.us/security), [FinnaFund](https://finnafund.com/companies/agentweb/legit)).
- **Market structure:** No structural barrier identified at this stage
- **Commoditization risk:** [Inferred]: Browserbase and Anchor Browser already provide browser automation infrastructure, so overlapping workflows can be built on their platforms, with site-specific implementation and verification still required ([Browserbase](https://www.browserbase.com/blog/series-b-and-beyond), [Gradient Ventures](https://www.gradient.com/blog/posts/anchor-browser/), [AgentWeb comparison](https://www.agentweb.us/alternatives/browserbase-alternatives/)).

## Market & Traction

- **Traction signals:**
  - 510,000+ agent runs on real websites, company-reported, with no paid-run breakdown ([AgentWeb login guide](https://www.agentweb.us/blog/how-ai-agents-handle-login-and-2fa/), Nov 23, 2026).
  - Hundreds of customers, founder-reported, with no exact count or paid/free split ([Andrey Marey on X via Teapawt, via search snippet](https://teapawt.org/andrey__hq), Nov 2026).
  - Customer testimonial: Jefferson Kim reported 33 minutes from open purchase order to purchase in a workflow using AgentWeb for some of its bots ([Jefferson Kim on X via Teapawt](https://www.teapaw.org/jeffersonmkim/status/2128595135219019967), Dec 3, 2026).
  - $1M raised before YC, according to Marey, with round terms undisclosed in the post ([Andrey Marey on X via Sotwe](https://www.sotwe.com/Andrey__HQ?lang=en), Dec 2026).
  - Public launch on Oct 29, 2026, with 47 of 47 live-site tasks completed at a 1.9-second median and $3 total demo cost, all company-reported ([AGI Hunt](https://agihunt.info/e/1a188477ccf3974152d6c643c3b), Oct 2026).
  - 22 MCP tools reviewed by Manufact ([Manufact](https://manufact.com/leaderboard/mcp-agentweb-us), Nov 11, 2026).
  - 304 followers on company X account `@_agentweb` ([X via Teapawt](https://www.teapaw.org/_agentweb), Dec 2026).
  - 1 GitHub star for the public MCP documentation repository ([GitHub](https://github.com/AgentWeb-Labs/agentweb-mcp), Dec 2026).
  - 0 open YC job postings ([YC Jobs](https://www.ycombinator.com/companies/agentweb/jobs), Dec 2026).
  - Earlier product, AgentWeb Relay: the Chrome-based relay was listed in March 2026 and had 0 ratings at review, while the October launch introduced the current Action Maps service ([Chrome Web Store](https://chromewebstore.google.com/detail/agentweb-relay/mmmenkiiajagmejcnoganfjnkhfpkdfj), Dec 2026; [AGI Hunt](https://agihunt.info/e/1a188477ccf3974152d6c643c3b), Oct 2026).
- **Competitors:**
  - Browserbase ($67.5M raised, nearly $50M reported annualized revenue): hosted browsers and Stagehand, with a $40M Series B led by Notable Capital in June 2025 ([Contrary Research](https://research.contrary.com/company/browserbase), [Browserbase](https://www.browserbase.com/blog/series-b-and-beyond), [Axomap citing The Information](https://axomap.com/maps/software-built-for-ai-agents), Nov 2026).
  - Browser Use ($17M raised, revenue unknown): open-source, model-driven browser navigation, with a $17M seed led by Felicis in March 2025 ([Forbes](https://tollbit.forbes.com/profile/browser-use/), [TechCrunch](https://techcrunch.com/2025/03/23/browser-use-the-tool-making-it-easier-for-ai-agents-to-navigate-websites-raises-17m/)).
  - Anchor Browser ($6M raised, revenue unknown): authenticated cloud browser sessions, with a $6M seed led by Blumberg Capital in October 2025 ([Blumberg Capital](https://blumbergcapital.com/news-insights/anchor-launches-reliable-browser-automation/), [Startup Nation Central](https://finder.startupnationcentral.org/company_page/anchor-browser?section=business)).
  - TinyFish ($47M raised, revenue unknown): enterprise agents for multistep workflows such as inventory monitoring, with a $47M Series A led by ICONIQ in August 2025 ([Built In](https://www.builtinsf.com/articles/tinyfish-launches-raises-47m-series-a-20250822), [MongoDB](https://www.mongodb.com/solutions/customer-case-studies/tinyfish)).
- **Why now:** [Inferred]: By the time MCP moved to Linux Foundation stewardship in December 2025, adoption by clients including ChatGPT, Claude and Cursor gave a single AgentWeb connector a distribution path across multiple agent platforms ([Linux Foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation), [AgentWeb platform guides](https://www.agentweb.us/for/)).

## Founders & Team

- **Andrey Marey (Founder and CEO):**
  - Background: Studied math and computer science at Santa Clara University, worked on fraud-detection ML at Group-IB and Stable Diffusion at Integrail, and reports winning an NVIDIA GTC hackathon ([YC founder profile](https://www.ycombinator.com/founders/andrey-marey), [The Santa Clara](https://www.thesantaclaraarchives.org/blog/the-rise-of-silicon-valleys-next-gen)). Direct business email: No public data found.
  - Twitter/X: `@Andrey__HQ`, 6.3K followers ([X via Sotwe](https://www.sotwe.com/Andrey__HQ?lang=en), Dec 2026).
  - LinkedIn: “Stealth” in the indexed profile title ([LinkedIn, via search snippet](https://www.linkedin.com/in/andreymarey)), 4,049 followers ([LinkedIn post page](https://www.linkedin.com/posts/andreymarey_super-excited-to-give-a-minor-update-that-activity-7482811024719372289-gKhW), Dec 2026 snapshot).
  - GitHub: No public repos found
- **Egor Kuzmichev (Founder and CTO, per AgentWeb):**
  - Background: Studied computer science at King’s College London, published AgentWeb Relay and maintains the partner SDK ([LinkedIn, via search snippet](https://uk.linkedin.com/in/egor-kuzmichev1206), [GitHub](https://github.com/parc1fal/ekuz-ipr), [Chrome Web Store](https://chromewebstore.google.com/detail/agentweb-relay/mmmenkiiajagmejcnoganfjnkhfpkdfj), [npm registry](https://registry.npmjs.org/@agentweb-labs%2Fpartner)). Business contacts: egor@agentweb.us for the SDK and egor.kzmv@gmail.com for Relay (npm registry and Chrome Web Store).
  - Twitter/X: `@egor_kzmv`, 143 followers ([X via Teapawt](https://www.teapaw.org/egor_kzmv), Dec 2026).
  - LinkedIn: “Stealth” in the indexed profile title, with 674 followers ([LinkedIn, via search snippet](https://uk.linkedin.com/in/egor-kuzmichev1206), Nov 2026 snapshot).
  - GitHub: `@parc1fal`, `ekuz-ipr`, 1 star ([GitHub](https://github.com/parc1fal/ekuz-ipr), Dec 2026).
- **Co-founder relationship:** YC’s Active Founders roster contains one distinct person, Marey, while AgentWeb and investor Angel Invest list Kuzmichev as founder and CTO, and Marey publicly describes him as his best friend and co-founder ([YC directory](https://www.ycombinator.com/companies/agentweb), [AgentWeb About](https://www.agentweb.us/about), [Angel Invest](https://angelinvest.ventures/portfolio/agent-web), [Marey on LinkedIn](https://www.linkedin.com/posts/andreymarey_super-excited-to-give-a-minor-update-that-activity-7482811024719372289-gKhW)).
- **Founder-market fit:** Marey’s machine-learning work at Integrail and Kuzmichev’s published browser integration and SDK work map to the product’s agent and execution layers, with backing disclosed by YC, Angel Invest and Marey for Pareto Holdings ([YC founder profile](https://www.ycombinator.com/founders/andrey-marey), [npm registry](https://registry.npmjs.org/@agentweb-labs%2Fpartner), [Angel Invest](https://angelinvest.ventures/portfolio/agent-web), [Marey on LinkedIn](https://www.linkedin.com/posts/andreymarey_super-excited-to-give-a-minor-update-that-activity-7482811024719372289-gKhW)).

## Key Risks

- **Platform restrictions:** AgentWeb lists LinkedIn messaging and connection actions, and LinkedIn says it may restrict accounts that use unauthorized automation ([AgentWeb Sites](https://www.agentweb.us/sites), [LinkedIn Help](https://www.linkedin.com/help/linkedin/answer/a1341543)).
- **Technical feasibility at scale:** Changes to a target site can invalidate mapped actions, and AgentWeb describes monitoring and re-indexing while its published launch results cover a company-run demo ([AgentWeb Security](https://www.agentweb.us/security), [AGI Hunt](https://agihunt.info/e/1a188477ccf3974152d6c643c3b)).
- **Credential custody:** AgentWeb holds customer credentials and sessions for signed-in actions, with per-user vault isolation and immediate session revocation on disconnect as documented controls ([AgentWeb Security](https://www.agentweb.us/security)).
- **Name confusion:** AgentWeb identifies Emma by AgentWeb and `useagentweb.com` as unrelated, so search results under the shared name can misattribute product or traction data ([AgentWeb About](https://www.agentweb.us/about)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | No public data found |
| SAM | No public data found |
| Traction | 510,000+ company-reported agent runs ([AgentWeb login guide](https://www.agentweb.us/blog/how-ai-agents-handle-login-and-2fa/), Nov 2026); hundreds of founder-reported customers ([Marey on X via Teapawt, via search snippet](https://teapawt.org/andrey__hq), Nov 2026); 33-minute purchase-order workflow ([Jefferson Kim on X via Teapawt](https://www.teapaw.org/jeffersonmkim/status/2128595135219019967), Dec 2026); $1M raised before YC, founder-reported ([Marey on X via Sotwe](https://www.sotwe.com/Andrey__HQ?lang=en), Dec 2026) |
| Revenue Signal | Five figures in ARR, founder-reported during a payment processor migration ([Marey on X via Teapawt](https://www.teapawt.net/Andrey__HQ/status/2123108901293871565), Nov 18, 2026); current custom quotes and one credit per verified completed action ([AgentWeb Pricing](https://www.agentweb.us/pricing), Dec 2026) |
| Founders | Andrey Marey (CEO), Group-IB and Integrail ML experience ([YC founder profile](https://www.ycombinator.com/founders/andrey-marey)); Egor Kuzmichev (CTO per company), King’s College London and partner SDK maintainer ([AgentWeb About](https://www.agentweb.us/about), [LinkedIn, via search snippet](https://uk.linkedin.com/in/egor-kuzmichev1206), [npm registry](https://registry.npmjs.org/@agentweb-labs%2Fpartner)) |
| Competitors | Browserbase ($67.5M raised, nearly $50M reported annualized revenue, hosted browsers and Stagehand) ([Contrary Research](https://research.contrary.com/company/browserbase), [Axomap](https://axomap.com/maps/software-built-for-ai-agents)); Browser Use ($17M raised, revenue unknown, open-source browser agent) ([Forbes](https://tollbit.forbes.com/profile/browser-use/)); Anchor Browser ($6M raised, revenue unknown, managed authenticated browsers) ([Blumberg Capital](https://blumbergcapital.com/news-insights/anchor-launches-reliable-browser-automation/)); TinyFish ($47M raised, revenue unknown, enterprise workflow agents) ([Built In](https://www.builtinsf.com/articles/tinyfish-launches-raises-47m-series-a-20250822)) |
| Moat Signals | 1,462 mapped sites reported Oct 20, 2026, with monitoring and re-indexing described by the company ([AgentWeb comparison](https://www.agentweb.us/alternatives/browserbase-alternatives/), [AgentWeb Security](https://www.agentweb.us/security)) |
| Risk Factors | Platform restrictions ([LinkedIn Help](https://www.linkedin.com/help/linkedin/answer/a1341543)), action-map maintenance and credential custody ([AgentWeb Security](https://www.agentweb.us/security)) |
| Founder Reach | Marey: X 6.3K, LinkedIn 4,049 ([Sotwe](https://www.sotwe.com/Andrey__HQ?lang=en), [LinkedIn](https://www.linkedin.com/posts/andreymarey_super-excited-to-give-a-minor-update-that-activity-7482811024719372289-gKhW)); Kuzmichev: X 143, LinkedIn 674, GitHub repo 1 star ([Teapawt](https://www.teapaw.org/egor_kzmv), [LinkedIn, via search snippet](https://uk.linkedin.com/in/egor-kuzmichev1206), [GitHub](https://github.com/parc1fal/ekuz-ipr)) |
| Distribution Signals | Oct 29 public launch ([AGI Hunt](https://agihunt.info/e/1a188477ccf3974152d6c643c3b), 2026); 304 company X followers ([Teapawt](https://www.teapaw.org/_agentweb), Dec 2026); MCP Registry listing and npm SDK ([AgentWeb About](https://www.agentweb.us/about)); earlier AgentWeb Relay extension, 0 ratings ([Chrome Web Store](https://chromewebstore.google.com/detail/agentweb-relay/mmmenkiiajagmejcnoganfjnkhfpkdfj), Dec 2026) |
| Emails | egor@agentweb.us, Egor Kuzmichev’s SDK maintainer address ([npm registry](https://registry.npmjs.org/@agentweb-labs%2Fpartner)); egor.kzmv@gmail.com, his AgentWeb Relay publisher contact ([Chrome Web Store](https://chromewebstore.google.com/detail/agentweb-relay/mmmenkiiajagmejcnoganfjnkhfpkdfj)); support@agentweb.us, shared support inbox ([AgentWeb About](https://www.agentweb.us/about)) |
