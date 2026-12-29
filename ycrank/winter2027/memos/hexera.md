# Hexera

> Automating your simulation preprocessing workflow

| Field | Value |
|-------|-------|
| Website | https://hexera.ai |
| YC Page | https://www.ycombinator.com/companies/hexera |
| Batch | Winter 2027 |
| Industry | B2B / B2B -> Engineering, Product and Design |
| Team Size | [4](https://www.ycombinator.com/companies/hexera) |
| Founder Count | 1 |
| Location | San Francisco, CA, USA |
| Tags | Hard Tech, Workflow Automation, Aerospace, AI, Automotive |
| YC Partner | [Raphael Schaad](https://www.ycombinator.com/companies/hexera) |
| Emails | pranav.kannepalli@gmail.com (Pranav Kannepalli’s public developer-profile contact, [GitHub](https://github.com/pranavkannepalli)), founders@hexera.ai (shared open-source inquiries, [Hexera on Hugging Face](https://huggingface.co/hexera-org)) |

## The Idea

- **Problem:** Aerospace and automotive simulation engineers manually prepare CAD geometry and generate computational meshes before running solvers, a workflow Hexera says can take weeks ([Hexera](https://hexera.ai/)).
- **Approach:** Hexera interviews engineers about simulation intent, inspects STEP or IGES geometry, selects Gmsh or snappyHexMesh, and retries failed quality checks before exporting a solver-ready mesh and report for OpenFOAM, Ansys, or Abaqus ([Hexera](https://hexera.ai/)).
- **Differentiation:** Hexera focuses on conversational setup and validated mesh export, while Navier AI and SimScale also run the simulation, Voxshell’s ChopMesh handles implicit geometries, and Cadence Pointwise automates grid generation from engineer-specified resolution and quality constraints ([Hexera](https://hexera.ai/), [Navier AI](https://navier.ai/prism), [SimScale](https://www.simscale.com/product/engineering-ai/), [Voxshell](https://www.voxshell.com/resource/cranfield-university-spinout-voxshell-closes-800000-seed-round-led-by-dsw-ventures), [Cadence](https://www.cadence.com/doc/user-manual/create/automatic-surface-mesh/)).
- **Business Model:** New accounts receive signup credits without a payment card ([Hexera Console](https://console.hexera.ai/sign-up)).
- **TAM/SAM:** Growth Market Reports estimates the broader global meshing software market at $1.23B in 2024 with 11.2% projected annual growth in 2025–2033, including applications outside simulation preprocessing ([Growth Market Reports](https://growthmarketreports.com/report/meshing-software-market)).
- **GTM / Distribution:** Hexera offers self-serve console signup, a website waitlist, and downloadable GmshNet models through its open-source initiative ([Hexera Console](https://console.hexera.ai/sign-up), [Hexera contact page](https://hexera.ai/contact.html), [Hugging Face](https://huggingface.co/hexera-org)).

## Defensibility

- **Moat today:** Hexera documents automated mesh quality checks and retries and has released a 192,663-row Gmsh training dataset built from executed and checked scripts ([Hexera](https://hexera.ai/), [GmshNet dataset card](https://huggingface.co/datasets/hexera-org/GmshNet-SFT-193k)).
- [Inferred]: **Future moat:** If Hexera can retain permitted examples of industrial mesh failures and successful repairs, those examples could improve subsequent runs, but whether it collects that feedback is unverified ([Hexera](https://hexera.ai/), [GmshNet dataset card](https://huggingface.co/datasets/hexera-org/GmshNet-SFT-193k)).
- **Market structure:** No structural barrier identified at this stage.
- **Commoditization risk:** Engineering software vendors can build workflows on the same publicly documented meshing engines used by Hexera, and SimScale already exposes CAD preparation and meshing as tools that external agents can call ([Hexera](https://hexera.ai/), [Gmsh](https://gmsh.info/), [OpenFOAM](https://doc.openfoam.com/2306/tools/pre-processing/mesh/generation/snappyhexmesh/), [SimScale](https://www.simscale.com/technology/mcp/)).

## Market & Traction

- **Traction signals:**
  - 7,027 GGUF model downloads, 190 base model downloads, and 93 dataset downloads in the prior month for Hexera’s open-source initiative ([Hugging Face GGUF](https://huggingface.co/hexera-org/GmshNet-8B-v0.1-GGUF), [base model](https://huggingface.co/hexera-org/GmshNet-8B-v0.1), [dataset](https://huggingface.co/datasets/hexera-org/GmshNet-SFT-193k), Dec 2026).
  - 9 company LinkedIn followers ([LinkedIn](https://www.linkedin.com/company/hexera-org), Dec 2026).
  - Winter 2027 YC batch listing with accelerator investment amount listed as undisclosed ([YC directory](https://www.ycombinator.com/companies/hexera), [FinnaFund](https://finnafund.com/investors/y-combinator), Dec 2026).
  - 0 open roles on the YC jobs board ([YC Jobs](https://www.ycombinator.com/companies/hexera/jobs), Dec 2026).
- **Competitors:**
  - **Voxshell** ($1.08M raised, revenue unknown): ChopMesh meshes implicit geometries for simulation, with a £800K seed led by DSW Ventures in July 2026 ([CB Insights, via search snippet](https://www.cbinsights.com/company/voxshell/financials), [Voxshell](https://www.voxshell.com/resource/cranfield-university-spinout-voxshell-closes-800000-seed-round-led-by-dsw-ventures)).
  - **Navier AI** ($5.6M raised, revenue unknown): Prism combines meshing with CAD, solver execution, and reporting, with a December 2025 seed backed by GV, HCVC, and YC ([Caplight](https://www.caplight.com/company/navier), [Navier AI](https://navier.ai/prism)).
  - **SimScale** ($58.7M in tracked equity funding, revenue unknown): Its cloud agent runs full simulations and integrates with Onshape, with a €25M Series C extension co-led by Draper Esprit and Insight Partners in October 2021 and separate €25M EIB financing signed in December 2024 ([Caplight](https://www.caplight.com/company/simscale), [SimScale funding announcement](https://www.simscale.com/press/simscale-raises-25m/), [EIB](https://www.eib.org/en/projects/all/20240117), [Onshape integration](https://www.simscale.com/press/simscale-launches-engineering-ai-agent-for-onshape/)).
  - **Cadence Fidelity Pointwise** (funding unknown, product revenue unknown): Its CFD preprocessing suite offers automated boundary-layer meshing and solver export, and Cadence acquired Pointwise for approximately $31.4M net of cash in April 2021 ([Cadence user manual](https://www.cadence.com/doc/user-manual/index.html), [Cadence 2023 Form 10-K](https://www.cadence.com/content/dam/cadence-www/global/en_US/documents/company/investors/form-10-k-2023.pdf#page=92)).
- [Inferred]: **Why now:** SimScale’s September 2026 launch inside Onshape brought prompt-driven CAD preparation, meshing, and solver execution directly into a CAD workspace ([SimScale](https://www.simscale.com/press/simscale-launches-engineering-ai-agent-for-onshape/)).

## Founders & Team

- **Pranav Kannepalli (Founder/CTO):**
  - **Background:** Studies EECS and business in UC Berkeley’s M.E.T. program, previously worked in AI engineering at HABIT Labs and Outmarket AI, and lists pranav.kannepalli@gmail.com on his developer profile ([YC founder profile](https://www.ycombinator.com/founders/pranav-kannepalli), [GitHub](https://github.com/pranavkannepalli)).
  - **Twitter/X:** @kannepra, count not retrievable ([GitHub profile](https://github.com/pranavkannepalli)).
  - **LinkedIn:** “HABIT” appears in the cached profile title, alongside 978 followers in the 2026 snapshot ([LinkedIn, via search snippet](https://www.linkedin.com/in/pranav-kannepalli)).
  - **GitHub:** @pranavkannepalli, `unbound` has 3 stars ([GitHub profile](https://github.com/pranavkannepalli), [repository](https://github.com/pranavkannepalli/unbound), Dec 2026).
- **Co-founder relationship:** Entrepreneurs @ Berkeley lists UC Berkeley students Kannepalli and aerospace student Rehaan Kadhar as co-founders, while YC’s current roster names only Kannepalli and repeats his entry ([Entrepreneurs @ Berkeley](https://www.entrepreneursatberkeley.com/founders), [YC directory](https://www.ycombinator.com/companies/hexera)).
- **Founder-market fit:** Kannepalli’s AI engineering work at HABIT Labs and Outmarket AI aligns with the agent orchestration component of Hexera’s pipeline, and YC lists Raphael Schaad as its primary partner ([YC founder profile](https://www.ycombinator.com/founders/pranav-kannepalli), [Hexera pipeline](https://hexera.ai/), [YC directory](https://www.ycombinator.com/companies/hexera)).

## Key Risks

- **Technical validation:** Hexera checks skewness, non-orthogonality, and port integrity before delivery, while estimating CFD discretization error requires comparing solver results across mesh resolutions ([Hexera](https://hexera.ai/), [NASA Glenn grid convergence guidance](https://www.grc.nasa.gov/www/wind/valid/tutorial/spatconv.html)).
- **Bundled substitution:** SimScale’s Onshape integration prepares CAD, generates meshes, and runs analyses directly in CAD, covering the preprocessing step Hexera sells as a standalone workflow ([SimScale](https://www.simscale.com/press/simscale-launches-engineering-ai-agent-for-onshape/), [Hexera](https://hexera.ai/)).
- [Inferred]: **CAD data access:** Hexera’s public workflow uploads geometry for cloud processing, which may limit adoption by teams that require CAD files to stay in their own environment ([Hexera](https://hexera.ai/)).
- **Name collision:** LinkedIn lists both the San Francisco meshing startup at `hexera.ai` and Hexera DE at `hexera.de`, creating ambiguity in unqualified company searches ([Hexera LinkedIn](https://www.linkedin.com/company/hexera-org), [Hexera DE LinkedIn](https://www.linkedin.com/company/hexera-de)).

## Key Facts

| Dimension | Data |
|-----------|------|
| TAM | Global meshing software, $1.23B in 2024, with 11.2% projected CAGR in 2025–2033 ([Growth Market Reports](https://growthmarketreports.com/report/meshing-software-market)). |
| SAM | No public data found |
| Traction | Prior-month open-source downloads of 7,027 GGUF model, 190 base model, and 93 dataset ([Hugging Face GGUF](https://huggingface.co/hexera-org/GmshNet-8B-v0.1-GGUF), [base model](https://huggingface.co/hexera-org/GmshNet-8B-v0.1), [dataset](https://huggingface.co/datasets/hexera-org/GmshNet-SFT-193k), Dec 2026), 9 company followers ([LinkedIn](https://www.linkedin.com/company/hexera-org), Dec 2026), Winter 2027 accelerator listing ([YC](https://www.ycombinator.com/companies/hexera), Dec 2026), 0 vacancies ([YC Jobs](https://www.ycombinator.com/companies/hexera/jobs), Dec 2026). |
| Revenue Signal | Signup credits without a payment card ([Hexera Console](https://console.hexera.ai/sign-up)). |
| Founders | Pranav Kannepalli (Founder/CTO), UC Berkeley M.E.T. and prior AI engineering at HABIT Labs and Outmarket AI ([YC founder profile](https://www.ycombinator.com/founders/pranav-kannepalli)). |
| Competitors | Voxshell ($1.08M raised, revenue unknown, implicit-geometry meshing [CB Insights, via search snippet](https://www.cbinsights.com/company/voxshell/financials), [Voxshell](https://www.voxshell.com/resource/cranfield-university-spinout-voxshell-closes-800000-seed-round-led-by-dsw-ventures)), Navier AI ($5.6M raised, revenue unknown, runs solvers and reports results [Caplight](https://www.caplight.com/company/navier), [Navier AI](https://navier.ai/prism)), SimScale ($58.7M tracked equity, revenue unknown, cloud simulation inside Onshape [Caplight](https://www.caplight.com/company/simscale), [SimScale](https://www.simscale.com/press/simscale-launches-engineering-ai-agent-for-onshape/)), Cadence Fidelity Pointwise (funding and product revenue unknown, automated CFD grid generation [Cadence](https://www.cadence.com/doc/user-manual/index.html)). |
| Moat Signals | Automated mesh quality gates and retries ([Hexera](https://hexera.ai/)), public Gmsh training dataset with 192,663 rows ([Hugging Face](https://huggingface.co/datasets/hexera-org/GmshNet-SFT-193k)). |
| Risk Factors | Solver-level grid convergence ([NASA Glenn](https://www.grc.nasa.gov/www/wind/valid/tutorial/spatconv.html)), bundled meshing in Onshape ([SimScale](https://www.simscale.com/press/simscale-launches-engineering-ai-agent-for-onshape/)). |
| Founder Reach | Pranav Kannepalli, X @kannepra with count not retrievable ([GitHub profile](https://github.com/pranavkannepalli)), 978 LinkedIn followers ([LinkedIn, via search snippet](https://www.linkedin.com/in/pranav-kannepalli), 2026 snapshot), 3 GitHub stars for `unbound` ([GitHub](https://github.com/pranavkannepalli/unbound), Dec 2026). |
| Distribution Signals | Self-serve console signup ([Hexera Console](https://console.hexera.ai/sign-up)), website waitlist ([Hexera contact page](https://hexera.ai/contact.html)), open-source model and dataset listings ([Hugging Face](https://huggingface.co/hexera-org)). |
| Emails | pranav.kannepalli@gmail.com (Pranav Kannepalli’s public developer-profile contact, [GitHub](https://github.com/pranavkannepalli)), founders@hexera.ai (shared open-source inquiries, [Hexera on Hugging Face](https://huggingface.co/hexera-org)). |
