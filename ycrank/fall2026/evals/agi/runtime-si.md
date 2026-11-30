# Runtime -- AGI Evaluation

**Action:** Watch  
**Evidence confidence:** Low

### Company case

Runtime has a plausible industry-enabled path in short runs of robotic manipulation where tasks or layouts change frequently. Runtime says the existing workflow requires engineers or operators to collect demonstrations or teleoperate robots when conditions change. Its software searches for actions in simulation, executes a selected policy on hardware, and updates the simulation from physical observations. Runtime reports that success on unseen layouts rose from under 20% to over 80% as it increased the number of simulated attempts from 16 to 128. The result supports the adaptation mechanism in a company-run experiment. (The Idea, Defensibility)

The seed-stage assumption is that some short runs are skipped because they generate too few successful picks to justify the setup labor. Simulation search could make those runs viable if the labor savings exceed the cost of simulation, calibration, and recovery from failed picks. Even with comparable models, a buyer would still need software that calibrates to its robot and reliably executes on hardware. Runtime’s synchronization approach is an early source of operating know-how, with buyer preference and pricing power still untested. The building-blocks path scores zero because the memo identifies no scarce input that limits AI deployment and that Runtime can supply. (The Idea, Defensibility, Key Risks)

The founders’ robotics backgrounds and a separate company-run trial that completed 10 of 10 physical manipulation tasks in 17 minutes support prototype execution. The memo records an early-access announcement and supplies no current buyer trial, paid deployment, or unit-cost data. Whether Runtime can make a previously uneconomic run viable is the gap that drives Watch and keeps evidence confidence low. (Founders & Team, Market & Traction, The Idea, Key Facts)

### Countercase

Runtime could end up making existing robot deployments somewhat easier to reconfigure. Generalist’s demonstration-based adaptation gives buyers another way to reduce setup work, and Isaac Lab makes parallel simulation available to competing teams. If real-world conditions invalidate plans often enough, recalibration and operator recoveries could eat up the labor savings. The company-run trials leave that possibility open, and the memo identifies live-operation latency as unfinished at launch. The technical evidence supports keeping the path open, while the lack of a customer result at a known economic threshold keeps the action at Watch. (The Idea, Defensibility, Key Risks)

### Dimension Scores

| Criterion | Score |
|-----------|-------|
| Building blocks of superintelligence | 0/50 |
| Industry enabled by superintelligence | 10/50 |
| Durable value capture | 6/20 |
| Customer demand | 4/15 |
| Team and execution | 6/10 |
| Scale economics | 2/5 |

**Total Score: 28/150** (Pass)

### Decisive diligence question

Can Runtime make a short manipulation run viable that a customer previously skipped because setup took too much labor? A customer-run trial on that workload should compare fully loaded cost per successful pick against its demonstration or teleoperation baseline, including setup, simulation, downtime, and recoveries. A result that meets the buyer’s cost and throughput thresholds and leads to a paid repeat run would move the action to Reach out. A representative trial showing that setup and recovery costs erase the savings would move it to Pass for this case.
