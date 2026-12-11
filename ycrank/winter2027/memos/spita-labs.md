# SPITA Labs

> Networking for power and data in robots and servers

| Field | Value |
|-------|-------|
| Website | https://www.spitalabs.com |
| YC Page | https://www.ycombinator.com/companies/spita-labs |
| Batch | Winter 2027 ([YC](https://www.ycombinator.com/companies/spita-labs)) |
| Industry | Industrials / Industrials -> Manufacturing and Robotics |
| Team Size | 3 (founder-count minimum) |
| Founder Count | 3 |
| Location |  |
| Tags | Developer Tools, Hardware, Robotics, Aerospace |
| YC Partner | Vivian Midha Shen ([YC](https://www.ycombinator.com/companies/spita-labs)) |
| Emails | founders@spitalabs.com, shared product and careers inbox ([SPITA Labs](https://www.spitalabs.com/careers)); sparcdevsys@gmail.com, organization contact ([GitHub](https://api.github.com/orgs/sparcdevsys-org)) |

## The Idea

- **Problem:** Robotics teams prototype with hand-wired boards and custom PCBs, so changes can require rewiring or a new fabrication run ([YC](https://www.ycombinator.com/companies/spita-labs), [Duke Robotics Club, Feb 2026](https://duke-robotics.com/2026/02/12/new-robot-electrical-design-updates/)).
- **Approach:** SPARC combines a plug-in-card backplane, dedicated slot power rails and H1 FPGA signal routing configured through SPARC OS, with schematic export described as the path to a production board ([SPARC](https://www.spitalabs.com/sparc), [SPARC Routing](https://www.spitalabs.com/routing)).
- **Differentiation:** SPARC changes digital connections between plug-in cards through software, while Jumperless V5 switches connections on a solderless breadboard and Itera reroutes liquid-metal traces in a glass substrate ([SPARC](https://www.spitalabs.com/sparc), [Jumperless V5](https://github.com/Architeuthis-Flux/JumperlessV5), [Tom’s Hardware, May 2026](https://www.tomshardware.com/tech-industry/prototype-of-the-worlds-first-fluid-circuit-board-can-be-physically-rewired-in-less-than-a-minute-startup-claims-could-make-hardware-iteration-1000-times-faster-than-traditional-pcb)).
- **Business Model:** SPITA offers pricing by follow-up to waitlist registrants and publishes no price or billing structure on the SPARC page ([SPARC](https://www.spitalabs.com/sparc)).
- **TAM/SAM:** No public TAM/SAM data found for this specific segment.
- **GTM / Distribution:** SPITA lists San Francisco as its headquarters and recruits robotics teams through a product waitlist, with server racks on its roadmap, while an earlier company profile positioned SPARC for aerospace and defense ([current LinkedIn](https://www.linkedin.com/company/spita), [SPARC](https://www.spitalabs.com/sparc), [earlier LinkedIn, via search snippet](https://www.linkedin.com/company/spitalabs)).

## Defensibility

- **Moat today:** SPARC OS imports card pin definitions from KiCad netlists and checks for shorts, output conflicts and protocol mismatches before applying routes ([SPARC OS](https://www.spitalabs.com/sparc-os)).
- **Future moat:** [Inferred]: A library of compatible cards and validated pin definitions could encourage reuse across projects, with public evidence currently limited to the initial cards and support for customer-designed cards ([SPARC Cards](https://www.spitalabs.com/cards)).
- **Market structure:** No structural barrier identified at this stage.
- **Commoditization risk:** Jumperless V5 publishes a software-controlled switching design, giving other developers a reference for programmable connections in bench prototypes ([Jumperless V5 GitHub](https://github.com/Architeuthis-Flux/JumperlessV5)).

## Market & Traction

- **Traction signals:**
  - YC Winter 2027 backing ([YC](https://www.ycombinator.com/companies/spita-labs), [SPITA Labs](https://www.spitalabs.com/)).
  - Public YC profile went live November 15, 2026 ([FinnaFund timeline](https://finnafund.com/companies/spita-labs/timeline), [Mantis](https://mantisai.in/new-products/y-combinator)).
  - Company profile and product coverage ([FinnaFund, Nov 2026, via search snippet](https://finnafund.com/companies/spita-labs)).
  - 19 company LinkedIn followers ([LinkedIn, Dec 2026](https://www.linkedin.com/company/spita)).
  - 3 public company repositories and 1 organization follower ([GitHub, Dec 2026](https://api.github.com/orgs/sparcdevsys-org)).
  - 0 postings on YC Jobs, with general inquiries invited on the company careers page ([YC Jobs, Dec 2026](https://www.ycombinator.com/companies/spita-labs/jobs), [SPITA Careers](https://www.spitalabs.com/careers)).
  - January 1, 2027 availability announced for SPARC, H1 and SPARC OS, with four starter cards listed in stock ([SPITA Labs, Dec 2026](https://www.spitalabs.com/), [SPARC Cards](https://www.spitalabs.com/cards)).
- **Competitors:**
  - **Itera** ($12M raised, revenue unknown): Reconfigures liquid-metal PCB traces as a prototyping service, with a $12M seed announced May 2026 and Upfront Ventures, Costanoa Ventures and Colle Capital listed as leads ([Itera announcement](https://www.financialcontent.com/article/bizwire-2026-5-27-itera-exits-stealth-with-12m-to-bring-real-time-prototyping-to-electronics), [RingNine](https://ringnine.com/companies/itera/)).
  - **Architeuthis Flux / Jumperless V5** ($197,908 crowdfunded, revenue unknown): Uses analog switches to make software-defined connections on a breadboard, with its campaign funded in November 2024 ([Crowd Supply, via search snippet](https://www.crowdsupply.com/architeuthis-flux/jumperless-v5), [Jumperless V5 GitHub](https://github.com/Architeuthis-Flux/JumperlessV5)).
  - **MIKROE** (funding undisclosed, RSD 623.1M in 2025 company revenue): Offers interchangeable peripheral cards through a standard mikroBUS pinout ([CompanyWall](https://www.companywall.rs/firma/mikroe-doo-beograd/MMrOGzcq), [Tabularis](https://tabularis.eu/rs/en/company/20490918-mikroelektronika-doo-beograd-zemun), [MIKROE](https://www.mikroe.com/about)).
  - **Flux** ($49M tracked by Seedtable, revenue unknown): Automates custom PCB design in the browser and announced an 8VC-led $27M Series B in February 2026 ([Seedtable](https://seedtable.com/companies/flux), [Flux announcement](https://www.globenewswire.com/news-release/2026/02/27/3246498/0/en/Flux-the-AI-hardware-engineer-announces-37M-in-new-investment.html)).
  - [Inferred]: Direct overlap is limited because these alternatives address separate parts of SPARC’s workflow, including circuit prototyping, peripheral integration and PCB design ([SPARC](https://www.spitalabs.com/sparc), [Itera](https://www.itera.co/), [MIKROE](https://www.mikroe.com/about), [Flux](https://www.flux.ai/)).
- **Why now:** [Inferred]: NVIDIA’s January 2026 release of Jetson T4000 gives robotics teams a new onboard compute option to integrate with sensing and control hardware, creating a reason to revisit prototype interconnects ([NVIDIA, Jan 2026](https://nvidianews.nvidia.com/news/nvidia-releases-new-physical-ai-models-as-global-partners-unveil-next-generation-robots), [Texas Instruments, Mar 2026](https://www.ti.com/about-ti/newsroom/news-releases/2026/2026-03-05-ti-accelerates-the-next-generation-of-physical-ai-with-nvidia.html)).

## Founders & Team

- **Robin Liu (CEO):** Direct business email — No public data found
  - Background: Studied electrical and aerospace engineering at Georgia Tech, worked on AI inference hardware at Etched, and reported hardware internships at NVIDIA and Apple ([YC founder profile](https://www.ycombinator.com/founders/cheng-liu), [LinkedIn, via search snippet](https://www.linkedin.com/in/liurobinn)).
  - Twitter/X: No public account found
  - LinkedIn: 935 followers in the cached profile, with “Self employed” displayed as the affiliation ([LinkedIn, 2026, via search snippet](https://www.linkedin.com/in/liurobinn)).
  - GitHub: No public repos found
- **Mohammed Abdeen (CTO):** Direct business email — No public data found
  - Background: Studied aerospace and electrical engineering at Georgia Tech, worked on schematics, board layout and EMI simulations as an Apple iPhone hardware intern, and lists Georgia Tech’s Aerospace Systems Design Laboratory and Ramblin’ Rocket Club ([YC founder profile](https://www.ycombinator.com/founders/mohammed-abdeen)).
  - Twitter/X: No public account found
  - LinkedIn: YC links his profile, with headline and follower count unavailable ([YC founder profile](https://www.ycombinator.com/founders/mohammed-abdeen)).
  - GitHub: No public repos found
- **Andrew Cheng (COO):** Direct business email — No public data found
  - Background: Attended the University of Minnesota, founded consumer startup Scentola, worked in treasury foreign exchange, and lists Tranglo and the Parliament of Malaysia among prior affiliations ([YC founder profile](https://www.ycombinator.com/founders/andrew-cheng), [Scentola LinkedIn](https://www.linkedin.com/company/scentola)).
  - Twitter/X: No public account found
  - LinkedIn: YC links his profile, with headline and follower count unavailable ([YC founder profile](https://www.ycombinator.com/founders/andrew-cheng)).
  - GitHub: No public repos found
- **Co-founder relationship:** Liu and Abdeen both attended Georgia Tech and worked at Apple, while Liu and Cheng both list The International School of Minnesota ([Liu’s YC profile](https://www.ycombinator.com/founders/cheng-liu), [Abdeen’s YC profile](https://www.ycombinator.com/founders/mohammed-abdeen), [Cheng’s YC profile](https://www.ycombinator.com/founders/andrew-cheng)).
- **Founder-market fit:** YC’s current Active Founders roster lists three distinct people, with Liu’s data-center hardware work and Abdeen’s board design and EMI experience relevant to SPARC’s interconnect design, and Cheng bringing prior startup operations ([YC](https://www.ycombinator.com/companies/spita-labs)).

## Key Risks

- **Power switching:** The launch cards route data, while the socket cards that would switch a pin between power and data remain in development and the current backplane supplies dedicated power rails ([SPARC](https://www.spitalabs.com/sparc)).
- **Electrical qualification:** SPITA’s December 8, 2026 tests reached 400 Mb/s over one hop and 200 Mb/s over three hops, with the 1 Gb/s LVDS figure still a design target and the published tests limited in duration and scope ([SPARC Routing](https://www.spitalabs.com/routing)).
- **Production conversion:** [Inferred]: Teams may stop buying SPARC hardware after prototyping if they follow SPITA’s stated workflow of exporting the schematic and building a custom production PCB ([SPARC](https://www.spitalabs.com/sparc)).
- **Reference-design substitution:** [Inferred]: Robot developers using supported components may choose NXP’s validated subsystem designs and modular SDK to shorten integration without adding a programmable backplane ([NXP, Nov 2026](https://www.nxp.com/company/about-nxp/newsroom/NW-NXP-UNVEILS-ROBOTICS-PHYSICAL-AI)).
- **Product-name ambiguity:** [Inferred]: The shared SPARC name can create search and buyer confusion in servers because Oracle markets a separate SPARC server line ([SPITA Labs](https://www.spitalabs.com/sparc), [Oracle](https://www.oracle.com/servers/sparc/)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | No public data found |
| SAM | No public data found |
| Traction | Winter 2027 backing ([YC](https://www.ycombinator.com/companies/spita-labs)), November 15, 2026 directory debut ([FinnaFund](https://finnafund.com/companies/spita-labs/timeline)), November 2026 profile coverage ([FinnaFund, via search snippet](https://finnafund.com/companies/spita-labs)), January 1, 2027 planned availability and four starter cards listed in stock ([SPITA Labs](https://www.spitalabs.com/sparc)), 19 LinkedIn followers ([LinkedIn, Dec 2026](https://www.linkedin.com/company/spita)), 3 public repos and 1 organization follower ([GitHub, Dec 2026](https://api.github.com/orgs/sparcdevsys-org)), 0 YC job postings ([YC Jobs, Dec 2026](https://www.ycombinator.com/companies/spita-labs/jobs)) |
| Revenue Signal | No public data found |
| Founders | Robin Liu (CEO), Etched and NVIDIA hardware; Mohammed Abdeen (CTO), Apple iPhone hardware and Georgia Tech; Andrew Cheng (COO), Scentola founder and treasury FX ([YC](https://www.ycombinator.com/companies/spita-labs)) |
| Competitors | Itera ($12M raised, revenue unknown, liquid-metal PCB routing; [Itera announcement](https://www.financialcontent.com/article/bizwire-2026-5-27-itera-exits-stealth-with-12m-to-bring-real-time-prototyping-to-electronics)), Jumperless V5 ($197,908 crowdfunded, revenue unknown, programmable breadboard; [Crowd Supply, via search snippet](https://www.crowdsupply.com/architeuthis-flux/jumperless-v5)), MIKROE (funding undisclosed, RSD 623.1M 2025 revenue, standard peripheral socket; [Tabularis](https://tabularis.eu/rs/en/company/20490918-mikroelektronika-doo-beograd-zemun), [MIKROE](https://www.mikroe.com/about)), Flux ($49M tracked, revenue unknown, browser PCB design; [Seedtable](https://seedtable.com/companies/flux)) |
| Moat Signals | KiCad netlist import and pre-apply electrical checks ([SPARC OS](https://www.spitalabs.com/sparc-os)) |
| Risk Factors | Power/data switching still in development, limited H1 qualification, production workflow ends in a custom PCB ([SPARC](https://www.spitalabs.com/sparc), [SPARC Routing](https://www.spitalabs.com/routing)) |
| Founder Reach | Robin Liu, 935 LinkedIn followers ([LinkedIn, 2026, via search snippet](https://www.linkedin.com/in/liurobinn)) |
| Distribution Signals | Product waitlist with pricing follow-up ([SPARC](https://www.spitalabs.com/sparc)), 19 company LinkedIn followers ([LinkedIn, Dec 2026](https://www.linkedin.com/company/spita)) |
| Emails | founders@spitalabs.com, shared product and careers inbox ([SPITA Labs](https://www.spitalabs.com/careers)); sparcdevsys@gmail.com, organization contact ([GitHub](https://api.github.com/orgs/sparcdevsys-org)) |
