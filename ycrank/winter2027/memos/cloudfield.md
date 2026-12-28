# Cloudfield

> Multiplayer cloud sandboxes for AI coding agents

| Field | Value |
|-------|-------|
| Website | https://cloudfield.ai/ |
| YC Page | https://www.ycombinator.com/companies/cloudfield |
| Batch | Winter 2027 |
| Industry | B2B / B2B -> Infrastructure |
| Team Size | 4 |
| Founder Count | 3 |
| Location | San Francisco, CA, USA |
| Tags | Developer Tools, Swarm AI, DevOps, Enterprise Software |
| YC Partner | Jared Friedman |
| Emails | hugo@cloudfield.ai — Hugo Huang, security reports ([Cloudfield GitHub docs](https://github.com/3xDevOps/cloudfield/blob/main/docs/failure-handling.md), via search snippet), team@cloudfield.ai — shared support ([Cloudfield GitHub README](https://github.com/3xDevOps/cloudfield)), team@onaether.dev — legacy edge privacy requests ([Cloudfield app privacy policy](https://cloudfield.ai/docs/privacy)) |

## The Idea

- **Problem:** Engineering teams running coding agents on developers’ separate machines have to coordinate changes manually when parallel agents edit the same code or duplicate work ([YC profile](https://www.ycombinator.com/companies/cloudfield), via search snippet).
- **Approach:** Cloudfield gives each agent session its own virtual machine and Git branch, lets teammates observe, prompt or take over live sessions, and lets agents message each other when edits overlap ([Cloudfield website](https://cloudfield.ai/)).
- **Differentiation:** Cloudfield adds live handoffs and cross-agent messaging to third-party coding CLIs on a team-operated server, compared with Daytona’s programmable sandbox API and Ona’s bundled software-engineering agents and browser IDE ([Cloudfield FAQ](https://cloudfield.ai/faq), [Daytona](https://www.daytona.io/dotfiles/daytona-raises-60m-series-b-to-build-the-agent-cloud), [Ona](https://ona.com/stories/gitpod-is-now-ona)).
- **Business Model:** The self-hosted runtime is GPL-3.0, users pay their own infrastructure and agent providers, and Cloudfield lists managed workspaces and optional on-demand compute as coming soon without publishing prices ([Cloudfield FAQ](https://cloudfield.ai/faq), [Cloudfield website](https://cloudfield.ai/)).
- **TAM/SAM:** No public TAM/SAM data found for this specific segment.
- **GTM / Distribution:** Cloudfield distributes through GitHub releases and a self-service Linux quickstart, with an email link for managed-workspace inquiries ([Cloudfield releases](https://github.com/3xDevOps/cloudfield/releases), [Cloudfield quickstart](https://cloudfield.ai/docs/quickstart), [Cloudfield website](https://cloudfield.ai/)).

## Defensibility

- **Moat today:** No defensibility signals found in public sources.
- **Future moat:** [Inferred]: Repository-specific team notes and session history could create switching costs as teams accumulate context, with no public data found on retention or migration costs ([Cloudfield GitHub README](https://github.com/3xDevOps/cloudfield)).
- **Market structure:** No structural barrier identified at this stage.
- **Commoditization risk:** [Inferred]: Coding-agent vendors can build on existing parallel-session and branch-isolation features to add collaboration, and OpenAI has already announced that it will bring Ona’s cloud environments to Codex ([OpenAI Codex app](https://openai.com/index/introducing-the-codex-app/), [OpenAI acquisition announcement](https://openai.com/index/openai-to-acquire-ona/)).

## Market & Traction

- **Traction signals:**
  - 19 GitHub stars and 4 forks ([Cloudfield GitHub repository](https://github.com/3xDevOps/cloudfield), Dec 28, 2026).
  - Cloudfield reports using its own product to build Cloudfield ([YC profile](https://www.ycombinator.com/companies/cloudfield), Dec 2026, via search snippet).
  - 0 open jobs on YC ([YC profile](https://www.ycombinator.com/companies/cloudfield), Dec 2026, via search snippet).
  - Cloudfield v0.13.0 shipped with an Android APK and desktop artifacts, continuing the product formerly branded Aether through November 2026 ([GitHub release](https://github.com/3xDevOps/cloudfield/releases/tag/v0.13.0), Dec 28, 2026, [Cloudfield app privacy policy](https://cloudfield.ai/docs/privacy)).
- **Competitors:**
  - **Daytona** ($91M raised, $100M annualized revenue run rate): provides programmable agent sandboxes and raised a $60M Series B led by FirstMark Growth in October 2026 ([Daytona funding announcement](https://www.daytona.io/dotfiles/daytona-raises-60m-series-b-to-build-the-agent-cloud), [Daytona revenue announcement](https://www.daytona.io/dotfiles/1m-to-100m-run-rate-in-4-quarters), Nov 2026).
  - **E2B** (over $37M raised, $120M estimated annualized revenue in October 2026): sells SDK-accessible agent sandbox infrastructure and raised a $21M Series A led by Insight Partners in July 2025 ([Insight Partners jobs board](https://jobs.insightpartners.com/companies/e2b/jobs/91751981-community-events-marketing-manager), [Sacra](https://sacra.com/c/e2b/), [E2B](https://e2b.dev/about)).
  - **Ona, formerly Gitpod** ($41M raised as reported by Seedtable, revenue unknown): bundles its own software-engineering agents with reproducible environments, raised a $25M Series A led by Tom Preston-Werner in November 2022, and entered an acquisition agreement with OpenAI announced in June 2026 ([Seedtable](https://seedtable.com/companies/gitpod/funding-rounds), via search snippet, [Nordic9](https://nordic9.com/news/gitpod-raised-25-million-in-series-a-funding-in-a-round-led-by-tom-preston-werner/), [Ona](https://ona.com/stories/gitpod-is-now-ona), [OpenAI](https://openai.com/index/openai-to-acquire-ona/)).
  - **Factory** (over $400M raised, $100M estimated annualized revenue in November 2026): supplies its own Droids and multi-agent workflows, and announced a $200M round in September 2026 without naming a lead ([Factory funding announcement](https://factory.com/news/5-billion-valuation), [Factory product announcement](https://factory.com/news/series-c), [Sacra](https://sacra.com/c/factory/)).
- **Why now:** [Inferred]: OpenAI’s February 2026 release of parallel Codex sessions made concurrent agent work accessible from a desktop app, while code-sandbox adoption among AI builders surveyed by Menlo Ventures rose from 11% in 2025 to 40% in 2026 ([OpenAI](https://openai.com/index/introducing-the-codex-app/), [Menlo Ventures](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/)).

## Founders & Team

- **Hugo Huang (Co-Founder, listed as CTO by The Org):**
  - Background: Lists Johns Hopkins Whiting School of Engineering, worked in software and AI engineering at Infera Biosystems, and is named as a Cloudfield security contact at hugo@cloudfield.ai ([LinkedIn](https://www.linkedin.com/in/hugohfy), via search snippet, [YC profile](https://www.ycombinator.com/companies/cloudfield), via search snippet, [The Org](https://theorg.com/org/cloudfield/person/hugo-huang), via search snippet, [Cloudfield GitHub docs](https://github.com/3xDevOps/cloudfield/blob/main/docs/failure-handling.md), via search snippet).
  - Twitter/X: No public account found.
  - LinkedIn: Public headline unavailable, with Infera listed and 192 followers in the indexed profile ([LinkedIn](https://www.linkedin.com/in/hugohfy), 2026 snapshot, via search snippet).
  - GitHub: @ilovecrayons, pinned 3xDevOps/cloudfield repository with 19 stars ([GitHub](https://github.com/ilovecrayons), Dec 28, 2026).
- **Artemii Remizov (Co-Founder):**
  - Background: On leave from Stanford according to YC, contributed to TheoremSearch and TheoremGraph at UW Math AI Lab, and has a published Stanford contact at aremizov@stanford.edu ([YC profile](https://www.ycombinator.com/companies/cloudfield), via search snippet, [UW Math AI Lab](https://ai.math.uw.edu/research/), [Stanford Profiles](https://profiles.stanford.edu/artemii-remizov)).
  - Twitter/X: No public account found.
  - LinkedIn: Public headline unavailable, with UW Math AI Lab listed and 371 followers in the indexed profile ([LinkedIn](https://www.linkedin.com/in/artemiiremizov), 2026 snapshot, via search snippet).
  - GitHub: Personal handle unverified, with coauthorship credited on UW Math AI Lab’s TheoremSearch repository, which had 27 stars ([GitHub](https://github.com/uw-math-ai/TheoremSearch), Dec 28, 2026).
- **Varsh Satti (Co-Founder):**
  - Background: YC credits Satti’s prior internet-safety tool with 2M+ monthly users and a 100K+ member Discord, and Linux kernel correspondence lists varsh@varram.me as his technical contact ([YC profile](https://www.ycombinator.com/companies/cloudfield), via search snippet, [Linux kernel mailing-list archive](https://lore-kernel.gnuweeb.org/linux-pci/20261012194011.48215-1-varsh%40varram.me/), Oct 2026).
  - Twitter/X: No public account found.
  - LinkedIn: No public profile found.
  - GitHub: No public repos found.
- **Co-founder relationship:** No public data on co-founder history.
- **Founder-market fit:** The three distinct active founders on YC’s roster bring AI software engineering, AI research and tool-building experience, and YC lists Jared Friedman as primary partner ([YC profile](https://www.ycombinator.com/companies/cloudfield), via search snippet).

## Key Risks

- **Platform substitution:** OpenAI’s Codex app already runs agents in parallel on isolated worktrees, and its announced Ona acquisition adds customer-cloud infrastructure ([OpenAI Codex app](https://openai.com/index/introducing-the-codex-app/), [OpenAI acquisition announcement](https://openai.com/index/openai-to-acquire-ona/)).
- **Deployment friction:** Self-hosting requires a compatible Linux server and a dedicated data disk, and Cloudfield’s managed option is still in development ([Cloudfield FAQ](https://cloudfield.ai/faq), [Cloudfield website](https://cloudfield.ai/)).
- **Coordination at scale:** [Inferred]: Overlap detection and messaging can surface file conflicts, while dependable resolution across concurrent agents remains unverified by public benchmarks ([Cloudfield website](https://cloudfield.ai/)).
- **Source-code and credential exposure:** Agents can use tools and credentials exposed in their environments and send context to providers, with Cloudfield documenting per-session isolation and project roles as controls ([Cloudfield security guide](https://cloudfield.ai/docs/security), [Cloudfield teams guide](https://cloudfield.ai/docs/teams)).
- **Name ambiguity:** Search results also surface CLOUDFIELD a.s., a Czech cloud consultancy with a separate domain ([CLOUDFIELD a.s.](https://www.cloudfield.cz/en), [YC profile](https://www.ycombinator.com/companies/cloudfield), via search snippet).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | No public data found |
| SAM | No public data found |
| Traction | 19 GitHub stars and 4 forks ([GitHub](https://github.com/3xDevOps/cloudfield), Dec 28, 2026), internal use and 0 open YC jobs ([YC](https://www.ycombinator.com/companies/cloudfield), Dec 2026, via search snippet) |
| Revenue Signal | GPL-3.0 self-hosted runtime, user-paid infrastructure and agent-provider costs, managed workspaces and on-demand compute announced without pricing ([Cloudfield FAQ](https://cloudfield.ai/faq), [Cloudfield website](https://cloudfield.ai/)) |
| Founders | Hugo Huang (Co-Founder), Infera AI engineering ([YC](https://www.ycombinator.com/companies/cloudfield), via search snippet). Artemii Remizov (Co-Founder), Stanford and UW Math AI Lab ([YC](https://www.ycombinator.com/companies/cloudfield), via search snippet). Varsh Satti (Co-Founder), internet-safety tool creator and Linux kernel testing contributor ([YC](https://www.ycombinator.com/companies/cloudfield), via search snippet, [Linux kernel archive](https://lore-kernel.gnuweeb.org/linux-pci/20261012194011.48215-1-varsh%40varram.me/)) |
| Competitors | Daytona ($91M raised, $100M annualized run rate, programmable sandboxes, [Daytona funding](https://www.daytona.io/dotfiles/daytona-raises-60m-series-b-to-build-the-agent-cloud), [Daytona revenue](https://www.daytona.io/dotfiles/1m-to-100m-run-rate-in-4-quarters)), E2B (over $37M raised, $120M estimated annualized revenue, sandbox SDK, [Insight Partners](https://jobs.insightpartners.com/companies/e2b/jobs/91751981-community-events-marketing-manager), [Sacra](https://sacra.com/c/e2b/)), Ona ($41M raised, revenue unknown, bundled agents and cloud environments, [Seedtable](https://seedtable.com/companies/gitpod/funding-rounds), via search snippet, [Ona](https://ona.com/stories/gitpod-is-now-ona)), Factory (over $400M raised, $100M estimated annualized revenue, proprietary Droids, [Factory](https://factory.com/news/5-billion-valuation), [Sacra](https://sacra.com/c/factory/)) |
| Moat Signals | No public data found |
| Risk Factors | Native platform overlap ([OpenAI](https://openai.com/index/openai-to-acquire-ona/)), Linux hosting requirements ([Cloudfield FAQ](https://cloudfield.ai/faq)), provider access to agent context ([Cloudfield security guide](https://cloudfield.ai/docs/security)) |
| Founder Reach | Hugo Huang — 192 LinkedIn followers ([LinkedIn](https://www.linkedin.com/in/hugohfy), via search snippet), 19 stars on pinned Cloudfield repo ([GitHub](https://github.com/ilovecrayons), Dec 2026). Artemii Remizov — 371 LinkedIn followers ([LinkedIn](https://www.linkedin.com/in/artemiiremizov), via search snippet), 27 stars on coauthored TheoremSearch project ([GitHub](https://github.com/uw-math-ai/TheoremSearch), Dec 2026). Varsh Satti — No public data found |
| Distribution Signals | Public Linux quickstart and GitHub release downloads, including the Android APK ([Cloudfield quickstart](https://cloudfield.ai/docs/quickstart), [GitHub release](https://github.com/3xDevOps/cloudfield/releases/tag/v0.13.0), Dec 2026) |
| Emails | hugo@cloudfield.ai — Hugo Huang, security reports ([Cloudfield GitHub docs](https://github.com/3xDevOps/cloudfield/blob/main/docs/failure-handling.md), via search snippet), team@cloudfield.ai — shared support ([Cloudfield GitHub README](https://github.com/3xDevOps/cloudfield)), team@onaether.dev — legacy edge privacy requests ([Cloudfield app privacy policy](https://cloudfield.ai/docs/privacy)) |
