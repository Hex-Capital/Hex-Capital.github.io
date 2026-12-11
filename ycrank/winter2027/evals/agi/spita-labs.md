# SPITA Labs -- AGI Evaluation

**Action:** Pass  
**Evidence confidence:** Medium

### Company case

SPARC addresses a documented robotics prototyping problem. Teams use hand-wired boards and custom PCBs, so design changes can require rewiring or another fabrication run. SPITA describes a backplane with plug-in cards, dedicated power rails, and software-configured FPGA signal routing. The **building blocks** path scores zero because the memo establishes general prototyping friction and gives no example of scarce interconnect capacity delaying a specific AI workload. The server-rack roadmap adds no evidence of a rack-level constraint or a qualified design. The **industry enabled** path also scores zero. The proposed savings come from programmable hardware routing, and the memo identifies no AI-driven reduction in cost per successful outcome that would make a previously uneconomic use viable. (The Idea, Market & Traction, Key Risks)

KiCad netlist import and pre-route electrical checks give SPARC a specific workflow advantage. A reusable card library could reinforce it, but that advantage is untested, and the schematic-export workflow gives teams a route to custom production boards. The documented wiring and fabrication workarounds earn modest demand credit. The waitlist and announced availability leave paid adoption open. The founders’ relevant hardware experience and SPITA’s reported bench results of 400 Mb/s over one hop and 200 Mb/s over three hops support execution credit. The limited tests leave customer qualification open, and switchable power and data pins remain in development. The memo gives no pricing or delivery-cost evidence for the next kit sold. (Defensibility, The Idea, Market & Traction, Founders & Team, Key Risks)

### Countercase

New onboard AI compute could increase the number of sensor and control configurations robotics teams need to test. If custom-board respins become the schedule bottleneck for those teams, SPARC could relieve it by letting engineers change digital connections in software. The memo identifies a new onboard compute option and documents the existing rewiring and fabrication workflow. It supplies no buyer evidence that available alternatives are holding up an AI deployment or that SPARC meets the electrical requirements of such a deployment. Neither path clears the outreach gate. (The Idea, Market & Traction, Key Risks)

### Dimension Scores

| Criterion | Score |
|-----------|-------|
| Building blocks of superintelligence | 0/50 |
| Industry enabled by superintelligence | 0/50 |
| Durable value capture | 6/20 |
| Customer demand | 5/15 |
| Team and execution | 6/10 |
| Scale economics | 2/5 |

**Total Score: 19/150** (Strong Pass)

### Decisive diligence question

Can SPARC clear a documented interconnect bottleneck that is delaying a specific AI robotics deployment? A buyer-led trial would need to show that SPARC meets the workload’s electrical requirements and gets the deployment past a schedule constraint the team’s best available alternative cannot clear in time. That result would move the action to **Reach out** to test whether the constraint recurs across comparable deployments.
