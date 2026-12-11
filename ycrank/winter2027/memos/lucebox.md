# Lucebox

> Self-improving inference workstation

| Field | Value |
|-------|-------|
| Website | https://www.lucebox.com/ |
| YC Page | https://www.ycombinator.com/companies/lucebox |
| Batch | Winter 2027 ([YC directory](https://www.ycombinator.com/companies/lucebox)) |
| Industry | Consumer / Consumer -> Consumer Electronics |
| Team Size | 2 ([YC directory](https://www.ycombinator.com/companies/lucebox)) |
| Founder Count | 2 |
| Location | Milan, Lombardy, Italy |
| Tags | Hardware, Open Source |
| YC Partner | Jon Xu ([YC directory](https://www.ycombinator.com/companies/lucebox)) |
| Emails | davide@cifarelli.tech, Davide Cifarelli’s published contact ([founder site](https://davide221.github.io/)); support@lucebox.com, support and order inquiries ([Lucebox shop](https://shop.lucebox.com/)) |

## The Idea

- **Problem:** Developers running long coding-agent jobs face hosted API bills and rate limits, while a DIY local setup requires selecting hardware and configuring inference software ([Lucebox use cases](https://www.lucebox.com/), [Lucebox comparison](https://www.lucebox.com/compare)).
- **Approach:** The Zero 495 places frequently used model weights on a discrete Radeon GPU and the remaining experts in unified memory, runs both chips together, and exposes local endpoints for Claude Code, Codex, and OpenCode ([Lucebox](https://www.lucebox.com/), [Local Intelligence Digest, Oct 2026](https://localintelligence.ai/digest/)).
- **Differentiation:** Lucebox ships an AMD workstation with a discrete Radeon card and a tuned inference engine, while NVIDIA DGX Spark uses a Grace Blackwell superchip and Framework Desktop offers integrated Radeon graphics with Fedora or a DIY configuration ([Lucebox](https://www.lucebox.com/), [NVIDIA](https://www.nvidia.com/en-us/products/workstations/dgx-spark/), [Framework](https://frame.work/desktop)).
- **Business Model:** One-time Zero 495 purchases start at $5,999 in the US, €6,749 in the EU, and £5,499 in the UK, with paid hardware options, a free open-source engine, and quote-based Business installation and support ([Lucebox pricing](https://www.lucebox.com/#faq), [Lucebox Business](https://www.lucebox.com/business)).
- **TAM/SAM:** No public TAM/SAM data found for this specific segment.
- **GTM / Distribution:** Lucebox distributes its engine on GitHub and tuned models on Hugging Face, sells developer units through its online shop, and takes fleet orders through sales calls ([GitHub](https://github.com/Luce-Org/lucebox), [Hugging Face](https://huggingface.co/Lucebox), [Lucebox shop](https://shop.lucebox.com/)).

## Defensibility

- **Moat today:** The engine’s custom kernels and model placement across discrete and integrated GPUs represent engineering work documented in an Apache-2.0 repository, with 75+ contributors reported by Lucebox ([GitHub](https://github.com/Luce-Org/lucebox), [Lucebox About, Dec 2026](https://www.lucebox.com/about)).
- **Future moat:** [Inferred]: A local model tuned on a customer’s sessions and repositories could increase switching costs if the accumulated improvements transfer poorly, with public evidence currently consisting of Lucebox’s platform description and benchmarks ([Lucebox Platform](https://www.lucebox.com/platform)).
- **Market structure:** No structural barrier identified at this stage.
- **Commoditization risk:** Framework sells a desktop using the same Ryzen processor, and the Lucebox engine already runs on NVIDIA and AMD hardware, giving other vendors components and software they can reuse ([Framework Desktop](https://frame.work/desktop), [Lucebox engine](https://github.com/Luce-Org/lucebox)).

## Market & Traction

- **Traction signals:**
  - Zero 495 production Batch 4 listed as 73% sold, with shipment scheduled for January 25–29, 2027 and batch capacity undisclosed ([Lucebox shop, Dec 2026](https://shop.lucebox.com/)).
  - Earlier Ryzen 395 workstation Batch 3 reported sold out when direct orders opened ([Notebookcheck, Sep 2026](https://www.notebookcheck.net/Lucebox-AI-workstation-with-AMD-Strix-Halo-and-Radeon-R9700-can-now-be-ordered-directly.1405786.0.html)).
  - Zero 495 orders opened October 2, 2026 ([Local Intelligence Digest, Oct 2026](https://localintelligence.ai/digest/)).
  - 3.1K engine repository stars and 230K+ company-reported model downloads ([GitHub, Dec 2026](https://github.com/Luce-Org/lucebox), [Lucebox About, Dec 2026](https://www.lucebox.com/about)).
  - Profound, Talkdesk, CSIC, and Electric Capital named among organizations that chose Lucebox, with contract values undisclosed ([Lucebox homepage, Dec 2026](https://www.lucebox.com/)).
  - Geometric documented work using its fork of Lucebox’s engine for a quantized model release ([Geometric model card, Nov 2026 snapshot](https://huggingface.co/Geometric-AI/Muse-Glimmer-30B-geoquant-GGUF)).
  - 305 LinkedIn followers, 2K X followers for @luceboxai, and 1,328 Discord members ([LinkedIn, Dec 2026](https://www.linkedin.com/company/lucebox), [Teapawt X mirror, Dec 2026](https://www.teapawt.org/luceboxai), [Disradar, Nov 30, 2026](https://disradar.com/s/lucebox/)).
  - Founding AI Researcher and Founding Inference Engineer openings in Milan ([YC Jobs, Dec 2026](https://www.ycombinator.com/companies/lucebox/jobs/FX4wQcU-founding-ai-researcher), [Lucebox Careers, Dec 2026](https://www.lucebox.com/careers)).
- **Competitors:**
  - **Framework Desktop** ($46M disclosed funding, revenue unknown): modular AMD desktop with integrated graphics and Fedora or DIY options, with a $17M Series A-1 led by Spark Capital in April 2024 ([Startup Fundraising](https://startupfundraising.com/companies/framework), [Framework round announcement](https://frame.work/blog/frameworks-series-a-1-and-community-participation), [Framework Desktop](https://frame.work/desktop)).
  - **Tiny Corp tinybox** ($5.1M disclosed funding, revenue unknown): multi-GPU systems built around tinygrad, with its disclosed round announced in May 2023 and the lead investor undisclosed ([George Hotz](https://geohot.github.io/blog/jekyll/update/2023/05/24/the-tiny-corp-raised-5M.html), [tinybox](https://tinygrad.org/)).
  - **NVIDIA DGX Spark** (public company, product revenue unknown): compact Grace Blackwell system with NVIDIA’s AI software stack, from a parent that reported $215.9B in FY2026 revenue ([NVIDIA DGX Spark](https://www.nvidia.com/en-us/products/workstations/dgx-spark/), [NVIDIA FY2026 results](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Fourth-Quarter-and-Fiscal-2026/default.aspx)).
- **Why now:** [Inferred]: AMD’s 2026 Ryzen AI Max PRO 400 introduction brought up to 192 GB of unified memory to compact systems, making it possible to keep more of a large model in memory on a desktop ([AMD, Jun 2026](https://www.amd.com/en/blogs/2026/amd-powers-next-generation-agent-computers-with-new-ryzen-ai-hal.html)).

## Founders & Team

- **Alessandro Puppo (Founder/CEO):**
  - Background: Attended Bocconi University and the University of Genoa, co-founded Green Games, Safurai, and Cua, and managed Notion’s EMEA startup program ([YC founder profile](https://www.ycombinator.com/founders/alessandro-puppo), [FounderTrace](https://foundertrace.com/founders/alessandro-puppo/)). Direct business email: No public data found.
  - Twitter/X: @pupposandro, 6.5K followers ([YC founder profile](https://www.ycombinator.com/founders/alessandro-puppo), [Teapawt X mirror, Dec 2026](https://www.xitter.cf/pupposandro/reposts)).
  - LinkedIn: “Lucebox (YC W27)” ([LinkedIn, via search snippet](https://it.linkedin.com/in/alessandro-puppo/it)).
  - GitHub: No public repos found.
- **Davide Cifarelli (Founder):**
  - Background: Holds a computer engineering BSc from the University of Genoa, also lists Bocconi and Technical University of Munich, co-founded the Safurai coding assistant, and founded Klara Labs for model interpretability ([YC founder profile](https://www.ycombinator.com/founders/davide-cifarelli), [founder site](https://davide221.github.io/)). Direct contact: davide@cifarelli.tech ([founder site](https://davide221.github.io/)).
  - Twitter/X: @davideciffa, 1.7K followers ([YC founder profile](https://www.ycombinator.com/founders/davide-cifarelli), [Teapawt X mirror, Dec 2026](https://www.xitter.gq/davideciffa)).
  - LinkedIn: Headline not retrievable ([YC-linked profile](https://www.linkedin.com/in/davide-cifarelli)).
  - GitHub: @davide221, with 402 stars on Klara’s `klarity` repository ([GitHub profile](https://github.com/davide221), [repository, Dec 2026](https://github.com/klara-research/klarity)).
- **Co-founder relationship:** Puppo and Cifarelli co-founded Green Games and Safurai ([Bocconi](https://www.unibocconi.it/sites/default/files/02%20Sarfatti%202021%20rid.pdf#page=12), [Safurai paper](https://arxiv.org/abs/2311.03243), [YC founder profiles](https://www.ycombinator.com/companies/lucebox)). YC’s active roster contains two distinct founders, with Cifarelli listed twice, while October coverage also identified Andrea Salvadori as founding designer and Umberto Breglia as founding engineer ([YC directory](https://www.ycombinator.com/companies/lucebox), [Local Intelligence Digest, Oct 2026](https://localintelligence.ai/digest/)).
- **Founder-market fit:** Puppo and Cifarelli co-authored research on tuning a coding model at Safurai, Cifarelli contributes to Lucebox’s inference engine, and the company names YC, Vento Ventures, and AngelInvest Ventures as backers ([Safurai paper](https://arxiv.org/abs/2311.03243), [GitHub](https://github.com/davide221), [Lucebox About](https://www.lucebox.com/about)).

## Key Risks

- **Continual-learning feasibility:** [Inferred]: Updating weights from customer sessions could improve repeated tasks while degrading other tasks, and Lucebox describes testing candidate lessons before writing them into the local model ([Lucebox Platform](https://www.lucebox.com/platform)).
- **Component concentration:** [Inferred]: The Zero 495’s shipping configuration depends on an AMD processor and Radeon GPU, while the engine’s support for NVIDIA hardware gives the software a second platform ([Lucebox hardware](https://www.lucebox.com/), [GitHub](https://github.com/Luce-Org/lucebox)).
- **Order conversion and fulfillment:** [Inferred]: The shop’s sold percentage measures allocation against an undisclosed production batch ahead of scheduled shipment, and buyers can cancel for a full refund within 30 days ([Lucebox shop, Dec 2026](https://shop.lucebox.com/)).
- **Brand attribution:** Cifarelli lists both Lucebox and Luce AI, and Puppo’s TrustMRR profile attributes its published revenue to the Luce AI marketing business ([Cifarelli’s site](https://davide221.github.io/), [TrustMRR](https://trustmrr.com/founder/pupposandro)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | No public data found |
| SAM | No public data found |
| Traction | Zero 495 Batch 4 listed as 73% sold ([Lucebox shop, Dec 2026](https://shop.lucebox.com/)), 3.1K repository stars ([GitHub, Dec 2026](https://github.com/Luce-Org/lucebox)), 230K+ self-reported model downloads ([Lucebox About, Dec 2026](https://www.lucebox.com/about)) |
| Revenue Signal | Zero 495 from $5,999 US, €6,749 EU, or £5,499 UK per machine, with Business priced by quote ([Lucebox pricing, Dec 2026](https://www.lucebox.com/)) |
| Founders | Alessandro Puppo (CEO), former Cua co-founder and Notion startup program manager ([YC](https://www.ycombinator.com/founders/alessandro-puppo), [FounderTrace](https://foundertrace.com/founders/alessandro-puppo/)). Davide Cifarelli (Founder), Safurai co-founder and Klara Labs founder ([founder site](https://davide221.github.io/)). |
| Competitors | Framework Desktop ($46M disclosed, revenue unknown, modular AMD desktop) ([Startup Fundraising](https://startupfundraising.com/companies/framework), [Framework](https://frame.work/desktop)). Tiny Corp ($5.1M disclosed, revenue unknown, multi-GPU tinybox) ([Hotz](https://geohot.github.io/blog/jekyll/update/2023/05/24/the-tiny-corp-raised-5M.html), [tinybox](https://tinygrad.org/)). NVIDIA DGX Spark (public, product revenue unknown, Grace Blackwell) ([NVIDIA](https://www.nvidia.com/en-us/products/workstations/dgx-spark/)). |
| Moat Signals | Custom inference kernels and model partitioning across Radeon and unified memory, 75+ reported engine contributors ([Lucebox](https://www.lucebox.com/), [GitHub](https://github.com/Luce-Org/lucebox)) |
| Risk Factors | Local weight updates from customer sessions ([Lucebox Platform](https://www.lucebox.com/platform)), AMD component concentration ([Lucebox hardware](https://www.lucebox.com/)), scheduled batch fulfillment ([Lucebox shop](https://shop.lucebox.com/)) |
| Founder Reach | Puppo 6.5K X followers ([Teapawt, Dec 2026](https://www.xitter.cf/pupposandro/reposts)). Cifarelli 1.7K X followers and 402 `klarity` stars ([Teapawt, Dec 2026](https://www.xitter.gq/davideciffa), [GitHub, Dec 2026](https://github.com/klara-research/klarity)). |
| Distribution Signals | 305 LinkedIn followers, 2K X followers, and 1,328 Discord members ([LinkedIn, Dec 2026](https://www.linkedin.com/company/lucebox), [Teapawt, Dec 2026](https://www.teapawt.org/luceboxai), [Disradar, Nov 2026](https://disradar.com/s/lucebox/)) |
| Emails | davide@cifarelli.tech, founder contact ([Cifarelli’s site](https://davide221.github.io/)), support@lucebox.com, support and orders ([Lucebox shop](https://shop.lucebox.com/)) |
