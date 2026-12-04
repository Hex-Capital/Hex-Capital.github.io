# ProtoFlow AI

> AI Native PCB Design. From prompt to verifiable output.

| Field | Value |
|-------|-------|
| Website | https://www.protoflow.ai/ |
| YC Page | https://www.ycombinator.com/companies/protoflow-ai |
| Batch | Winter 2027 |
| Industry | B2B / B2B -> Engineering, Product and Design |
| Team Size | 2 |
| Founder Count | Unknown |
| Location | Austin, TX, USA |
| Tags | Design Tools, Electronics, AI |
| YC Partner | Harshita Arora |
| Emails | admin@protoflow.ai (shared inbox for support, partnerships, and press, [ProtoFlow Contact](https://www.protoflow.ai/contact)) |

## The Idea

- **Problem:** Hardware engineers using KiCad can spend design time searching distributors and datasheets, then manually drawing missing symbols and footprints, as Rishik Boddeti describes from his work on a medical-device board ([ProtoFlow About](https://www.protoflow.ai/about)).
- **Approach:** ProtoFlow turns a plain-English brief into an editable schematic using distributor-listed parts, then supports component placement, routing, electrical and design-rule checks, SPICE simulation, and manufacturing file export in the desktop editor ([ProtoFlow Docs](https://www.protoflow.ai/docs), [YC](https://www.ycombinator.com/companies/protoflow-ai)).
- **Differentiation:** ProtoFlow combines a desktop editor and native KiCad files with prompt-to-layout generation, while Flux runs its editor in the browser, Quilter starts with a completed schematic, and Circuit Mind generates schematics and bills of materials from a system architecture ([ProtoFlow](https://www.protoflow.ai/protoflow), [Flux Docs](https://docs.flux.ai/Introduction/claude-code-to-flux), [Quilter Docs](https://docs.quilter.ai/get-started/quickstart), [Circuit Mind](https://www.circuitmind.io/product)).
- **Business Model:** The full editor has a free tier, Pro is $19.99/month with a 7-day trial, Max is $39.99/month, Ultra 10× is $199.99/month, standalone AI credits start at $1 for 10, and Enterprise uses custom seat contracts ([ProtoFlow Pricing](https://www.protoflow.ai/pricing), Dec 2026).
- **TAM/SAM:** Grand View Research estimates the global PCB design software and services market at $6.1B in 2026 with 12.8% forecast CAGR through 2033, and no public SAM estimate was found for AI-native PCB design ([Grand View Research](https://www.grandviewresearch.com/industry-analysis/pcb-design-software-market-report), 2026).
- **GTM / Distribution:** ProtoFlow distributes through free desktop downloads, a web-based KiCad checker, Product Hunt, Discord, and student hackathon sponsorship, with demos offered for enterprise buyers ([ProtoFlow](https://www.protoflow.ai/), [KiCad checker](https://www.protoflow.ai/tools/kicad-design-checker), [Product Hunt](https://www.producthunt.com/products/protoflow-2), [Contact](https://www.protoflow.ai/contact), [ReverieHacks](https://reverie-hacks-2026.devpost.com/)).

## Defensibility

- **Moat today:** ProtoFlow’s native router, paired with its Studio agent, cleared KiCad checks on 99 of 99 small benchmark boards in company-run tests, with one rerun after a file-save fix ([ProtoFlow benchmark](https://www.protoflow.ai/benchmarks/pcbworld-bench), Oct 2026).
- **Future moat:** [Inferred]: Design edits and verification results from users who enable data sharing could improve future outputs, with dataset scale and resulting performance gains unverified ([ProtoFlow Terms](https://www.protoflow.ai/terms)).
- **Market structure:** No structural barrier identified at this stage.
- **Commoditization risk:** Flux already uses third-party models such as Claude for comparable schematic and layout work, and Cadence has announced an agent that integrates placement, routing, and manufacturing checks into Allegro ([Flux Docs](https://docs.flux.ai/Introduction/claude-code-to-flux), [Cadence](https://newsroom.cadence.com/press-releases/press-release-details/2026/Cadence-Introduces-AuraStack-AI-Super-Agent-the-Worlds-First-Agentic-AI-Platform-for-PCB-and-Advanced-Packaging/default.aspx)).

## Market & Traction

- **Traction signals:**
  - 1,200+ users and 25 paying subscribers ([Ayden Fisher on LinkedIn](https://www.linkedin.com/posts/aydenfisher_after-6-months-of-iterating-and-building-activity-7478039788500140033-PQJG), Jul 2026, via search snippet).
  - 20,000+ downloads since May and use by engineers at 500+ companies ([Dominic Schwarzenbach’s X post, mirrored by teapawt](https://teapawt.org/dominicmakes/status/2128508808523596155), Dec 3, 2026).
  - 800 daily users designing boards ([Rishik Boddeti’s X posts, mirrored by teapawt](https://teapawt.org/rdotapps), Nov 2026).
  - 68 votes for the April schematic-design launch and 79 for the July PCB-design launch in a Product Hunt snapshot, with the July launch tracked at #20 for the day ([Product Hunt](https://www.producthunt.com/products/protoflow-2/launches/protoflow-3), Apr 9 and Jul 21, 2026, [ProvenRadar](https://provenradar.com/product/protoflow-2)).
  - PCBWay plug-in for transferring design files into manufacturing quotes ([PCBWay](https://www.pcbway.com/blog/News/PCBWay_Plug_In_for_ProtoFlow_2ee42587.html), Oct 20, 2026).
  - Customer testimonial: The AI assistant caught a missing net connection on a first schematic ([Sema on Product Hunt, quoted by ProtoFlow](https://www.protoflow.ai/), accessed Dec 2026).
  - Hands-on schematic-generation coverage ([Elektor Magazine](https://www.elektormagazine.de/magazine/elektor-510/65184), Nov 2026).
  - 104,845 estimated website visits ([MRRTrack](https://mrrtrack.com/saas/protoflow.ai), Oct 2026).
  - 136 LinkedIn followers, 122 X followers, and 5.1M+ company-reported video views across Instagram, Facebook, and YouTube ([LinkedIn](https://www.linkedin.com/company/protoflowai/), [X mirror](https://teapawt.org/protoflowai), [ProtoFlow](https://www.protoflow.ai/), Dec 2026).
  - Three company-site openings, covering applied AI and campus outreach, and zero YC job listings ([ProtoFlow Careers](https://www.protoflow.ai/careers), [YC](https://www.ycombinator.com/companies/protoflow-ai), Dec 2026).
- **Competitors:**
  - Flux ($49M across disclosed rounds, revenue unknown): Browser-based end-to-end design, with a $27M Series B led by 8VC in February 2026 ([Flux Docs](https://docs.flux.ai/Introduction/claude-code-to-flux), [Flux announcement](https://www.globenewswire.com/news-release/2026/02/27/3246498/0/en/Flux-the-AI-hardware-engineer-announces-37M-in-new-investment.html), [TechCrunch](https://techcrunch.com/2021/10/13/browser-based-hardware-design-tool-flux-raises-12m/)).
  - Quilter ($35M raised, revenue unknown): Automates placement and routing from existing schematics, with a $25M Series B led by Index Ventures in October 2025 ([Quilter Docs](https://docs.quilter.ai/get-started/quickstart), [Quilter announcement](https://www.quilter.ai/blog/series-b), [CB Insights](https://www.cbinsights.com/company/quilter/financials)).
  - Circuit Mind ($33.4M raised, revenue unknown): Converts system architecture into verified schematics and bills of materials, with an $18.5M Series A led by Norwest in October 2026 ([Circuit Mind product](https://www.circuitmind.io/product), [Circuit Mind announcement](https://rss.globenewswire.com/news-release/2026/10/28/3390091/0/en/circuit-mind-announces-25m-in-funding-to-accelerate-the-rise-of-electronic-design-intelligence.html)).
- **Why now:** [Inferred]: LG AI Research’s July 2026 release of PCBWorld gave design agents a way to operate KiCad’s routing engine and score their output against design rules on public boards ([PCBWorld paper](https://arxiv.org/abs/2607.05915)).

## Founders & Team

- **Rishik Boddeti (Co-founder and CEO):**
  - Background: Studied electrical and computer engineering at UT Austin, designed a board for a blood-flow measurement project, and co-founded FlickFind as technical lead, with no public ProtoFlow email found ([ProtoFlow About](https://www.protoflow.ai/about), [FlickFind](https://flickfind.ai/), [ReverieHacks](https://www.reveriehacks.org/judges)).
  - Twitter/X: @rdotapps, 490 followers ([teapawt](https://teapawt.org/rdotapps), Nov 2026).
  - LinkedIn: Headline unavailable on the public profile, which showed 243 followers ([LinkedIn](https://www.linkedin.com/in/rishik-boddeti), via search snippet).
  - GitHub: @rishik4, whose former ProtoFlow repo redirects to the company installer and docs repo with 28 stars ([FlickFind](https://flickfind.ai/), [GitHub](https://github.com/protoflow-ai/protoflow), Dec 2026).
- **Dominic Schwarzenbach (Founder and CTO):**
  - Background: Studied electrical and computer engineering and business at UT Austin and authored technical publications on Texas Instruments’ radar team, with no public ProtoFlow email found ([YC founder profile](https://www.ycombinator.com/founders/dominic-schwarzenbach), [Texas Venture Group](https://www.texasventuregroup.com/members)).
  - Twitter/X: @dominicmakes, 6 followers ([YC](https://www.ycombinator.com/founders/dominic-schwarzenbach), [teapawt](https://teapawt.org/dominicmakes), Dec 2026).
  - LinkedIn: YC links to his profile, whose headline could not be retrieved ([YC founder profile](https://www.ycombinator.com/founders/dominic-schwarzenbach)).
  - GitHub: No public repos found.
- **Ayden Fisher (Self-described co-founder and business lead):**
  - Background: Attended UT Austin and co-founded FlickFind in business and operations, with no public ProtoFlow email found ([LinkedIn](https://www.linkedin.com/in/aydenfisher), via search snippet, [FlickFind](https://flickfind.ai/)).
  - Twitter/X: No public account found.
  - LinkedIn: Headline unavailable, with the About section identifying him as co-founder and business lead and the profile showing 285 followers ([LinkedIn](https://www.linkedin.com/in/aydenfisher), via search snippet).
  - GitHub: No public repos found.
- **Co-founder relationship:** All three attended UT Austin, and Boddeti and Fisher previously built FlickFind together ([ProtoFlow About](https://www.protoflow.ai/about), [YC](https://www.ycombinator.com/founders/dominic-schwarzenbach), [Fisher LinkedIn](https://www.linkedin.com/in/aydenfisher), via search snippet, [FlickFind](https://flickfind.ai/)).
- **Founder-market fit:** Boddeti’s board-design experience and Schwarzenbach’s radar product work relate directly to PCB design, and YC backs the company with Harshita Arora listed as primary partner ([ProtoFlow About](https://www.protoflow.ai/about), [YC](https://www.ycombinator.com/companies/protoflow-ai)).

## Key Risks

- **Verification gaps:** KiCad caught errors and open connections on reference boards that passed ProtoFlow’s internal checks, and ProtoFlow supports external checks and engineer sign-off ([MoneyMakers](https://www.moneymakers.com/articles/news/protoflow-circuit-board-design), Nov 2026, [ProtoFlow product reference](https://www.protoflow.ai/protoflow)).
- **Design confidentiality:** Consumer design data can be used for training by default under the published terms, with a user opt-out and separate written agreements that disable that use ([ProtoFlow Terms](https://www.protoflow.ai/terms)).
- **Incumbent substitution:** Cadence’s AuraStack brings overlapping placement, routing, and manufacturability checks into the Allegro environment ([Cadence](https://newsroom.cadence.com/press-releases/press-release-details/2026/Cadence-Introduces-AuraStack-AI-Super-Agent-the-Worlds-First-Agentic-AI-Platform-for-PCB-and-Advanced-Packaging/default.aspx)).
- **Name and roster ambiguity:** An Australian automation firm also uses ProtoFlow, and the current founder count remains unverified because YC lists only Schwarzenbach under Active Founders while Boddeti and Fisher are identified as co-founders elsewhere ([ProtoFlow Australia](https://protoflow.com.au/), [YC](https://www.ycombinator.com/companies/protoflow-ai), [ReverieHacks](https://www.reveriehacks.org/judges), [Fisher LinkedIn](https://www.linkedin.com/in/aydenfisher), via search snippet).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | $6.1B global PCB design software and services market in 2026, 12.8% forecast CAGR through 2033 ([Grand View Research](https://www.grandviewresearch.com/industry-analysis/pcb-design-software-market-report), 2026) |
| SAM | No public data found |
| Traction | 1,200+ users and 25 paying subscribers ([Fisher LinkedIn](https://www.linkedin.com/posts/aydenfisher_after-6-months-of-iterating-and-building-activity-7478039788500140033-PQJG), Jul 2026, via search snippet), 20,000+ downloads and engineers at 500+ companies ([Schwarzenbach X post mirror](https://teapawt.org/dominicmakes/status/2128508808523596155), Dec 2026) |
| Revenue Signal | Free editor, Pro $19.99/month, Max $39.99/month, Ultra 10× $199.99/month, credit top-ups and custom enterprise pricing ([ProtoFlow Pricing](https://www.protoflow.ai/pricing), Dec 2026) |
| Founders | Boddeti (CEO), UT Austin ECE and FlickFind technical lead ([ProtoFlow About](https://www.protoflow.ai/about), [ReverieHacks](https://www.reveriehacks.org/judges), [FlickFind](https://flickfind.ai/)); Schwarzenbach (CTO), UT Austin and Texas Instruments radar ([YC](https://www.ycombinator.com/founders/dominic-schwarzenbach)); Fisher (self-described business lead), UT Austin and FlickFind operations ([LinkedIn](https://www.linkedin.com/in/aydenfisher), via search snippet, [FlickFind](https://flickfind.ai/)) |
| Competitors | Flux ($49M disclosed, revenue unknown, browser editor; [Flux](https://www.globenewswire.com/news-release/2026/02/27/3246498/0/en/Flux-the-AI-hardware-engineer-announces-37M-in-new-investment.html), [TechCrunch](https://techcrunch.com/2021/10/13/browser-based-hardware-design-tool-flux-raises-12m/)); Quilter ($35M raised, revenue unknown, layout automation; [Quilter](https://www.quilter.ai/blog/series-b), [CB Insights](https://www.cbinsights.com/company/quilter/financials)); Circuit Mind ($33.4M raised, revenue unknown, architecture to schematic and BOM; [Circuit Mind](https://rss.globenewswire.com/news-release/2026/10/28/3390091/0/en/circuit-mind-announces-25m-in-funding-to-accelerate-the-rise-of-electronic-design-intelligence.html)) |
| Moat Signals | 99 of 99 small boards cleared KiCad checks in company-run routing tests, with one rerun ([ProtoFlow benchmark](https://www.protoflow.ai/benchmarks/pcbworld-bench), Oct 2026) |
| Risk Factors | Verification gaps ([MoneyMakers](https://www.moneymakers.com/articles/news/protoflow-circuit-board-design)), design confidentiality ([ProtoFlow Terms](https://www.protoflow.ai/terms)), incumbent substitution ([Cadence](https://community.cadence.com/cadence_blogs_8/b/artificial-intelligence/posts/agentic-ai-for-pcb-and-advanced-packaging-design)) |
| Founder Reach | Boddeti — X 490 ([teapawt](https://teapawt.org/rdotapps)), LinkedIn 243 ([LinkedIn](https://www.linkedin.com/in/rishik-boddeti), via search snippet), ProtoFlow repo 28 stars ([GitHub](https://github.com/protoflow-ai/protoflow)); Schwarzenbach — X 6 ([teapawt](https://teapawt.org/dominicmakes)); Fisher — LinkedIn 285 ([LinkedIn](https://www.linkedin.com/in/aydenfisher), via search snippet) |
| Distribution Signals | July launch #20 for the day ([ProvenRadar](https://provenradar.com/product/protoflow-2), Jul 2026), PCBWay manufacturing plug-in ([PCBWay](https://www.pcbway.com/blog/News/PCBWay_Plug_In_for_ProtoFlow_2ee42587.html), Oct 2026) |
| Emails | admin@protoflow.ai (shared support, partnerships, and press inbox, [ProtoFlow Contact](https://www.protoflow.ai/contact)) |
