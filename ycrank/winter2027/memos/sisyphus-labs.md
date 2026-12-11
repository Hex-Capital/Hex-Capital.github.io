# Sisyphus Labs

> Dori, the super-agent that works like you

| Field | Value |
|-------|-------|
| Website | https://sisyphuslabs.ai |
| YC Page | https://www.ycombinator.com/companies/sisyphus-labs |
| Batch | Winter 2027 |
| Industry | B2B / B2B -> Engineering, Product and Design |
| Team Size | 1 |
| Founder Count | 1 |
| Location | Seoul, Seoul, South Korea |
| Tags | Developer Tools, Open Source, AI Assistant |
| YC Partner | Ankit Gupta |
| Emails | public.kim.yeon.gyu@gmail.com (Yeongyu Kim, [GitHub profile](https://github.com/code-yeongyu)), hello@sisyphuslabs.ai (general and privacy inquiries, [company website](https://sisyphuslabs.ai/), [Dori privacy policy](https://dori.bot/privacy/)) |

## The Idea

- **Problem:** Software developers running coding agents directly must carry context between sessions, resolve conflicting changes, and verify work before merging it ([YC Developer Tools directory](https://www.ycombinator.com/companies/industry/engineering-product-and-design?trk=public_post_comment-text), [Dori](https://dori.bot/)).
- **Approach:** Dori assigns jobs to Claude Code or Codex across connected machines, uses a browser and dedicated mailbox, and checks results before reporting completion while a secondary agent surfaces saved user corrections ([Dori](https://dori.bot/)).
- **Differentiation:** Dori delegates to external agents on user-connected machines and carries personal workflow notes across jobs, while Cursor provides editor-integrated cloud agents, Cognition provides its own Devin software engineer, Factory provides centrally governed enterprise Droids, and Replit bundles app generation with hosting ([Dori](https://dori.bot/), [Cursor](https://prod.cursor.com/en-US/changelog), [Cognition](https://cognition.com/blog/cognition-at-78b), [Factory](https://factory.com/news/5-billion-valuation), [Replit](https://replit.com/blog/replit-raises-400-million-dollars)).
- **Business Model:** Dori has a free waitlist and requires a supported model subscription or API key, Doriterm was free at launch, and the `dori-superagent` repository specifies a separate license for commercial use outside its permitted terms ([Dori](https://dori.bot/), [Kim’s Doriterm launch post via teapawt, Dec 2026](https://teapawt.net/q_yeon_gyu_kim/status/2130362934383853672), [GitHub license](https://github.com/sisyphuslabs/dori-superagent#license)).
- **TAM/SAM:** Ameco Research estimates the broader global agentic software development market at $18.74B in 2026 and projects 27.6% CAGR for 2026–2035, with no public SAM estimate for Dori’s specific segment ([Ameco Research, Dec 2026](https://www.amecoresearch.com/market-report/agentic-software-development-market-277183)).
- **GTM / Distribution:** The company promotes Dori through the OmO product site and its own email waitlist, with GitHub, Discord, and OmOCon events as public developer channels ([OmO](https://omo.dev/), [Dori](https://dori.bot/), [OmO GitHub](https://github.com/code-yeongyu/oh-my-openagent), [OmOCon Seoul](https://luma.com/0c78q15u?locale=ko)).

## Defensibility

- **Moat today:** OmO has an existing developer distribution channel through its repository, with 71.5K stars and 5.9K forks on GitHub ([OmO GitHub, Dec 2026](https://github.com/code-yeongyu/oh-my-openagent)).
- **Future moat:** [Inferred]: Accumulated corrections and workflow notes could raise switching costs if users rely on them across recurring jobs, with retention and switching behavior unverified during waitlisted access ([Dori](https://dori.bot/)).
- **Market structure:** No structural barrier identified at this stage.
- **Commoditization risk:** Anthropic already offers native agent teams in Claude Code, and Cursor already routes tasks from Slack and Teams to cloud agents, putting both orchestration and messaging interfaces inside existing developer products ([Anthropic, Feb 2026](https://www.anthropic.com/news/claude-opus-4-6), [Cursor, Dec 2026](https://prod.cursor.com/en-US/changelog)).

## Market & Traction

- **Traction signals:**
  - Dori’s earlier engineering-agent waitlist had 18K signups, company-reported before the November super-agent introduction ([Sisyphus Labs on X via search snippet, Oct 14 and Nov 2, 2026](https://nitter.cf/justsisyphus)).
  - Dori’s companion `dori-superagent` repository had 295 GitHub stars ([GitHub, Dec 2026](https://github.com/sisyphuslabs/dori-superagent)).
  - OmO, formerly the Oh My OpenCode plugin, passed 15.2K GitHub stars in January and was listed at 71.5K in December ([Chosun Biz, Jan 2026](https://biz.chosun.com/it-science/ict/2026/01/14/6AKBFOFEAFFBVETUV6YX43I6YA/), [OmO GitHub, Dec 2026](https://github.com/code-yeongyu/oh-my-openagent)).
  - OmO’s product site reports 5.6M+ total downloads and 552.5K downloads in the preceding month, while the YC profile lists 3.8M downloads ([OmO product site](https://omo.dev/), [YC company profile](https://www.ycombinator.com/companies/sisyphus-labs), accessed Dec 2026).
  - OmO v5 release coverage in The Neuron ([The Neuron, Sep 2026](https://www.theneuron.ai/digest/everything-that-happened-in-ai-this-weekend-september-26-27-2026/)).
  - Doriterm launched December 8 and had 130 GitHub stars, with launch coverage in Daguang News ([company launch post via Nitter](https://nitter.rdrama.net/justsisyphus/status/2130345815084568718), [GitHub](https://github.com/sisyphuslabs/doriterm), [Daguang News](https://news.t0001.com/newsflash/202612/1474232.html), Dec 2026).
  - Sisyphus Labs had 9.6K followers on X and 336 followers on its GitHub organization ([X via teapawt](https://www.nitter.cf/justsisyphus), [GitHub](https://github.com/sisyphuslabs), Dec 2026).
  - Y Combinator backing in Winter 2027, with the amount undisclosed and zero active postings on YC ([Sisyphus Labs](https://sisyphuslabs.ai/), [FinnaFund](https://finnafund.com/companies/sisyphus-labs), [YC Jobs](https://www.ycombinator.com/companies/sisyphus-labs/jobs), Dec 2026).
- **Competitors:**
  - Cursor (>$3.3B raised before its SpaceX acquisition, >$4B annualized revenue in Jun 2026): editor-integrated cloud agents, with a $2.3B Series D co-led by Accel and Coatue in Nov 2025 ([Axios](https://www.axios.com/newsletters/axios-pro-rata-8c095a04-c158-4df0-966e-a21492a42890), [Forbes](https://www.forbes.com/sites/richardnieva/2026/06/08/cursor-4-billion-annualized-revenue/), [Cursor](https://cursor.com/blog/series-d), [Contrary Research](https://research.contrary.com/report/cursor)).
  - Cognition (>$6.6B raised, >$1.4B revenue run rate): builds and operates Devin, with a >$3B Dec 2026 round led by Founders Fund, General Catalyst, Lightspeed, Khosla Ventures, and Avenir ([Krest Signal](https://signals.getkrest.app/company/cognition), [Cognition](https://cognition.com/blog/cognition-at-78b)).
  - Factory (>$400M raised, revenue unknown): enterprise Droids with centralized governance, with a $200M Sep 2026 round whose announcement named participating investors including Blackstone, Khosla Ventures, and Sequoia ([Factory](https://factory.com/news/5-billion-valuation)).
  - Replit ($874.09M in tracked funding, $150M reported historical ARR): app generation and deployment in one platform, with a $400M Georgian-led Series D in Mar 2026 and a subsequent undisclosed Visa investment in May ([Forge](https://forgeglobal.com/replit_stock/), [TechCrunch ARR interview](https://techcrunch.com/podcast/how-replit-went-from-2-8m-to-150m-arr-by-pivoting-away-from-professional-developers/), [TechCrunch financing coverage](https://techcrunch.com/2026/05/28/visa-invests-in-replit-to-power-agentic-payments-for-developers/), [Replit](https://replit.com/blog/replit-raises-400-million-dollars)).
- **Why now:** [Inferred]: Claude Code’s February 2026 introduction of parallel agent teams made coordination and verification across concurrent coding sessions a workflow that tools like Dori can address ([Anthropic](https://www.anthropic.com/news/claude-opus-4-6), [Dori](https://dori.bot/)).

## Founders & Team

- **Yeongyu Kim (Founder/CEO):**
  - Background: Sunrin Internet High School alumnus, former MUSINSA backend developer and Indent Corp. AI agent engineer, and creator of OmO ([YC founder profile](https://www.ycombinator.com/founders/yeongyu-kim), [Riveter via search snippet](https://ycbatchwatch.com/founder/yeongyu-kim), [Chosun Biz, Jan 2026](https://biz.chosun.com/it-science/ict/2026/01/14/6AKBFOFEAFFBVETUV6YX43I6YA/)). Public business contact: public.kim.yeon.gyu@gmail.com ([GitHub profile](https://github.com/code-yeongyu), [OmOCon event contact](https://luma.com/0c78q15u?locale=ko)).
  - Twitter/X: @q_yeon_gyu_kim, 6,409 followers reported ([YC founder profile](https://www.ycombinator.com/founders/yeongyu-kim), [Riveter via search snippet, Dec 2026](https://ycbatchwatch.com/founder/yeongyu-kim)).
  - LinkedIn: `y30ngyu`, headline not retrievable, approximately 2K followers in the indexed profile ([LinkedIn via search snippet, Nov 2026](https://kr.linkedin.com/in/y30ngyu)).
  - GitHub: @code-yeongyu, `oh-my-openagent` with 71.5K stars ([GitHub, Dec 2026](https://github.com/code-yeongyu/oh-my-openagent)).
- **Co-founder relationship:** No public data on co-founder history. YC’s Active Founders roster links both displayed entries to Kim, yielding one distinct founder, and the company’s LinkedIn page separately lists 남승원 under employees ([YC company profile](https://www.ycombinator.com/companies/sisyphus-labs), [company LinkedIn](https://www.linkedin.com/company/sisyphuslabs)).
- **Founder-market fit:** Kim built and maintained the multi-agent harness on which Dori builds after working as an AI agent engineer at Indent, and YC lists Ankit Gupta as the primary partner ([Chosun Biz](https://biz.chosun.com/it-science/ict/2026/01/14/6AKBFOFEAFFBVETUV6YX43I6YA/), [company LinkedIn](https://www.linkedin.com/company/sisyphuslabs), [YC company profile](https://www.ycombinator.com/companies/sisyphus-labs)).

## Key Risks

- **Model-provider dependence:** Subscription restrictions can interrupt agent access, as Anthropic previously restricted third-party Claude usage affecting OmO, while Dori documents API-key connections and configurable fallback providers ([Chosun Biz, Jan 2026](https://biz.chosun.com/it-science/ict/2026/01/14/6AKBFOFEAFFBVETUV6YX43I6YA/), [The Register, Feb 2026](https://www.theregister.com/software/2026/02/20/anthropic-clarifies-ban-on-third-party-tool-access-to-claude/5014546), [Dori](https://dori.bot/)).
- **Local permissions:** Local Dori can read files accessible to the signed-in OS user, with a separate OS account planned and passkey approval and access logs available for stored credentials ([Dori security guide](https://dori.bot/guides/security-and-privacy/), [Dori](https://dori.bot/)).
- **Verification coverage:** [Inferred]: Agent-run checks can miss errors across browsers, apps, and coding sessions when the checks fail to cover the relevant behavior, and the public Dori materials describe the checks and demos without publishing a cross-tool completion benchmark ([Dori](https://dori.bot/)).
- **Native substitution:** Cursor now accepts agent tasks directly from Slack, Teams, and GitHub, overlapping with Dori’s messaging-based delegation ([Cursor changelog, Dec 2026](https://prod.cursor.com/en-US/changelog), [Dori](https://dori.bot/)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | $18.74B global agentic software development market in 2026, 27.6% projected CAGR for 2026–2035 ([Ameco Research, Dec 2026](https://www.amecoresearch.com/market-report/agentic-software-development-market-277183)) |
| SAM | No public data found |
| Traction | Dori engineering-agent waitlist 18K signups ([company X via search snippet, Oct 2026](https://nitter.cf/justsisyphus)), OmO 5.6M+ downloads and 71.5K stars ([OmO](https://omo.dev/), [GitHub](https://github.com/code-yeongyu/oh-my-openagent), Dec 2026), Dori companion repo 295 stars and Doriterm 130 stars ([Dori GitHub](https://github.com/sisyphuslabs/dori-superagent), [Doriterm GitHub](https://github.com/sisyphuslabs/doriterm), Dec 2026) |
| Revenue Signal | Free Dori waitlist ([Dori](https://dori.bot/)), Doriterm free at launch ([Kim’s launch post via teapawt, Dec 2026](https://teapawt.net/q_yeon_gyu_kim/status/2130362934383853672)), separate commercial licensing terms for `dori-superagent` ([GitHub license](https://github.com/sisyphuslabs/dori-superagent#license)). Company revenue: No public data found |
| Founders | Yeongyu Kim (Founder/CEO), OmO creator and former Indent AI agent engineer ([YC](https://www.ycombinator.com/founders/yeongyu-kim), [Chosun Biz](https://biz.chosun.com/it-science/ict/2026/01/14/6AKBFOFEAFFBVETUV6YX43I6YA/)) |
| Competitors | Cursor (>$3.3B raised, >$4B annualized revenue, editor-integrated cloud agents, [Axios](https://www.axios.com/newsletters/axios-pro-rata-8c095a04-c158-4df0-966e-a21492a42890), [Forbes](https://www.forbes.com/sites/richardnieva/2026/06/08/cursor-4-billion-annualized-revenue/)); Cognition (>$6.6B raised, >$1.4B revenue run rate, Devin agent, [Krest Signal](https://signals.getkrest.app/company/cognition), [Cognition](https://cognition.com/blog/cognition-at-78b)); Factory (>$400M raised, revenue unknown, governed enterprise Droids, [Factory](https://factory.com/news/5-billion-valuation)); Replit ($874.09M tracked funding, $150M historical ARR, app generation and hosting, [Forge](https://forgeglobal.com/replit_stock/), [TechCrunch](https://techcrunch.com/podcast/how-replit-went-from-2-8m-to-150m-arr-by-pivoting-away-from-professional-developers/), [Replit](https://replit.com/blog/replit-raises-400-million-dollars)) |
| Moat Signals | OmO repository distribution with 71.5K stars and 5.9K forks ([GitHub, Dec 2026](https://github.com/code-yeongyu/oh-my-openagent)) |
| Risk Factors | Model-provider dependence ([Dori](https://dori.bot/), [The Register](https://www.theregister.com/software/ai/2026/02/20/anthropic-claude-subscriptions-third-party/)), local OS-user permissions ([Dori security guide](https://dori.bot/guides/security-and-privacy/)), native substitution ([Cursor changelog](https://prod.cursor.com/en-US/changelog)) |
| Founder Reach | Yeongyu Kim: X 6,409 followers ([Riveter via search snippet, Dec 2026](https://ycbatchwatch.com/founder/yeongyu-kim)), LinkedIn approximately 2K followers ([LinkedIn via search snippet, Nov 2026](https://kr.linkedin.com/in/y30ngyu)), GitHub 71.5K OmO stars ([GitHub, Dec 2026](https://github.com/code-yeongyu/oh-my-openagent)) |
| Distribution Signals | Company X 9.6K followers ([X via teapawt, Dec 2026](https://www.nitter.cf/justsisyphus)), public Discord ([company site](https://sisyphuslabs.ai/)), OmOCon events in San Francisco and Seoul ([Luma, Mar 2026](https://luma.com/oh-my-opencode-conference), [Luma, Apr 2026](https://luma.com/0c78q15u?locale=ko)) |
| Emails | public.kim.yeon.gyu@gmail.com (Yeongyu Kim, [GitHub profile](https://github.com/code-yeongyu)), hello@sisyphuslabs.ai (general and privacy inquiries, [company website](https://sisyphuslabs.ai/), [Dori privacy policy](https://dori.bot/privacy/)) |
