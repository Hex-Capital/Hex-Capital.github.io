# Hexera -- AGI Evaluation

**Action:** Pass  
**Evidence confidence:** Medium

### Company case

Hexera automates CAD preparation and meshing for aerospace and automotive simulation teams. The memo identifies no AI workload that depends on a scarce input Hexera supplies, so the building-blocks path scores zero. For the industry-enabled path, Hexera says manual preprocessing can take weeks and describes a system that interprets simulation intent, runs existing meshing engines, and retries failed quality checks. The memo gives no example of a buyer or simulation use that became economically viable through that automation, so this path also scores zero. Both zeros trigger Pass. (*The Idea*, *Key Risks*)

Hexera’s strongest commercial case is standalone preprocessing for teams that want to keep their existing solvers. Public meshing engines and SimScale’s bundled CAD-to-solver workflow give buyers credible substitutes and limit Hexera’s ability to defend pricing. The model and dataset releases demonstrate execution, but the memo supplies no representative industrial deployment or solver-level validation. Downloads show interest in the open-source releases, while signup credits show product access. The memo provides no buyer trial, paid commitment, or delivery cost per accepted mesh. The releases and documented alternatives support medium confidence in the product and competitive assessment, with substantial uncertainty about customer outcomes. (*The Idea*, *Defensibility*, *Market & Traction*, *Key Risks*)

### Countercase

If manual setup causes engineers to skip lower-priority design variants, automating setup and repair could make routine simulation of those variants affordable. Even with comparable models, a team could still value a product that reliably turns its CAD into meshes accepted by its existing solver workflow. The memo supports the labor-saving mechanism through Hexera’s described quality checks and retries. It leaves open whether engineers actually skip those runs, how much review and rework Hexera saves, and whether bundled alternatives can deliver the same result. The scenario does not clear the thesis gate. (*The Idea*, *Key Risks*)

### Dimension Scores

| Criterion | Score |
|-----------|-------|
| Building blocks of superintelligence | 0/50 |
| Industry enabled by superintelligence | 0/50 |
| Durable value capture | 4/20 |
| Customer demand | 4/15 |
| Team and execution | 5/10 |
| Scale economics | 2/5 |

**Total Score: 15/150** (Strong Pass)

### Decisive diligence question

Can a paid aerospace or automotive pilot show that Hexera makes a recurring class of previously skipped design-variant simulations affordable? A representative comparison against the buyer’s best available workflow should measure fully loaded cost per solver-validated result, including engineer review, failed attempts, and grid-convergence checks. If the buyer starts running those variants routinely and chooses Hexera over an available bundled option, change the action to Reach out. (*The Idea*, *Key Risks*)
