# Tesser

> Disposable cloud VMs for development

| Field | Value |
|-------|-------|
| Website | https://tesser.sh/ |
| YC Page | https://www.ycombinator.com/companies/tesser |
| Batch | Winter 2027 ([Y Combinator](https://www.ycombinator.com/companies/tesser)) |
| Industry | B2B / B2B -> Infrastructure |
| Team Size | 2 |
| Founder Count | 2 |
| Location |  |
| Tags | Developer Tools |
| YC Partner | Vivian Midha Shen ([Y Combinator](https://www.ycombinator.com/companies/tesser)) |
| Emails | jeffrey@tesser.sh (Jeffrey Lin, [Tesser](https://tesser.sh/), [founder website](https://www.jeffreylin.dev/)), rgodha3@gatech.edu (Rohan Godha’s published résumé contact, [founder résumé](https://www.rohangodha.com/Resume.pdf)) |

## The Idea

- **Problem:** Software teams running coding agents in parallel can exhaust laptop CPU and encounter port conflicts when separate Git worktrees each run their own dev servers, tests, and builds locally ([Tesser](https://tesser.sh/)).
- **Approach:** Tesser’s CLI syncs each local worktree to an isolated VM, starts it from a snapshot with dependencies and caches, routes services back to localhost, and can reuse the environment for GitHub Actions across Tesser-hosted, customer AWS, or customer Linux compute ([Tesser](https://tesser.sh/), [Y Combinator](https://www.ycombinator.com/companies/tesser)).
- **Differentiation:** Tesser syncs an existing checkout into VMs under a managed control plane, while GitHub Codespaces clones from GitHub, Coder customers operate their own control plane, and E2B supplies SDK-provisioned sandboxes ([Tesser comparison](https://tesser.sh/compare), [GitHub Docs](https://docs.github.com/en/codespaces/about-codespaces/what-are-codespaces), [Coder Docs](https://coder.com/docs), [E2B](https://e2b.dev/resources/series-a)).
- **Business Model:** Free carries $5 of credit, Pro, Max, and Ultra charge $20, $100, and $500 per month with matching usage credits, hosted VMs cost $0.045–$0.29 per awake hour billed by the second, and bring-your-own compute costs $0.01 per awake vCPU-hour ([Tesser pricing](https://tesser.sh/pricing), Dec 2026).
- **TAM/SAM:** FinnaFund estimated $5.4B TAM and $1.6B reachable market for per-developer remote agent compute in 2026 without a segment growth rate, and its spend assumption adds VM charges to a Pro fee that already includes usage credit ([FinnaFund](https://finnafund.com/companies/tesser), [Tesser pricing](https://tesser.sh/pricing)).
- **GTM / Distribution:** Tesser offers self-serve CLI onboarding, a free tier, agent setup guides, and founder-led distribution through an X launch ([Tesser](https://tesser.sh/), [pricing](https://tesser.sh/pricing), [launch post, Nov 2026](https://www.teapawt.org/rohandevs/status/2117297559178023045)).

## Defensibility

- **Moat today:** No defensibility signals found in public sources.
- **Future moat:** [Inferred]: Shared snapshots, service routing, and CI configuration could raise switching costs if teams standardize on them, with public evidence currently limited to documented functionality ([Y Combinator](https://www.ycombinator.com/companies/tesser)).
- **Market structure:** No structural barrier identified at this stage.
- **Commoditization risk:** Boxes.dev already offers snapshot-based devboxes and localhost access, and GitHub Copilot already provisions isolated cloud execution environments ([Boxes.dev on YC](https://www.ycombinator.com/companies/boxesdev), [GitHub Docs](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes)).

## Market & Traction

- **Traction signals:**
  - Public signup opened October 21, 2026 ([Tesser changelog](https://tesser.sh/docs/changelog)).
  - November 2 launch post reached 44K X views and ranked 4th of 10 IDE and coding-environment launches tracked by The Launch Video Company ([The Launch Video Company](https://www.launchvideo.com/directory/tesser), Dec 2026).
  - Customer testimonial: Kyle Finken wrote that he “couldn’t imagine working without it” in the launch thread ([X via teapawt](https://www.teapawt.org/rohandevs/status/2117297559178023045), Nov 2026).
  - 253 followers on X at `@tesser_sh` ([X via teapawt](https://www.teapawt.net/tesser_sh), Dec 2026).
  - Company profile and product review published by FinnaFund ([FinnaFund](https://finnafund.com/companies/tesser), Dec 2026).
  - 0 open YC job postings ([YC Jobs](https://www.ycombinator.com/companies/tesser/jobs), Dec 2026).
- **Competitors:**
  - **Boxes.dev** (total funding unverified, revenue unknown): Starts agents inside cloud devboxes from Slack or Linear, with Dealroom recording a $125K September 2026 seed entry and YC listing it in Fall 2026 ([Boxes.dev](https://boxes.dev/), [Dealroom](https://app.dealroom.co/companies/boxes_dev), [YC](https://www.ycombinator.com/companies/boxesdev)).
  - **Coder** ($160M across tracked rounds, revenue unknown): Customers run its control plane and template-based workspaces on their infrastructure, and KKR led its $90M Series C in April 2026 ([FundingData](https://fundingdata.com/c/coder), [Coder Docs](https://coder.com/docs), [Coder](https://coder.com/blog/coders-customers-led-our-series-c-what-that-tells-me-about-ai)).
  - **E2B** ($32.5M raised, $120M estimated annualized revenue in October 2026): Provides SDK-driven agent sandboxes and raised a $21M Series A led by Insight Partners in July 2025 ([SetterVC](https://settervc.com/company/e2b), [Sacra](https://sacra.com/c/e2b/), [E2B](https://e2b.dev/resources/series-a)).
  - **Daytona** ($91M raised, $100M estimated annualized revenue in October 2026): Provisions agent sandboxes through APIs and SDKs and raised a $60M Series B led by FirstMark Growth in October 2026 ([Daytona](https://www.daytona.io/dotfiles/daytona-raises-60m-series-b-to-build-the-agent-cloud), [Sacra](https://sacra.com/c/daytona/)).
  - **GitHub Codespaces** (GitHub product, standalone revenue unknown): Provides GitHub-hosted environments configured with dev containers, and Microsoft acquired GitHub for $7.5B in 2018 ([GitHub Docs](https://docs.github.com/en/codespaces/about-codespaces/what-are-codespaces), [Microsoft](https://news.microsoft.com/announcement/microsoft-acquires-github/)).
- **Why now:** [Inferred]: OpenAI’s February 2026 Codex desktop release made parallel agent sessions in isolated Git worktrees a first-party workflow, increasing the number of branches a developer can run concurrently ([OpenAI](https://openai.com/index/introducing-the-codex-app/)).

## Founders & Team

- **Jeffrey Lin (Founder/CEO):**
  - Background: Lin is on leave from Waterloo Systems Design Engineering, was a Fleetline founding engineer and a Shopify and Agentnoon engineering intern, and reports selling UWSummit to Clado and selling Brainrot.mov ([YC](https://www.ycombinator.com/founders/chen-fei-lin), [founder website](https://www.jeffreylin.dev/), [UWSummit repository](https://github.com/TheJerseyClub/UWSummit)). His business email is jeffrey@tesser.sh ([Tesser](https://tesser.sh/)).
  - Twitter/X: `@jeeffreyLin`, 844 followers ([X via teapawt](https://www.teapawt.org/jeeffreyLin), Dec 2026).
  - LinkedIn: Public title “Jeffrey Lin - University of Waterloo - Canada,” with the current headline unavailable ([LinkedIn via search snippet](https://ca.linkedin.com/in/jeffreyllin)).
  - GitHub: `@JeffreyLin1`, pinned repository `agility` with 2 stars ([GitHub](https://github.com/JeffreyLin1/agility), Dec 2026).
- **Rohan Godha (Founder/CTO):**
  - Background: Godha studies computer science at Georgia Tech, worked on Mintlify’s editor and interned at Rocket Lab, and reports that Brainrot.mov was acquired after reaching 1,500+ creators ([YC](https://www.ycombinator.com/founders/rohan-godha), [founder résumé](https://www.rohangodha.com/Resume.pdf)). His published résumé contact is rgodha3@gatech.edu ([founder résumé](https://www.rohangodha.com/Resume.pdf)).
  - Twitter/X: `@rohandevs`, 1.1K followers ([X via teapawt](https://www.teapawt.org/rohandevs), Dec 2026).
  - LinkedIn: Public title “Rohan Godha - Mintlify,” with 2K followers in the indexed profile and the current headline unavailable ([LinkedIn via search snippet](https://www.linkedin.com/in/rohan-godha)).
  - GitHub: `@rgodha24`, object-storage Git server `walgithub` with 139 stars ([GitHub](https://github.com/rgodha24/walgithub), Dec 2026).
- **Co-founder relationship:** Lin said he joined Godha to build Brainrot.mov before Tesser, and identified $1K in monthly revenue for Brainrot.mov ([LinkedIn via search snippet](https://ca.linkedin.com/in/jeffreyllin), [Lin’s website](https://www.jeffreylin.dev/)).
- **Founder-market fit:** YC’s Active Founders roster lists Lin and Godha, whose prior work includes engineering at Fleetline, developer-tool performance work at Mintlify, and building a Git server on object storage, with Vivian Midha Shen listed as Tesser’s YC partner ([YC](https://www.ycombinator.com/companies/tesser), [Godha’s résumé](https://www.rohangodha.com/Resume.pdf), [GitHub](https://github.com/rgodha24/walgithub)).

## Key Risks

- **Platform substitution:** OpenAI and GitHub offer cloud execution inside their coding products, which can absorb workloads Tesser targets, while Tesser supports multiple agents and customer-owned compute ([OpenAI](https://help.openai.com/en/articles/20001545-using-codex-cloud), [GitHub Docs](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes), [Tesser](https://tesser.sh/)).
- **Wake reliability:** In a December 3 benchmark, 23 of 100 default-machine wakes exceeded the 60-second test deadline, which can interrupt interactive development when idle VMs hibernate ([Sandbox Bench methodology](https://aisandboxbench.com/methodology/), [Tesser](https://tesser.sh/)).
- **Source and log handling:** Hosted snapshots can contain repository files, and crash output can reach Tesser’s control plane, while customer AWS deployments can keep snapshots in-account and disable crash-output collection ([Tesser security docs](https://tesser.sh/docs/where-your-code-goes)).
- **Name collision:** A cross-border payments company also uses the Tesser name, so financing and press results require a domain and founder check ([Wilson Sonsini](https://www.wsgr.com/print/v2/content/49058399/Wilson-Sonsini-Advises-Tesser-on-%244.5-Million-Seed-Round.pdf), [YC](https://www.ycombinator.com/companies/tesser)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | $5.4B remote agent-compute desk estimate, with segment CAGR unpublished ([FinnaFund](https://finnafund.com/companies/tesser), 2026) |
| SAM | $1.6B reachable-market desk estimate ([FinnaFund](https://finnafund.com/companies/tesser), 2026) |
| Traction | 44K launch-post views ([The Launch Video Company](https://www.launchvideo.com/directory/tesser), Nov 2026 launch), 253 company X followers ([X via teapawt](https://www.teapawt.net/tesser_sh), Dec 2026), 0 YC job postings ([YC Jobs](https://www.ycombinator.com/companies/tesser/jobs), Dec 2026) |
| Revenue Signal | Free tier with $5 credit, paid plans at $20/$100/$500 per month with matching usage credits, hosted VMs at $0.045–$0.29 per awake hour ([Tesser pricing](https://tesser.sh/pricing), Dec 2026) |
| Founders | Jeffrey Lin (CEO), Waterloo, Fleetline, UWSummit sale to Clado ([YC](https://www.ycombinator.com/founders/chen-fei-lin), [GitHub](https://github.com/TheJerseyClub/UWSummit)). Rohan Godha (CTO), Georgia Tech, Mintlify, reported Brainrot.mov exit ([YC](https://www.ycombinator.com/founders/rohan-godha)). |
| Competitors | Boxes.dev (funding total unverified, revenue unknown, Slack and Linear orchestration) ([Boxes.dev](https://boxes.dev/), [Dealroom](https://app.dealroom.co/companies/boxes_dev)). Coder ($160M tracked, revenue unknown, self-hosted control plane) ([FundingData](https://fundingdata.com/c/coder), [Coder Docs](https://coder.com/docs)). E2B ($32.5M raised, $120M estimated annualized revenue, sandbox SDK) ([SetterVC](https://settervc.com/company/e2b), [Sacra](https://sacra.com/c/e2b/)). Daytona ($91M raised, $100M estimated annualized revenue, API-provisioned sandboxes) ([Daytona](https://www.daytona.io/dotfiles/daytona-raises-60m-series-b-to-build-the-agent-cloud), [Sacra](https://sacra.com/c/daytona/)). GitHub Codespaces (GitHub product, revenue unknown, hosted dev containers) ([GitHub Docs](https://docs.github.com/en/codespaces/about-codespaces/what-are-codespaces)). |
| Moat Signals | No public data found |
| Risk Factors | Platform substitution, VM wake reliability, source and log handling ([OpenAI](https://help.openai.com/en/articles/20001545-using-codex-cloud), [Sandbox Bench](https://aisandboxbench.com/methodology/), [Tesser security docs](https://tesser.sh/docs/where-your-code-goes)) |
| Founder Reach | Lin: 844 X followers, `agility` 2 stars ([X via teapawt](https://www.teapawt.org/jeeffreyLin), [GitHub](https://github.com/JeffreyLin1/agility)). Godha: 1.1K X followers, 2K LinkedIn followers, `walgithub` 139 stars ([X via teapawt](https://www.teapawt.org/rohandevs), [LinkedIn via search snippet](https://www.linkedin.com/in/rohan-godha), [GitHub](https://github.com/rgodha24/walgithub)). |
| Distribution Signals | Open signup October 21, 2026 ([Tesser changelog](https://tesser.sh/docs/changelog)), November 2 X launch ranked 4th of 10 in the tracker’s IDE and coding-environment category ([The Launch Video Company](https://www.launchvideo.com/directory/tesser)) |
| Emails | jeffrey@tesser.sh (Jeffrey Lin, [Tesser](https://tesser.sh/), [founder website](https://www.jeffreylin.dev/)), rgodha3@gatech.edu (Rohan Godha’s published résumé contact, [founder résumé](https://www.rohangodha.com/Resume.pdf)) |
