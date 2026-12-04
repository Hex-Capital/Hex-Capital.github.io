# Lucebox

> Self-improving inference workstation

| Field | Value |
|-------|-------|
| Website | https://www.lucebox.com/ |
| YC Page | https://www.ycombinator.com/companies/lucebox |
| Batch | Winter 2027 |
| Industry | Consumer / Consumer -> Consumer Electronics |
| Team Size | 2 |
| Founder Count | 2 |
| Location | Milan, Lombardy, Italy |
| Tags | Hardware, Open Source |
| YC Partner | Jon Xu |
| Emails | davide@cifarelli.tech (Davide Cifarelli, [founder website](https://davide221.github.io/)), support@lucebox.com (orders, support and privacy, [Lucebox](https://www.lucebox.com/privacy)) |

## The Idea

- **Problem:** Developers running coding agents through hosted APIs face metered usage and send prompts and files off-device, a constraint for teams that need to keep source code on their own network ([Lucebox About](https://www.lucebox.com/about), [Lucebox Business](https://www.lucebox.com/business)).
- **Approach:** The Zero 495’s preinstalled engine runs frequently used model layers on a discrete Radeon GPU and less-used experts in Ryzen unified memory, exposing a local endpoint for Claude Code, Codex and OpenCode ([Lucebox architecture](https://www.lucebox.com/blog/deepseek-v41-lucebox-memory-hierarchy), [YC](https://www.ycombinator.com/companies/lucebox)).
- **Differentiation:** Lucebox pairs integrated and discrete AMD GPUs with its own preconfigured engine, while NVIDIA DGX Spark uses a Grace Blackwell chip and NVIDIA’s software stack, and the standard Framework Desktop uses integrated AMD graphics in a modular chassis ([Lucebox](https://www.lucebox.com/), [NVIDIA](https://www.nvidia.com/en-us/products/workstations/dgx-spark/), [Framework](https://frame.work/desktop/)).
- **Business Model:** Developer hardware starts at $5,999 in the US and €6,749 in the EU for 128 GB of memory and 2 TB of storage, the engine is free under Apache 2.0, and Business deployments are quoted per fleet ([Lucebox pricing](https://www.lucebox.com/), [Lucebox Shop](https://shop.lucebox.com/), [Lucebox Business](https://www.lucebox.com/business), [GitHub](https://github.com/Luce-Org/lucebox)).
- **TAM/SAM:** No public TAM/SAM data found for this specific segment.
- **GTM / Distribution:** Lucebox distributes its engine on GitHub and model builds on Hugging Face, takes hardware orders online, and books sales calls for fleet installation, model tuning and support ([GitHub](https://github.com/Luce-Org/lucebox), [Hugging Face](https://huggingface.co/Lucebox), [Lucebox Shop](https://shop.lucebox.com/), [Lucebox Business](https://www.lucebox.com/business)).

## Defensibility

- **Moat today:** The engine’s hardware-specific kernels, speculative decoding and placement of model layers across two AMD chips document an implementation lead on the configurations Lucebox has benchmarked ([GitHub](https://github.com/Luce-Org/lucebox), [Lucebox benchmarks, Sep–Oct 2026](https://www.lucebox.com/blog/deepseek-v41-lucebox-memory-hierarchy)).
- **Future moat:** [Inferred]: Editable knowledge learned from sessions and repositories could create switching costs if it improves recurring work, while Lucebox’s published evidence centers on its own benchmarks ([Lucebox Platform](https://www.lucebox.com/platform)).
- **Market structure:** No structural barrier identified at this stage.
- **Commoditization risk:** Other workstation vendors can build on the Apache 2.0 engine, and Lucebox has run its engine on NVIDIA DGX Spark hardware ([GitHub](https://github.com/Luce-Org/lucebox), [Lucebox DGX Spark benchmark, Aug 2026](https://www.lucebox.com/blog/ling3-flash-dgx-spark)).

## Market & Traction

- **Traction signals:**
  - Zero 495 orders opened October 2, 2026, with deliveries estimated for January 2027 ([The Local Intelligence Digest, Oct 2026](https://localintelligence.ai/digest/), [Lucebox shipping policy](https://shop.lucebox.com/policies/shipping-policy)).
  - Prior Ryzen AI MAX+ 395 workstation’s third batch sold out in September, and Puppo announced that 395 units were shipping on November 18 ([VideoCardz, Sep 2026](https://videocardz.com/newz/lucebox-opens-direct-orders-for-5999-ryzen-ai-max-395-and-radeon-r9700-workstation), [Puppo on X via mirror, Nov 2026](https://www.teapawt.net/pupposandro/status/2123089850840818034)).
  - Customer testimonial: Ivan Fioravanti reported Blender rendering at 11.7 seconds per frame on the prior 395 workstation, 1.4× faster than using its discrete GPU alone ([Fioravanti on X via mirror, Nov 2026](https://xitter.gq/ivanfioravanti/status/2121946819320258644)).
  - 3.0K GitHub stars for the inference engine and 70+ contributors reported by Lucebox ([GitHub](https://github.com/Luce-Org/lucebox), [Lucebox About](https://www.lucebox.com/about), Dec 2026).
  - 200,000+ model downloads reported on the About page and 143.5K Hugging Face downloads displayed on the homepage ([Lucebox About](https://www.lucebox.com/about), [Lucebox homepage](https://www.lucebox.com/), Dec 2026).
  - 1,312 Discord members, approximately 2K followers on X at @luceboxai, and 271 LinkedIn followers ([GroupFinds, Nov 9, 2026](https://www.groupfinds.com/discord/lucebox), [X via mirror, Nov 2026](https://www.teapawt.net/luceboxai), [LinkedIn, Dec 2026](https://www.linkedin.com/company/lucebox)).
  - 1 open Founding AI Researcher role in Milan ([YC Jobs, Dec 2026](https://www.ycombinator.com/companies/lucebox/jobs/FX4wQcU-founding-ai-researcher)).
  - Geometric contributed a DeepSeek model quantization for Lucebox ([Lucebox engineering blog, Sep 2026](https://www.lucebox.com/blog/deepseek-v41-lucebox-memory-hierarchy)).
- **Competitors:**
  - NVIDIA DGX Spark (public company, $215.9B FY2026 corporate revenue): Grace Blackwell hardware with NVIDIA’s preinstalled AI stack ([NVIDIA DGX Spark](https://www.nvidia.com/en-us/products/workstations/dgx-spark/), [NVIDIA FY2026 results](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Fourth-Quarter-and-Fiscal-2026/default.aspx)).
  - Framework Desktop (approximately $45M raised, revenue unknown): modular AMD desktop with integrated graphics in the stock configuration, backed by a $17M Series A-1 led by Spark Capital in April 2024 ([Framework Desktop](https://frame.work/desktop/), [Framework funding announcement](https://frame.work/blog/frameworks-series-a-1-and-community-participation), [Dealroom](https://app.dealroom.co/news/note/framework-rebuilding-consumer-electronics-for-longevity)).
  - tiny corp tinybox ($5.1M raised in May 2023, lead undisclosed, revenue unknown): configurable multi-GPU deep-learning workstation built around tinygrad ([tiny corp](https://tinygrad.org/), [George Hotz funding announcement](https://geohot.github.io/blog/jekyll/update/2023/05/24/the-tiny-corp-raised-5M.html)).
- **Why now:** [Inferred]: AMD’s 2026 Gorgon Halo release raised unified memory from 128 GB to 192 GB, letting the higher-memory Zero 495 keep DeepSeek V4.1 Flash’s model experts in memory without reading them from SSD during inference ([AMD, Jul 2026](https://newsroom.amd.com/documents/2026/07/2a710b7d-c107-4639-8855-fa9366f83967.pdf#page=96), [Lucebox benchmark](https://www.lucebox.com/blog/deepseek-v41-lucebox-memory-hierarchy)).

## Founders & Team

- **Alessandro Puppo (Founder/CEO):**
  - Background: University of Genoa and Bocconi alumnus, former Notion startup-program manager, and co-founder of Green Games, Safurai and Cua, which builds cloud desktops for AI agents ([YC founder profile](https://www.ycombinator.com/founders/alessandro-puppo), [YC Cua](https://www.ycombinator.com/companies/cua), [FounderTrace](https://foundertrace.com/companies/lucebox/)). Direct business email: No public data found.
  - Twitter/X: @pupposandro, approximately 6.4K followers ([YC](https://www.ycombinator.com/founders/alessandro-puppo), [X via mirror, Nov 2026](https://www.xitter.cf/pupposandro)).
  - LinkedIn: “Lucebox (YC W27),” 14,430 followers ([LinkedIn, Nov 2026, via search snippet](https://it.linkedin.com/in/alessandro-puppo/it)).
  - GitHub: No public repos found.
- **Davide Cifarelli (Founder):**
  - Background: Computer engineering at the University of Genoa, with Technical University of Munich and Bocconi affiliations, prior work at Elementar, and co-founder experience at Safurai and founder experience at Klara Labs ([YC founder profile](https://www.ycombinator.com/founders/davide-cifarelli), [founder website](https://davide221.github.io/)). Business email: davide@cifarelli.tech ([founder website](https://davide221.github.io/)).
  - Twitter/X: @davideciffa, approximately 1.7K followers ([YC](https://www.ycombinator.com/founders/davide-cifarelli), [X via mirror, Dec 2026](https://www.xitter.cf/davideciffa)).
  - LinkedIn: Headline not retrievable from the profile linked by [YC](https://www.ycombinator.com/founders/davide-cifarelli).
  - GitHub: @davide221, with Lucebox at 3.0K stars and Klarity at 402 stars ([GitHub profile](https://github.com/davide221), [Lucebox](https://github.com/Luce-Org/lucebox), [Klarity](https://github.com/klara-research/klarity), Dec 2026).
- **Co-founder relationship:** YC lists both as active founders, and they previously co-founded Green Games and Safurai ([YC](https://www.ycombinator.com/companies/lucebox), [Bocconi](https://www.unibocconi.it/sites/default/files/02%20Sarfatti%202021%20rid.pdf#page=12), [FounderTrace](https://foundertrace.com/companies/lucebox/)).
- **Founder-market fit:** Puppo’s agent-infrastructure work at Cua and Cifarelli’s inference-engine and model-interpretability work cover parts of the workstation stack, with Y Combinator, Vento Ventures and AngelInvest Ventures listed as backers ([YC Cua](https://www.ycombinator.com/companies/cua), [Cifarelli](https://davide221.github.io/), [Lucebox About](https://www.lucebox.com/about)).

## Key Risks

- **Technical feasibility:** [Inferred]: Lucebox’s published evaluations cover selected models and tasks, leaving open whether learning from everyday sessions consistently improves each user’s work, with editable memory and rules available to correct what the system retains ([Lucebox Platform](https://www.lucebox.com/platform), [LuceLoop evaluation, Nov 2026](https://www.lucebox.com/blog/luceloop)).
- **Benchmark transfer:** Lucebox’s published memory comparison uses a prior 395 build for the 128 GB result and a Zero 495 for the 192 GB result, limiting what buyers can infer about the shipping base configuration ([Lucebox benchmark methodology](https://www.lucebox.com/blog/deepseek-v41-lucebox-memory-hierarchy)).
- **Component concentration:** [Inferred]: The Zero 495 depends on a specific AMD processor and discrete GPU, exposing deliveries to availability of either component, while the engine can also run on other supported hardware ([Lucebox specifications](https://www.lucebox.com/), [GitHub](https://github.com/Luce-Org/lucebox)).
- **Utilization-dependent payback:** Lucebox’s own cost comparison varies with hosted token spend, utilization and upkeep, so its internal CI savings depend on workload assumptions ([Lucebox Business calculator](https://www.lucebox.com/business)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | No public data found |
| SAM | No public data found |
| Traction | 3.0K engine stars ([GitHub](https://github.com/Luce-Org/lucebox), Dec 2026), 200,000+ reported model downloads ([Lucebox About](https://www.lucebox.com/about), Dec 2026), prior 395 third batch sold out ([VideoCardz](https://videocardz.com/newz/lucebox-opens-direct-orders-for-5999-ryzen-ai-max-395-and-radeon-r9700-workstation), Sep 2026) |
| Revenue Signal | Zero 495 Developer from $5,999 US or €6,749 EU, with payment in full at order and Business priced by quote ([Lucebox pricing](https://www.lucebox.com/), [Shop](https://shop.lucebox.com/), [Business](https://www.lucebox.com/business), Dec 2026). Recognized revenue: No public data found. |
| Founders | Alessandro Puppo (Founder/CEO), Cua and Safurai co-founder ([YC](https://www.ycombinator.com/founders/alessandro-puppo), [FounderTrace](https://foundertrace.com/companies/lucebox/)). Davide Cifarelli (Founder), Safurai co-founder and Klara Labs founder ([founder website](https://davide221.github.io/)). |
| Competitors | NVIDIA DGX Spark ($215.9B FY2026 corporate revenue, Grace Blackwell; [NVIDIA product](https://www.nvidia.com/en-us/products/workstations/dgx-spark/), [FY2026 results](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Fourth-Quarter-and-Fiscal-2026/default.aspx)), Framework Desktop (~$45M raised, revenue unknown, modular AMD desktop; [Dealroom](https://app.dealroom.co/news/note/framework-rebuilding-consumer-electronics-for-longevity), [Framework](https://frame.work/desktop/)), tinybox ($5.1M raised, revenue unknown, configurable multi-GPU workstation; [George Hotz](https://geohot.github.io/blog/jekyll/update/2023/05/24/the-tiny-corp-raised-5M.html), [tiny corp](https://tinygrad.org/)). |
| Moat Signals | Hardware-specific kernels, speculative decoding and model placement across AMD GPUs ([Lucebox GitHub](https://github.com/Luce-Org/lucebox)). |
| Risk Factors | Personalization measured on selected tasks ([Lucebox evaluations](https://www.lucebox.com/blog/luceloop)), base configuration benchmarked on prior silicon in the memory comparison ([Lucebox methodology](https://www.lucebox.com/blog/deepseek-v41-lucebox-memory-hierarchy)), AMD component concentration ([Lucebox specifications](https://www.lucebox.com/)). |
| Founder Reach | Puppo: X 6.4K, LinkedIn 14,430 ([X via mirror](https://www.xitter.cf/pupposandro), [LinkedIn via search snippet](https://it.linkedin.com/in/alessandro-puppo/it), Nov 2026). Cifarelli: X 1.7K, Klarity 402 GitHub stars ([X via mirror](https://www.xitter.cf/davideciffa), [Klarity GitHub](https://github.com/klara-research/klarity), Dec 2026). |
| Distribution Signals | 1,312 Discord members ([GroupFinds](https://www.groupfinds.com/discord/lucebox), Nov 2026), approximately 2K X followers ([X via mirror](https://www.teapawt.net/luceboxai), Nov 2026), 271 LinkedIn followers ([LinkedIn](https://www.linkedin.com/company/lucebox), Dec 2026). |
| Emails | davide@cifarelli.tech (Davide Cifarelli, [founder website](https://davide221.github.io/)), support@lucebox.com (orders, support and privacy, [Lucebox](https://www.lucebox.com/privacy)). |
