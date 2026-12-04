# Tesser

> Disposable cloud VMs for development

| Field | Value |
|-------|-------|
| Website | https://tesser.sh/ |
| YC Page | https://www.ycombinator.com/companies/tesser |
| Batch | Winter 2027 |
| Industry | B2B / B2B -> Infrastructure |
| Team Size | 2 |
| Founder Count | 2 |
| Location |  |
| Tags | Developer Tools |
| YC Partner | Vivian Midha Shen |
| Emails | jeffrey@tesser.sh (Jeffrey Lin, CEO and company contact, [Tesser](https://tesser.sh/), [Lin’s profile](https://www.jeffreylin.dev/)) |

## The Idea

- **Problem:** Developers running coding agents across parallel Git worktrees can exhaust laptop CPU and create port conflicts when they run each branch’s dev server, tests, and builds locally ([Tesser](https://tesser.sh/)).
- **Approach:** Tesser’s CLI syncs each local worktree to a VM booted from a snapshot with dependencies and caches, forwards dev-server ports to localhost, and can run workloads on Tesser’s cloud, customer AWS accounts, or Linux hardware ([Tesser](https://tesser.sh/), [Y Combinator](https://www.ycombinator.com/companies/tesser)).
- **Differentiation:** Tesser syncs the local checkout before commands and routes dependencies across boxes, GitHub Codespaces starts from a hosted repository clone, Coder uses a customer-operated control plane, E2B exposes SDK-managed sandboxes, and Boat offers persistent VMs with virtual desktops ([Tesser comparison](https://tesser.sh/compare), [GitHub Docs](https://docs.github.com/en/codespaces/about-codespaces/what-are-codespaces), [Boat](https://boat.dev/)).
- **Business Model:** The free tier includes $5 in credit, paid plans cost $20, $100, or $500 per month plus usage beyond included credits, hosted VMs cost $0.045–$0.29 per awake hour billed by the second, and customer-hosted compute costs $0.01 per vCPU-hour ([Tesser Pricing, Dec 2026](https://tesser.sh/pricing)).
- **TAM/SAM:** No public TAM/SAM data found for this specific segment.
- **GTM / Distribution:** Developers can sign up directly, install the CLI, and configure their existing coding agent through the quickstart, and Tesser also offers booked calls ([Tesser](https://tesser.sh/), [Tesser Quickstart](https://tesser.sh/docs/quickstart)).

## Defensibility

- **Moat today:** Tesser documents manifest-based routing across boxes and reports about three seconds to start a VM from a repository snapshot with dependencies already installed ([Tesser](https://tesser.sh/), [Tesser service wiring](https://tesser.sh/docs/wiring)).
- **Future moat:** [Inferred]: Teams that encode service dependencies and CI workflows in Tesser could incur migration work when switching, although public retention and migration data are unavailable ([Tesser service wiring](https://tesser.sh/docs/wiring), [Tesser Changelog](https://tesser.sh/docs/changelog)).
- **Market structure:** No structural barrier identified at this stage.
- **Commoditization risk:** Boat already offers snapshot forking and port forwarding, and Coder Desktop offers local file sync, so both have components of Tesser’s VM workflow ([Boat](https://boat.dev/), [Tesser comparison](https://tesser.sh/compare)).

## Market & Traction

- **Traction signals:**
  - 44K views on the November 2 public X launch post, measured November 16 ([Doomers AI, Nov 2026](https://doomers.ai/launches/tesser)).
  - 245 followers on company X account @tesser_sh ([Teapawt X mirror, Dec 2026](https://teapawt.org/tesser_sh)).
  - v1.0 released December 1, with coverage of the AWS and Linux deployment options and GitHub Actions support ([Tesser Changelog, Dec 2026](https://tesser.sh/docs/changelog), [Dealroom, Dec 2026](https://app.dealroom.co/companies/tesser_3)).
  - 0 open roles on YC’s jobs page ([YC Jobs, Dec 2026](https://www.ycombinator.com/companies/tesser/jobs)).
- **Competitors:**
  - Boat (total funding undisclosed, $1.82M ARR): Persistent Ubuntu VMs with virtual desktops and SDKs, with an undisclosed GR Angel investment reported in November 2026 ([Boat](https://boat.dev/), [GR Angel interview, Nov 2026](https://www.nitter.cf/grangelvc/status/2127482513417445770), [Dealroom, Nov 2026 via search snippet](https://app.dealroom.co/news/note/boat-hits-3-3m-run-rate-renting-cloud-computers-to-ai-agents)).
  - Coder ($173M raised, current revenue unknown): Self-hosted enterprise workspaces and control plane, with a $90M Series C led by KKR in April 2026 and more than $1M in historical revenue reported for 2023 ([PitchBook](https://pitchbook.com/profiles/company/226691-65), [Coder, Apr 2026](https://coder.com/blog/90m-series-c-led-by-kkr-to-advance-secure-enterprise-ai-development), [CEO Josh Epstein, Sep 2026 via search snippet](https://www.linkedin.com/posts/josh-epstein-5783aa_lfg-activity-7510730881616121857-ArnR)).
  - E2B ($43.8M raised per PitchBook, $120M annualized revenue run rate reported for October 2026): SDK-managed sandboxes for executing agent workloads, with a $21M Series A led by Insight Partners in July 2025 ([PitchBook](https://pitchbook.com/profiles/company/530605-18), [E2B, Jul 2025](https://e2b.dev/resources/series-a), [Hub71, Nov 2026](https://explorer.hub71.com/news/note/e2b-founder-annualized-run-rate-hit-120m-in-october)).
  - GitHub Codespaces (product-level funding undisclosed, revenue unknown): GitHub-managed, repository-based development containers with browser or VS Code editing ([GitHub Docs](https://docs.github.com/en/codespaces/about-codespaces/what-are-codespaces)).
- **Why now:** [Inferred]: The increase in GitHub pull requests starting from an agent draft, from 17% in March to over 40% in September 2026, gives teams more reason to run agent workloads in separate environments ([GitHub Octoverse, Oct 2026](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)).

## Founders & Team

- **Jeffrey Lin (Founder/CEO):**
  - **Background:** Studied Systems Design Engineering at Waterloo, was a founding engineer at Fleetline and an engineering intern at Shopify and Agentnoon, and reports exits from UWSummit and Brainrot.mov ([Y Combinator](https://www.ycombinator.com/founders/chen-fei-lin), [Lin’s projects](https://www.jeffreylin.dev/projects)). His company email is jeffrey@tesser.sh ([Lin’s profile](https://www.jeffreylin.dev/)).
  - **Twitter/X:** @jeeffreyLin, 826 followers ([Teapawt X mirror, Dec 2026](https://teapawt.org/jeeffreyLin)).
  - **LinkedIn:** “University of Waterloo” in the public listing, approximately 3K followers ([LinkedIn, Dec 2026 via search snippet](https://ca.linkedin.com/in/jeffreyllin)).
  - **GitHub:** @JeffreyLin1, `agility` has 2 stars ([GitHub, Dec 2026](https://github.com/JeffreyLin1/agility)).
- **Rohan Godha (Founder/CTO):**
  - **Background:** Georgia Tech computer science candidate, former Mintlify engineer who reworked its editor, former Rocket Lab intern who built Kubernetes-based simulations, and founder of Brainrot.mov, which he lists as acquired in December 2025 ([Y Combinator](https://www.ycombinator.com/companies/tesser), [Godha’s résumé](https://www.rohangodha.com/Resume.pdf)). His published résumé contact is rgodha3@gatech.edu ([Godha’s résumé](https://www.rohangodha.com/Resume.pdf)).
  - **Twitter/X:** @rohandevs, approximately 1.1K followers ([Zamantika X mirror, Nov 2026](https://zamantika.com/en/profile/rohandevs)).
  - **LinkedIn:** “Mintlify” in the public listing, approximately 2K followers ([LinkedIn, Dec 2026 via search snippet](https://www.linkedin.com/in/rohan-godha)).
  - **GitHub:** @rgodha24, `walgithub` has 139 stars ([GitHub, Dec 2026](https://github.com/rgodha24/walgithub)).
- **Co-founder relationship:** Lin and Godha previously built and sold Brainrot.mov together, and Lin reports that the prior venture reached about $1K MRR ([Lin’s LinkedIn post](https://www.linkedin.com/posts/jeffreyllin_sold-another-side-project-a-few-months-activity-7410726180309516288-k3sf), [Lin’s projects](https://www.jeffreylin.dev/projects)).
- **Founder-market fit:** Lin worked on Shopify’s Sidekick and Fleetline’s optimization software, Godha worked on editor performance and Kubernetes workloads, and YC lists them as Tesser’s two active founders with Vivian Midha Shen as primary partner ([Lin’s work history](https://www.jeffreylin.dev/work), [Godha’s résumé](https://www.rohangodha.com/Resume.pdf), [Y Combinator](https://www.ycombinator.com/companies/tesser)).

## Key Risks

- **Substitution:** Coder already embeds cloud coding agents in enterprise-controlled workspaces, overlapping with Tesser’s customer-hosted execution option, while Tesser documents per-worktree sync and localhost service routing ([Coder, Sep 2026](https://coder.com/blog/coder-and-spacexai-collaborate-to-bring-agentic-coding-inside-the-worlds-most-regulated-enterprises), [Tesser comparison](https://tesser.sh/compare)).
- **Launch reliability:** Tesser documents that EC2 capacity or quota refusals can block VM creation, and its beta terms provide no uptime commitment ([Tesser Changelog, Dec 2026](https://tesser.sh/docs/changelog), [Tesser Terms, Nov 2026](https://tesser.sh/terms)).
- **Data handling:** Tesser’s hosted VMs run on US AWS infrastructure and its control plane can receive crash output, while the customer-AWS option keeps code and disks in the customer account and supports disabling crash-output forwarding ([Tesser Privacy Policy, Nov 2026](https://tesser.sh/privacy)).
- **Name collision:** A separate Tesser founded by Geetha Panchapakesan sells cross-border stablecoin payments infrastructure, creating a risk of misattributing financing records ([Wilson Sonsini, Oct 2025](https://www.wsgr.com/en/insights/wilson-sonsini-advises-tesser-on-dollar45-million-seed-round.html)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | No public data found |
| SAM | No public data found |
| Traction | 44K public launch-post views ([Doomers AI, Nov 2026](https://doomers.ai/launches/tesser)), 245 company X followers ([Teapawt, Dec 2026](https://teapawt.org/tesser_sh)), 0 YC job postings ([YC Jobs, Dec 2026](https://www.ycombinator.com/companies/tesser/jobs)) |
| Revenue Signal | Free tier with $5 credit, paid plans at $20, $100, and $500/month plus excess usage, hosted compute at $0.045–$0.29/awake hour, customer-hosted compute at $0.01/vCPU-hour ([Tesser Pricing, Dec 2026](https://tesser.sh/pricing)) |
| Founders | Jeffrey Lin (CEO), Waterloo, Fleetline, Shopify. Rohan Godha (CTO), Georgia Tech, Mintlify, Brainrot.mov exit ([Y Combinator](https://www.ycombinator.com/companies/tesser)) |
| Competitors | Boat (funding undisclosed, $1.82M ARR, persistent VMs and desktops, [GR Angel, Nov 2026](https://www.nitter.cf/grangelvc/status/2127482513417445770)); Coder ($173M raised, current revenue unknown, self-hosted workspaces, [PitchBook](https://pitchbook.com/profiles/company/226691-65), [Coder](https://coder.com/blog/90m-series-c-led-by-kkr-to-advance-secure-enterprise-ai-development)); E2B ($43.8M raised, $120M annualized run rate, SDK-managed sandboxes, [PitchBook](https://pitchbook.com/profiles/company/530605-18), [Hub71, Nov 2026](https://explorer.hub71.com/news/note/e2b-founder-annualized-run-rate-hit-120m-in-october)); GitHub Codespaces (product funding undisclosed, revenue unknown, hosted repository containers, [GitHub Docs](https://docs.github.com/en/codespaces/about-codespaces/what-are-codespaces)) |
| Moat Signals | Snapshot-based startup reported at about three seconds and manifest-based routing across boxes ([Tesser](https://tesser.sh/), [Tesser service wiring](https://tesser.sh/docs/wiring)) |
| Risk Factors | Enterprise substitution ([Coder](https://coder.com/blog/coder-and-spacexai-collaborate-to-bring-agentic-coding-inside-the-worlds-most-regulated-enterprises)), EC2 capacity limits ([Tesser Changelog](https://tesser.sh/docs/changelog)), hosted data handling ([Tesser Privacy Policy](https://tesser.sh/privacy)) |
| Founder Reach | Jeffrey Lin, X 826 ([Teapawt, Dec 2026](https://teapawt.org/jeeffreyLin)), LinkedIn 3K ([LinkedIn via search snippet](https://ca.linkedin.com/in/jeffreyllin)), `agility` 2 stars ([GitHub](https://github.com/JeffreyLin1/agility)). Rohan Godha, X 1.1K ([Zamantika, Nov 2026](https://zamantika.com/en/profile/rohandevs)), LinkedIn 2K ([LinkedIn via search snippet](https://www.linkedin.com/in/rohan-godha)), `walgithub` 139 stars ([GitHub](https://github.com/rgodha24/walgithub)). |
| Distribution Signals | November 2 public X launch, 44K views by November 16 ([Doomers AI, Nov 2026](https://doomers.ai/launches/tesser)), self-serve CLI onboarding and bookable calls ([Tesser](https://tesser.sh/)), v1.0 release coverage ([Dealroom, Dec 2026](https://app.dealroom.co/companies/tesser_3)) |
| Emails | jeffrey@tesser.sh (Jeffrey Lin, CEO and company contact, [Tesser](https://tesser.sh/), [Lin’s profile](https://www.jeffreylin.dev/)) |
