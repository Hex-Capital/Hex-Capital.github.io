# Jog

> Jog is a faster, cheaper, and more reliable way to run CI

| Field | Value |
|-------|-------|
| Website | https://usejog.com |
| YC Page | https://www.ycombinator.com/companies/jog |
| Batch | Winter 2027 |
| Industry | B2B / B2B -> Infrastructure |
| Team Size | 2 |
| Founder Count | 2 |
| Location | San Francisco, CA, USA |
| Tags | B2B, Infrastructure |
| YC Partner | Ankit Gupta |
| Emails | No public data found |

## The Idea

- **Problem:** Engineering teams running frequent builds and tests face higher continuous integration costs as coding agents generate more work, and the founders report spending over $50K per month on CI at Nobie and using MacBooks as self-hosted runners to reduce costs ([YC founder profile](https://www.ycombinator.com/founders/matthew-gapp), [Matt Gapp’s launch post, Oct 2026](https://xitter.cf/usejog)).
- **Approach:** Teams install Jog’s GitHub App and change the workflow’s `runs-on` label so Jog executes each job in a fresh Ubuntu VM on its own hardware and restores caches from local disk, nearby hosts, or object storage ([Jog Runner Docs](https://usejog.com/docs/runners/)).
- **Differentiation:** Jog lists its base 2-vCPU Linux runner at $0.0012 per minute, 80% below GitHub’s $0.006 and 70% below Blacksmith and WarpBuild’s $0.004, and bills by the second while those alternatives round up to the minute ([Jog pricing comparison, Oct 2026](https://usejog.com/), [Blacksmith Pricing](https://www.blacksmith.sh/pricing), [WarpBuild Pricing](https://www.warpbuild.com/pricing)).
- **Business Model:** Jog draws down prepaid credits by the second, with 5,000 base-runner minutes per month while an account has credit, a $0.0024-per-minute base Jog Max tier, and no subscription or minimum spend ([Jog Pricing](https://usejog.com/docs/pricing/)).
- **TAM/SAM:** Fortune Business Insights estimates the broader global CI tools market at $2.58B in 2026 with 22.02% projected CAGR through 2034 ([Fortune Business Insights, Sep 2026](https://www.fortunebusinessinsights.com/continuous-integration-ci-tools-market-111194)). No public TAM/SAM data found for this specific segment.
- **GTM / Distribution:** Jog offers self-serve GitHub App installation and migration guides, and Gapp says the first 10 customers found Jog through X ([Jog Docs](https://usejog.com/docs/), [Matt Gapp on X, Dec 2026, mirrored by teapawt](https://www.xitter.gq/mattgapp/status/2129994760303808567)).

## Defensibility

- **Moat today:** Jog documents a cache shared across hosts within a data center and reports serving petabytes of cache weekly, an operating-scale signal ([Jog Runner Docs](https://usejog.com/docs/runners/), [Jog, Dec 2026](https://usejog.com/)).
- **Future moat:** [Inferred]: Historical job and cache data could improve runner sizing and scheduling, with retention impact still unverified ([Jog Advice API](https://usejog.com/docs/api/)).
- **Market structure:** No structural barrier identified at this stage ([GitHub Actions pricing update](https://github.com/resources/insights/2026-pricing-changes-for-github-actions), [Blacksmith Pricing](https://www.blacksmith.sh/pricing)).
- **Commoditization risk:** Blacksmith, Namespace, and Depot already offer drop-in GitHub Actions runners, and teams can test alternatives by changing the runner label on an existing workflow ([Sacra, Dec 2026](https://sacra.com/research/software-factory-ci-bottleneck/)).

## Market & Traction

- **Traction signals:**
  - Hundreds of customer companies, founder-reported ([Matt Gapp’s YC announcement, Dec 2026, mirrored by teapawt](https://www.xitter.gq/mattgapp/status/2129994760303808567)).
  - Millions of CI jobs run within roughly three weeks of launch, founder-reported ([Matt Gapp on X, Nov 2026, mirrored by teapawt](https://xitter.cf/njaremko?cursor=DAAHCgABHWLcthZ__-sLAAIAAAATMjExNzM4NzU4Njc4NDA2ODAxMggAAwAAAAIAAA)).
  - Customer testimonial: Gain AI reported monthly CI costs falling from $1,700 to under $450 after combining self-hosted runners with Jog for overflow ([Gain AI on X, Nov 2026, mirrored by teapawt](https://www.xitter.cf/usejog)).
  - 77,105 views by November 23 on Gapp’s October 7 launch post ([EPTA, Nov 2026](https://epta.co/directory/jog)).
  - Show HN launch with 10 points and 2 comments ([Hacker News, Oct 2026](https://news.ycombinator.com/item?id=50263941)).
  - Winter 2027 YC participation announced December 7 and covered by Frontrun ([Frontrun, Dec 2026](https://www.frontrun.vc/blog/jog-1m-run-rate-yc-w27/), [YC](https://www.ycombinator.com/companies/jog)).
  - 546 X followers and 194 LinkedIn followers ([Sotwe](https://www.sotwe.com/usejog?lang=en), [Jog LinkedIn](https://www.linkedin.com/company/usejog), Dec 2026 snapshots).
  - 85 stars for the MIT-licensed Joggernaut CI diagnostics repository ([GitHub, Dec 2026](https://github.com/usejog/joggernaut)).
  - Zero open roles on YC Jobs ([YC Jobs, Dec 2026](https://www.ycombinator.com/companies/jog/jobs)).
- **Competitors:**
  - Blacksmith ($125M raised, $50M estimated annualized revenue in July 2026): offers Windows and macOS runners, and raised a $66M Series C led by Sequoia Capital in October 2026 ([Blacksmith announcement](https://www.prnewswire.com/news-releases/blacksmith-raises-sequoia-led-series-c-at-1-billion-valuation-to-scale-code-validation-302915140.html), [Sacra](https://sacra.com/c/blacksmith/), [Blacksmith Pricing](https://www.blacksmith.sh/pricing)).
  - Namespace ($65M raised, revenue unknown): offers Bazel remote execution and cloud development environments, and raised a $42M Series B led by Scale Venture Partners in October 2026 ([Namespace announcement](https://namespace.so/blog/series-b), [Scale Venture Partners](https://www.scalevp.com/blog/announcing-our-investment-in-namespace)).
  - Depot ($14.1M in announced seed and Series A financing, revenue unknown): offers its own CI scheduler and remote container builds, and raised a $10M Series A led by Felicis in March 2026 ([Sacra](https://sacra.com/c/depot/), [Depot announcement](https://depot.dev/blog/depot-raises-series-a), [Felicis on LinkedIn](https://www.linkedin.com/posts/kylegalbraith459_weve-raised-a-10m-series-a-from-felicis-activity-7437120155999956992-Y_PI)).
  - WarpBuild ($125K raised per PitchBook, revenue unknown): runs jobs in customers’ own cloud accounts and supports ARM, Windows, and macOS, with pre-seed investors listed by Crunchbase and round size and date withheld in its public record ([PitchBook](https://pitchbook.com/profiles/company/483277-06), [Crunchbase](https://www.crunchbase.com/organization/argonaut-862d), [WarpBuild Pricing](https://www.warpbuild.com/pricing)).
- **Why now:** GitHub reported that coding agents shifted toward persistent, multi-day workflows in 2026 as Actions volume rose to 124M jobs per day, more than triple the prior year’s volume ([GitHub Octoverse, Nov 2026](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)).

## Founders & Team

- **Matt Gapp (Founder/CEO):** Business email — No public data found
  - **Background:** Attended the University of Minnesota and North Dakota State University, founded Nobie, built and sold options tool Waffles, worked in engineering at Census and M&A at J.P. Morgan, and contributed recursive CTEs to Apache DataFusion ([YC founder profile](https://www.ycombinator.com/founders/matthew-gapp)).
  - **Twitter/X:** @mattgapp, approximately 2,100 followers ([Frontrun, Dec 2026](https://www.frontrun.vc/blog/jog-1m-run-rate-yc-w27/)).
  - **LinkedIn:** Public headline unavailable, with Nobie listed in the indexed profile ([LinkedIn, via search snippet](https://www.linkedin.com/in/matthewgapp)).
  - **GitHub:** @matthewgapp, `slop` with 6 stars ([GitHub, Dec 2026](https://github.com/matthewgapp)).
- **Nathan Jaremko (Founder/CTO):** Business email — No public data found
  - **Background:** Attended the University of Toronto, was a founding engineer at Nobie and staff engineer at Census, and lists Fivetran, Wealthsimple, and PointClickCare as prior employers ([YC founder profile](https://www.ycombinator.com/founders/nathan-jaremko)).
  - **Twitter/X:** @njaremko, approximately 110 followers ([Frontrun, Dec 2026](https://www.frontrun.vc/blog/jog-1m-run-rate-yc-w27/)).
  - **LinkedIn:** Public headline unavailable, with Jog listed in the profile title ([LinkedIn](https://ca.linkedin.com/in/njaremko)).
  - **GitHub:** @njaremko, Rust SAML library `samael` with 109 stars ([GitHub, Dec 2026](https://github.com/njaremko/samael)).
- **Co-founder relationship:** They met at Census and worked together on Nobie, whose Mac spreadsheet app launched in July 2026, before Jog’s October 2026 debut ([YC](https://www.ycombinator.com/companies/jog), [The Neuron](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-monday-july-20-2026/), [EPTA](https://epta.co/directory/jog)).
- **Founder-market fit:** Both founders worked on the CI workloads that prompted Jog while building Nobie, and YC lists Ankit Gupta as their primary partner ([YC](https://www.ycombinator.com/companies/jog)).

## Key Risks

- **GitHub dependency:** GitHub controls scheduling and self-hosted runner billing, and announced then postponed a fee that would apply to third-party runner usage ([Jog Runner Docs](https://usejog.com/docs/runners/), [GitHub pricing update](https://github.com/resources/insights/2026-pricing-changes-for-github-actions)).
- **Capacity at onboarding:** New organizations may be waitlisted, with Jog offering a paid guaranteed-start option that makes unused credit refundable if more than 5% of guaranteed jobs start late ([Jog Pricing](https://usejog.com/docs/pricing/)).
- **Workflow compatibility:** Jog’s Ubuntu runners omit some preinstalled GitHub tools, and public-repository jobs triggered by contributors without write access can be refused, with Jog documenting how to route those jobs to GitHub-hosted runners ([Jog Runner Docs](https://usejog.com/docs/runners/)).
- **Name ambiguity:** An unrelated run-club app also uses JOG, creating a risk of misattributing app-store and social metrics ([Canopy, Mar 2026](https://www.canopy.community/blog/From%20University%20Idea%20to%20Real%20Startup%3A%20How%20Ankit%20Is%20Building%20JOG%20for%20Run%20Clubs), [YC](https://www.ycombinator.com/companies/jog)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | $2.58B global CI tools market in 2026, 22.02% projected CAGR through 2034 ([Fortune Business Insights, Sep 2026](https://www.fortunebusinessinsights.com/continuous-integration-ci-tools-market-111194)) |
| SAM | No public data found |
| Traction | Hundreds of customers ([Gapp on X, Dec 2026](https://www.xitter.gq/mattgapp/status/2129994760303808567)); millions of CI jobs within roughly three weeks ([Gapp on X, Nov 2026](https://xitter.cf/njaremko?cursor=DAAHCgABHWLcthZ__-sLAAIAAAATMjExNzM4NzU4Njc4NDA2ODAxMggAAwAAAAIAAA)) |
| Revenue Signal | $1M run rate reached in three weeks, founder-reported ([Gapp on X, Dec 2026](https://www.xitter.gq/mattgapp/status/2129994760303808567)); prepaid base runner at $0.0012/minute, billed by the second ([Jog Pricing](https://usejog.com/docs/pricing/)) |
| Founders | Matt Gapp (CEO), Nobie founder, Waffles exit, Census engineer; Nathan Jaremko (CTO), Nobie founding engineer, Census staff engineer ([YC](https://www.ycombinator.com/companies/jog)) |
| Competitors | Blacksmith ($125M raised, $50M estimated annualized revenue, Windows/macOS) ([Blacksmith](https://www.prnewswire.com/news-releases/blacksmith-raises-sequoia-led-series-c-at-1-billion-valuation-to-scale-code-validation-302915140.html), [Sacra](https://sacra.com/c/blacksmith/)); Namespace ($65M raised, revenue unknown, Bazel remote execution) ([Namespace](https://namespace.so/blog/series-b), [Scale](https://www.scalevp.com/blog/announcing-our-investment-in-namespace)); Depot ($14.1M announced across seed and Series A, revenue unknown, CI scheduler) ([Sacra](https://sacra.com/c/depot/)); WarpBuild ($125K raised per PitchBook, revenue unknown, runners in customer cloud) ([PitchBook](https://pitchbook.com/profiles/company/483277-06), [WarpBuild](https://www.warpbuild.com/pricing)) |
| Moat Signals | Host- and data-center-level cache reuse and petabytes of cache served weekly, company-reported ([Jog Runner Docs](https://usejog.com/docs/runners/), [Jog](https://usejog.com/)) |
| Risk Factors | GitHub billing dependency, onboarding waitlist, workflow compatibility limits ([GitHub](https://github.com/resources/insights/2026-pricing-changes-for-github-actions), [Jog Runner Docs](https://usejog.com/docs/runners/)) |
| Founder Reach | Matt Gapp, ~2.1K X, 5K LinkedIn, 6 GitHub stars on `slop` ([Frontrun](https://www.frontrun.vc/blog/jog-1m-run-rate-yc-w27/), [LinkedIn via search snippet](https://www.linkedin.com/in/matthewgapp), [GitHub](https://github.com/matthewgapp)); Nathan Jaremko, ~110 X, 224 LinkedIn, 109 GitHub stars on `samael` ([Frontrun](https://www.frontrun.vc/blog/jog-1m-run-rate-yc-w27/), [LinkedIn](https://ca.linkedin.com/in/njaremko), [GitHub](https://github.com/njaremko/samael)) |
| Distribution Signals | 77,105 launch-post views ([EPTA, Nov 2026](https://epta.co/directory/jog)); 546 X followers ([Sotwe, Dec 2026](https://www.sotwe.com/usejog?lang=en)); 194 LinkedIn followers ([LinkedIn, Dec 2026](https://www.linkedin.com/company/usejog)); 85 Joggernaut stars ([GitHub, Dec 2026](https://github.com/usejog/joggernaut)); public Discord invite ([Jog](https://usejog.com/discord)) |
| Emails | No public data found |
