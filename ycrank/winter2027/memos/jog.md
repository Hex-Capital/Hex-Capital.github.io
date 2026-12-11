# Jog

> Jog is a faster, cheaper, and more reliable way to run CI

| Field | Value |
|-------|-------|
| Website | https://usejog.com |
| YC Page | https://www.ycombinator.com/companies/jog |
| Batch | Winter 2027 ([Y Combinator](https://www.ycombinator.com/companies/jog)) |
| Industry | B2B / B2B -> Infrastructure |
| Team Size | 2 ([Y Combinator](https://www.ycombinator.com/companies/jog)) |
| Founder Count | 2 |
| Location | San Francisco, CA, USA |
| Tags | B2B, Infrastructure |
| YC Partner | Ankit Gupta ([Y Combinator](https://www.ycombinator.com/companies/jog)) |
| Emails | No public data found |

## The Idea

- **Problem:** Engineering teams running GitHub Actions face CI costs and build delays as coding agents produce more changes, and Jog’s founders report spending about $50,000 a month on CI at Nobie and running their own machines to cut costs ([YC founder profile](https://www.ycombinator.com/founders/matthew-gapp), [Gapp’s launch post via EPTA, Oct 2026](https://epta.co/directory/jog)).
- **Approach:** After installing Jog’s GitHub App and changing the workflow’s `runs-on` label, each job runs in a fresh VM, with build dependencies restored from host disk, data-center peers, or object storage ([Jog runner docs](https://usejog.com/docs/runners/), [Jog Terms & Privacy](https://usejog.com/legal/)).
- **Differentiation:** For a 2-vCPU Linux x64 runner before free allowances, Jog lists $0.0012 per minute, 80% below GitHub’s $0.006 and 70% below Blacksmith’s $0.004, with Jog metering by the second and both alternatives rounding to the minute ([Jog Pricing](https://usejog.com/docs/pricing/), [Jog homepage comparison](https://usejog.com/)).
- **Business Model:** Jog sells prepaid compute billed by the second, with standard and Max 2-vCPU rates of $0.0012 and $0.0024 per minute respectively, 5,000 standard-equivalent minutes monthly while an account holds credit, and $0.04 per GB-month above 100 GB of organizational cache ([Jog Pricing, Dec 2026](https://usejog.com/docs/pricing/)).
- **TAM/SAM:** Mordor Intelligence estimates the broader global CI tools market at $2.09 billion in 2026 with 20.72% CAGR through 2031, while a serviceable estimate for hosted GitHub Actions runners was unavailable ([Mordor Intelligence, 2026](https://www.mordorintelligence.com/industry-reports/continuous-integration-tools-market)).
- **GTM / Distribution:** Jog uses self-serve GitHub installation, customer referral links, founder-led launches on X and Hacker News, and an open-source CI diagnostics toolkit ([Jog setup docs](https://usejog.com/docs/), [Jog X feed via teapawt](https://www.teapawt.net/usejog), [Show HN](https://news.ycombinator.com/item?id=50263941), [Joggernaut GitHub](https://github.com/usejog/joggernaut)).

## Defensibility

- **Moat today:** Jog reports serving petabytes of cache weekly and documents a cache that reads from host disks, nearby machines, and durable object storage, providing evidence of technical implementation and operating volume ([Jog homepage](https://usejog.com/), [Jog runner docs](https://usejog.com/docs/runners/)).
- **Future moat:** [Inferred]: Repeat workloads could improve cache locality and fleet utilization as traffic grows, with any sustained cost advantage still unverified ([Jog runner docs](https://usejog.com/docs/runners/)).
- **Market structure:** No structural barrier identified at this stage ([GitHub runner pricing](https://docs.github.com/en/billing/reference/actions-runner-pricing), [Dagger runner comparison, Nov 2026](https://dagger.io/learn/github-actions-alternatives/)).
- **Commoditization risk:** Blacksmith, Namespace, Depot, and WarpBuild already support runner-label swaps, making it possible for customers to move existing workflows among providers with similar integration steps ([Dagger runner comparison, Nov 2026](https://dagger.io/learn/github-actions-alternatives/)).

## Market & Traction

- **Traction signals:**
  - Hundreds of customers within a month, company-reported ([YC directory, Dec 2026](https://www.ycombinator.com/companies/jog)).
  - Customer testimonial: Dividend Solo shared a Jog usage recap showing 6,027 jobs and 187 CI hours ([Dividend Solo on X via teapawt, Dec 7, 2026](https://www.teapawt.net/dividend_solo/status/2129930547879190621)).
  - 77,105 views by November 23 for the October 7 launch on X ([EPTA, Nov 2026](https://epta.co/directory/jog)).
  - 546 X followers and 194 LinkedIn followers ([Jog X profile via teapawt](https://www.teapawt.net/usejog), [Jog LinkedIn](https://www.linkedin.com/company/usejog), Dec 2026).
  - 86 GitHub stars for Joggernaut ([GitHub, Dec 2026](https://github.com/usejog/joggernaut)).
  - YC participation announced December 7 and covered by Frontrun ([Frontrun, Dec 7, 2026](https://www.frontrun.vc/blog/jog-1m-run-rate-yc-w27/)).
  - 0 open roles on YC ([YC Jobs, Dec 2026](https://www.ycombinator.com/companies/jog/jobs)).
- **Competitors:**
  - **Blacksmith** ($125M raised, estimated $50M annualized revenue in July 2026): Bundles colocated caching and remote Docker builds, with a $66M Series C led by Sequoia Capital in October 2026 ([Blacksmith announcement](https://www.prnewswire.com/news-releases/blacksmith-raises-sequoia-led-series-c-at-1-billion-valuation-to-scale-code-validation-302915140.html), [Sacra](https://sacra.com/c/blacksmith/)).
  - **Namespace** ($65M raised, revenue unknown): Offers macOS and Windows runners and separate development environments, with a $42M Series B led by Scale Venture Partners in October 2026 ([Namespace announcement](https://namespace.so/blog/series-b), [Sacra](https://sacra.com/c/namespace/)).
  - **Depot** ($16.6M raised per PitchBook, revenue unknown): Integrates runners with remote container builds and offers deployment in customers’ AWS accounts, with a $10M Series A reported as Felicis-led in March 2026 ([PitchBook](https://pitchbook.com/profiles/company/512896-24), [Dealroom](https://app.dealroom.co/news/feed/depot-raises-10m-series-a-led-by-felicis-to-accelerate-ci-platform-for-ai-coding-tools), [Dagger](https://dagger.io/learn/github-actions-alternatives/)).
  - **WarpBuild** ($1.5M reported raised, revenue unknown): Offers macOS, Windows, Arm and customer-cloud runners, with a reported $1.5M August 2021 pre-seed and YC listed as a lead investor ([aVenture](https://aventure.vc/companies/warpbuild-san-francisco-ca-us/fundraising), [Crunchbase](https://www.crunchbase.com/organization/argonaut-862d/financial_details), [WarpBuild Pricing](https://www.warpbuild.com/pricing)).
- **Why now:** At Jog’s October 2026 launch, Gapp identified coding agents’ increased code output as the catalyst shifting the bottleneck to CI validation ([Gapp’s launch post via EPTA, Oct 2026](https://epta.co/directory/jog)).

## Founders & Team

- **Matt Gapp (CEO):**
  - Background: University of Minnesota and North Dakota State University alumnus, former J.P. Morgan M&A analyst and Census engineer, Apache DataFusion contributor, Nobie founder, and founder of Waffles, which he sold ([YC founder profile](https://www.ycombinator.com/founders/matthew-gapp)).
  - Twitter/X: @mattgapp, approximately 2,500 followers ([X profile via teapawt, Dec 2026](https://teapawt.org/mattgapp)).
  - LinkedIn: Public profile displays Nobie and 5,000 followers, with the headline unavailable ([LinkedIn snapshot](https://www.linkedin.com/in/matthewgapp)). Direct business email: No public data found.
  - GitHub: @matthewgapp, `slop` with 6 stars ([GitHub, Dec 2026](https://github.com/matthewgapp)).
- **Nathan Jaremko (CTO):**
  - Background: University of Toronto alumnus, founding engineer at Nobie, and former Census staff engineer with prior roles at Fivetran, Wealthsimple, and PointClickCare ([YC founder profile](https://www.ycombinator.com/founders/nathan-jaremko)).
  - Twitter/X: @njaremko, 164 followers ([X profile via teapawt, Dec 2026](https://teapawt.org/njaremko)).
  - LinkedIn: Public profile displays Nobie and 221 followers, with the headline unavailable ([LinkedIn snapshot](https://ca.linkedin.com/in/njaremko)). Direct business email: No public data found.
  - GitHub: @njaremko, `samael` with 109 stars ([GitHub, Dec 2026](https://github.com/njaremko)).
- **Co-founder relationship:** YC’s Active Founders roster lists Gapp and Jaremko, who met at Census and worked together at Nobie before launching Jog in October 2026 ([YC directory](https://www.ycombinator.com/companies/jog), [EPTA](https://epta.co/directory/jog)). Jog’s LinkedIn page displays an 11–50 company-size band and 3 linked employees, while YC reports a team of 2 ([LinkedIn](https://www.linkedin.com/company/usejog), [YC directory](https://www.ycombinator.com/companies/jog)).
- **Founder-market fit:** Both founders dealt with CI costs while building Nobie’s spreadsheet product, whose Afore Capital-led pre-seed was announced before Jog’s launch and subsequent YC backing ([YC directory](https://www.ycombinator.com/companies/jog), [Gapp’s Nobie announcement](https://www.linkedin.com/posts/matthewgapp_today-were-giving-you-the-first-real-choice-activity-7482496748972777472-lH2W), [Frontrun](https://www.frontrun.vc/blog/jog-1m-run-rate-yc-w27/)).

## Key Risks

- **GitHub dependency:** Jog relies on GitHub for runner registration and workflow scheduling, and GitHub sells its own overlapping compute, creating both an upstream dependency and a native substitute ([Jog Terms & Privacy](https://usejog.com/legal/), [GitHub runner pricing](https://docs.github.com/en/billing/reference/actions-runner-pricing)).
- **Repository permissions:** Jog Personal needs repository Administration permission, which can change repository settings, and Jog says it limits its use to managing its runners and deletes each job VM and disk after use ([Jog Terms & Privacy](https://usejog.com/legal/)).
- **Workload coverage:** Jog’s Linux x64 fleet excludes macOS, Windows, Arm, GPU and fork pull-request jobs, with documented routing to GitHub runners for certain unsupported public-repository events ([Jog runner docs](https://usejog.com/docs/runners/)).
- **Capacity and onboarding:** New organizations can wait for access, and qualifying committed top-ups provide a capped one-minute start guarantee for standard runners with credits for late starts ([Jog Pricing](https://usejog.com/docs/pricing/), [Jog Terms & Privacy](https://usejog.com/legal/)).
- **Name ambiguity:** Searches for Jog also surface the fitness app Jog Together, while the CI company is identified by the `usejog.com` domain ([Apple App Store](https://apps.apple.com/us/app/jog-together/id6761753482), [YC directory](https://www.ycombinator.com/companies/jog)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | $2.09B global CI tools market in 2026, 20.72% CAGR through 2031 ([Mordor Intelligence, 2026](https://www.mordorintelligence.com/industry-reports/continuous-integration-tools-market)) |
| SAM | No public data found |
| Traction | Hundreds of customers within a month ([YC, Dec 2026](https://www.ycombinator.com/companies/jog)), 6,027 jobs and 187 CI hours reported by Dividend Solo ([Dividend Solo via teapawt, Dec 2026](https://www.teapawt.net/dividend_solo/status/2129930547879190621)), 86 Joggernaut stars ([GitHub, Dec 2026](https://github.com/usejog/joggernaut)), 0 YC job listings ([YC Jobs, Dec 2026](https://www.ycombinator.com/companies/jog/jobs)) |
| Revenue Signal | **$1M run rate reached in three weeks**, CEO-reported ([Gapp on X via teapawt](https://teapawt.org/mattgapp), [Frontrun, Dec 7, 2026](https://www.frontrun.vc/blog/jog-1m-run-rate-yc-w27/)), prepaid compute from $0.0012 per minute at 2 vCPU, billed by the second ([Jog Pricing, Dec 2026](https://usejog.com/docs/pricing/)) |
| Founders | Matt Gapp (CEO), Waffles exit and Census engineering ([YC](https://www.ycombinator.com/founders/matthew-gapp)). Nathan Jaremko (CTO), Census staff engineer and Nobie founding engineer ([YC](https://www.ycombinator.com/founders/nathan-jaremko)). |
| Competitors | Blacksmith ($125M raised, estimated $50M annualized revenue, remote Docker builds) ([Blacksmith](https://www.prnewswire.com/news-releases/blacksmith-raises-sequoia-led-series-c-at-1-billion-valuation-to-scale-code-validation-302915140.html), [Sacra](https://sacra.com/c/blacksmith/)), Namespace ($65M raised, revenue unknown, macOS and Windows runners) ([Namespace](https://namespace.so/blog/series-b), [Sacra](https://sacra.com/c/namespace/)), Depot ($16.6M raised, revenue unknown, AWS deployment and container builds) ([PitchBook](https://pitchbook.com/profiles/company/512896-24), [Dagger](https://dagger.io/learn/github-actions-alternatives/)), WarpBuild ($1.5M reported raised, revenue unknown, customer-cloud runners) ([aVenture](https://aventure.vc/companies/warpbuild-san-francisco-ca-us/fundraising), [WarpBuild](https://www.warpbuild.com/pricing)) |
| Moat Signals | Host, peer, and object-storage cache with petabytes served weekly, company-reported ([Jog runner docs](https://usejog.com/docs/runners/), [Jog homepage](https://usejog.com/)) |
| Risk Factors | GitHub dependency, repository Administration permissions, Linux x64 workload limits ([Jog Terms & Privacy](https://usejog.com/legal/), [Jog runner docs](https://usejog.com/docs/runners/)) |
| Founder Reach | Matt Gapp: X ~2,500, LinkedIn 5,000, `slop` 6 stars ([teapawt](https://teapawt.org/mattgapp), [LinkedIn](https://www.linkedin.com/in/matthewgapp), [GitHub](https://github.com/matthewgapp)). Nathan Jaremko: X 164, LinkedIn 221, `samael` 109 stars ([teapawt](https://teapawt.org/njaremko), [LinkedIn](https://ca.linkedin.com/in/njaremko), [GitHub](https://github.com/njaremko)). |
| Distribution Signals | X launch 77,105 views ([EPTA, Nov 2026](https://epta.co/directory/jog)), Show HN launch ([Hacker News, Oct 2026](https://news.ycombinator.com/item?id=50263941)), 546 company X followers and 194 company LinkedIn followers ([teapawt](https://www.teapawt.net/usejog), [LinkedIn](https://www.linkedin.com/company/usejog), Dec 2026) |
| Emails | No public data found |
