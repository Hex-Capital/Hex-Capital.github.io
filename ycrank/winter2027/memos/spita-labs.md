# SPITA Labs

> Networking for power and data in robots and servers

| Field | Value |
|-------|-------|
| Website | https://www.spitalabs.com |
| YC Page | https://www.ycombinator.com/companies/spita-labs |
| Batch | Winter 2027 |
| Industry | Industrials / Industrials -> Manufacturing and Robotics |
| Team Size | 0 |
| Founder Count | 3 |
| Location |  |
| Tags | Developer Tools, Hardware, Robotics, Aerospace |
| YC Partner | Vivian Midha Shen |
| Emails | sparcdevsys@gmail.com (SPARC inquiries, [Legit.Show](https://legit.show/s/spitalabs-com), Nov 2026 via search snippet) |

## The Idea

- **Problem:** Robotics teams wire custom PCBs together by hand, and changing the hardware design can require rewiring and waiting for a new board ([Y Combinator](https://www.ycombinator.com/companies/spita-labs)).
- **Approach:** SPARC uses a backplane with plug-in cards, software-configurable power and data pin assignments, and schematic export for production ([Y Combinator](https://www.ycombinator.com/companies/spita-labs)).
- **Differentiation:** SPARC combines a configurable card backplane with schematic export, while Jumperless V5 routes connections on a breadboard, MIKROE Click uses a fixed socket pinout, Circuit Mind automates board design in software, and Molex MiniMix combines power and signals in a wire-to-board connector ([Y Combinator](https://www.ycombinator.com/companies/spita-labs), [Architeuthis Flux](https://shop.jumperless.org/products/jumperless-v5-rev-7), [MIKROE](https://www.mikroe.com/blog/mikrobus-embedded-prototyping), [Circuit Mind](https://www.globenewswire.com/news-release/2026/10/28/3390091/0/en/circuit-mind-announces-25m-in-funding-to-accelerate-the-rise-of-electronic-design-intelligence.html), [Molex](https://www.molex.com/en-us/products/connectors/wire-to-board-connectors/minimix-hybrid-power-and-signal-connector)).
- **Business Model:** [Inferred]: SPITA could sell the backplane and add-on cards separately given their modular design (Website not accessible at time of research, [Y Combinator](https://www.ycombinator.com/companies/spita-labs)).
- **TAM/SAM:** No public TAM/SAM data found for this specific segment.
- **GTM / Distribution:** The company’s LinkedIn profile described aerospace and defense prototyping for SPARC, while its December 2026 YC profile names robotics teams as the first buyers it plans to target and server racks as the next market ([SPITA Labs LinkedIn](https://www.linkedin.com/company/spitalabs), Oct 2026 via search snippet, [Y Combinator](https://www.ycombinator.com/companies/spita-labs), Dec 2026).

## Defensibility

- **Moat today:** Liu and Abdeen reported prototyping power delivery, electromagnetic shielding, and basic high-speed routing for the academic SPARC avionics platform ([AIAA Southeastern Regional Student Conference](https://region2.aiaastudentconference.org/collection/2026/manuscripts/112888.pdf), 2026).
- **Future moat:** [Inferred]: A library of compatible cards and reusable design configurations could make repeat projects easier to start, with adoption still unverified in the public materials ([Y Combinator](https://www.ycombinator.com/companies/spita-labs)).
- **Market structure:** No structural barrier identified at this stage.
- **Commoditization risk:** [Inferred]: Embedded-tool vendors could add configurable routing to existing module ecosystems, with Jumperless already demonstrating software-controlled connections at breadboard scale ([MIKROE](https://www.mikroe.com/blog/mikrobus-embedded-prototyping), [Jumperless documentation](https://docs.jumperless.org/01-getting-started/)).

## Market & Traction

- **Traction signals:**
  - YC directory appearance tracked on November 15, 2026 ([Mantis](https://mantisai.in/new-products/y-combinator)).
  - $500K funding entry dated 2027 in aVenture’s November 2026 profile, with the close date unverified ([aVenture Research](https://aventure.vc/companies/spita-labs-u4egx6w6), Nov 2026).
  - 0 active YC job postings ([YC Jobs](https://www.ycombinator.com/companies/spita-labs/jobs), Dec 2026).
  - Company profile lists 2–10 employees and displays 5 employee profiles, and CB Insights lists San Francisco as headquarters ([SPITA Labs LinkedIn](https://www.linkedin.com/company/spitalabs), Oct 2026 via search snippet, [CB Insights](https://www.cbinsights.com/company/spita-labs), Nov 2026).
- **Competitors:**
  - **Architeuthis Flux / Jumperless V5** ($197,908 crowdfunded, revenue unknown): Software-wired breadboard with integrated bench instruments ([Crowd Supply](https://www.crowdsupply.com/architeuthis-flux/jumperless-v5), via search snippet, [Architeuthis Flux](https://shop.jumperless.org/products/jumperless-v5-rev-7)).
  - **MIKROE** (funding undisclosed, RSD 623.1M in 2025 turnover for its Serbian entity): Plug-in Click modules use standardized power and signal pins ([Hub71](https://explorer.hub71.com/companies/mikroe), [Tabularis](https://tabularis.eu/rs/en/company/20490918-mikroelektronika-doo-beograd-zemun), [MIKROE](https://www.mikroe.com/blog/mikrobus-embedded-prototyping)).
  - **Circuit Mind** ($33.4M raised, including an $18.5M Series A led by Norwest in October 2026, revenue unknown): Software generates and verifies circuit-board designs ([Circuit Mind funding announcement](https://www.globenewswire.com/news-release/2026/10/28/3390091/0/en/circuit-mind-announces-25m-in-funding-to-accelerate-the-rise-of-electronic-design-intelligence.html)).
  - **Molex** (funding undisclosed, current revenue unknown): Koch acquired Molex at approximately $7.2B in equity value in 2013, and its MiniMix connectors combine power and data for robot joints ([Molex acquisition announcement](https://www.molex.com/en-us/news/molex-incorporated-agrees-to-be-acquired-by-koch-industries-inc), [SEC closing filing](https://www.sec.gov/Archives/edgar/data/923338/000110465913088986/a13-25556_28k.htm), [Molex MiniMix](https://www.molex.com/en-us/news/molex-introduces-minimix-hybrid-power-and-signal-connectors), Aug 2026).
  - [Inferred]: The direct set is small because the products found overlap with individual parts of SPARC’s workflow, including physical routing, module integration, and schematic design.
- **Why now:** [Inferred]: The March 2026 NVIDIA, Google, and Microsoft white paper on 800 VDC power distribution gives rack designers a concrete architecture to design around as SPITA targets server racks ([NVIDIA](https://blogs.nvidia.com/blog/800-vdc-power-architecture-ai-factory/), [Y Combinator](https://www.ycombinator.com/companies/spita-labs)).

## Founders & Team

- **Robin Liu (CEO):**
  - Background: Studied electrical and aerospace engineering at Georgia Tech and worked on inference and data-center hardware at Etched and NVIDIA, with prior hardware experience at Apple ([YC founder profile](https://www.ycombinator.com/founders/cheng-liu)).
  - Twitter/X: No public account found.
  - LinkedIn: “Self employed,” 935 followers ([LinkedIn](https://www.linkedin.com/in/liurobinn), via search snippet).
  - GitHub: @liurobinn, `Gimbal_Spoon`, 0 stars ([GitHub](https://github.com/liurobinn/Gimbal_Spoon), Dec 2026).
  - Email: cliu794@gatech.edu (published research correspondence, [AIAA](https://region2.aiaastudentconference.org/collection/2026/manuscripts/112888.pdf), 2026).
- **Mohammed Abdeen (CTO):**
  - Background: Studied aerospace and electrical engineering at Georgia Tech and worked on iPhone schematics, board layout, and electromagnetic-interference simulation at Apple ([YC founder profile](https://www.ycombinator.com/founders/mohammed-abdeen)).
  - Twitter/X: No public account found.
  - LinkedIn: Indexed profile label “Apple,” approximately 2,000 followers ([LinkedIn](https://www.linkedin.com/in/mohammed-abdeen-ae/fr), via search snippet).
  - GitHub: No public repos found.
  - Email: mabdeen3@gatech.edu (published research correspondence, [AIAA](https://region2.aiaastudentconference.org/collection/2026/manuscripts/112888.pdf), 2026).
- **Andrew Cheng (COO):**
  - Background: Attended the University of Minnesota, founded Scentola, and reported nine-figure treasury FX transaction volume across Asia ([YC founder profile](https://www.ycombinator.com/founders/andrew-cheng)).
  - Twitter/X: No public account found.
  - LinkedIn: Headline and follower count not retrievable ([YC-linked profile](https://www.linkedin.com/in/andrew-kang-qi-cheng)).
  - GitHub: No public repos found.
  - Email: No public data found.
- **Co-founder relationship:** Liu and Abdeen studied at Georgia Tech and coauthored the 2026 SPARC avionics paper, and Liu and Cheng both attended the International School of Minnesota ([AIAA](https://region2.aiaastudentconference.org/collection/2026/manuscripts/112888.pdf), [Liu’s YC profile](https://www.ycombinator.com/founders/cheng-liu), [Cheng’s YC profile](https://www.ycombinator.com/founders/andrew-cheng)).
- **Founder-market fit:** YC lists three active founders whose prior work covers server hardware, board design, and cross-border operations, and names Vivian Midha Shen as primary partner ([Y Combinator](https://www.ycombinator.com/companies/spita-labs), Winter 2027).

## Key Risks

- **Technical feasibility:** The academic SPARC paper reports subsystem prototypes, describes the integrated architecture as conceptual, and identifies switch pin count as a routing-density constraint ([AIAA](https://region2.aiaastudentconference.org/collection/2026/manuscripts/112888.pdf), 2026).
- **Production handoff:** [Inferred]: Schematic export can transfer circuit intent, while customer teams still face board layout and validation before manufacturing ([Y Combinator](https://www.ycombinator.com/companies/spita-labs), [MIKROE](https://www.mikroe.com/blog/mikrobus-embedded-prototyping)).
- **Substitution at design-in:** [Inferred]: Robot OEMs whose designs already use fixed pin assignments can address cable complexity with hybrid connectors, narrowing the use case for a programmable backplane ([Molex MiniMix](https://www.molex.com/en-us/products/connectors/wire-to-board-connectors/minimix-hybrid-power-and-signal-connector), [Y Combinator](https://www.ycombinator.com/companies/spita-labs)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | No public data found |
| SAM | No public data found |
| Traction | YC directory appearance ([Mantis](https://mantisai.in/new-products/y-combinator), Nov 15, 2026), $500K funding entry dated 2027 ([aVenture Research](https://aventure.vc/companies/spita-labs-u4egx6w6), Nov 2026), 0 active YC postings ([YC Jobs](https://www.ycombinator.com/companies/spita-labs/jobs), Dec 2026) |
| Revenue Signal | No public data found |
| Founders | Robin Liu (CEO), Etched and NVIDIA hardware. Mohammed Abdeen (CTO), Apple iPhone hardware and Georgia Tech avionics. Andrew Cheng (COO), Scentola and treasury FX ([Y Combinator](https://www.ycombinator.com/companies/spita-labs)) |
| Competitors | Jumperless V5 ($197,908 crowdfunded, revenue unknown, software-wired breadboard, [Crowd Supply](https://www.crowdsupply.com/architeuthis-flux/jumperless-v5) via search snippet), MIKROE (funding undisclosed, RSD 623.1M Serbian entity turnover in 2025, fixed-pin modules, [Hub71](https://explorer.hub71.com/companies/mikroe), [Tabularis](https://tabularis.eu/rs/en/company/20490918-mikroelektronika-doo-beograd-zemun), [MIKROE](https://www.mikroe.com/blog/mikrobus-embedded-prototyping)), Circuit Mind ($33.4M raised, revenue unknown, schematic automation, [Circuit Mind](https://www.globenewswire.com/news-release/2026/10/28/3390091/0/en/circuit-mind-announces-25m-in-funding-to-accelerate-the-rise-of-electronic-design-intelligence.html)), Molex (funding undisclosed, current revenue unknown, hybrid power and signal connectors, [Molex](https://www.molex.com/en-us/products/connectors/wire-to-board-connectors/minimix-hybrid-power-and-signal-connector)) |
| Moat Signals | Academic SPARC subsystem prototypes for power delivery, shielding, and signal routing ([AIAA](https://region2.aiaastudentconference.org/collection/2026/manuscripts/112888.pdf), 2026) |
| Risk Factors | Routing-density limit in academic design ([AIAA](https://region2.aiaastudentconference.org/collection/2026/manuscripts/112888.pdf), 2026), production handoff at schematic export ([Y Combinator](https://www.ycombinator.com/companies/spita-labs)), fixed-pin hybrid connector alternatives ([Molex](https://www.molex.com/en-us/products/connectors/wire-to-board-connectors/minimix-hybrid-power-and-signal-connector)) |
| Founder Reach | Robin Liu, 935 LinkedIn followers ([LinkedIn](https://www.linkedin.com/in/liurobinn), via search snippet) and 0 stars for `Gimbal_Spoon` ([GitHub](https://github.com/liurobinn/Gimbal_Spoon), Dec 2026). Mohammed Abdeen, approximately 2,000 LinkedIn followers ([LinkedIn](https://www.linkedin.com/in/mohammed-abdeen-ae/fr), via search snippet) |
| Distribution Signals | YC directory appearance ([Mantis](https://mantisai.in/new-products/y-combinator), Nov 15, 2026) |
| Emails | sparcdevsys@gmail.com (SPARC inquiries, [Legit.Show](https://legit.show/s/spitalabs-com), Nov 2026 via search snippet) |
