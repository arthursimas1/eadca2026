# EADCA 2026 Slide Deck Skeleton

**Working title:** Making Bio-Inspired AI Experimentally Accessible for Networking  
**Authors:** Arthur J. Simas and Christian E. Rothenberg  
**Assumed presentation length:** 8–10 minutes  
**Audience:** DCA/FEEC researchers and students across different computing areas

## Narrative arc

Energy demand → why data movement matters → why bio-inspired AI fits networking → why experimentation is still inaccessible → the open platform and its ecosystem → the first reproducible experiment → limitations and invitation.

## Slide-by-slide plan

### 1. Title — The Missing On-Ramp
- **Message:** Bio-inspired AI needs an experimental path that networking researchers can inspect and reproduce.
- **Content:** Paper title, authors, DCA/FEEC/UNICAMP, EADCA 2026.
- **Visual:** Minimal title treatment with a small path/door motif, not a stock brain image.
- **Speaker cue:** “I am not presenting a new model or claiming energy savings yet. I am presenting the infrastructure needed to test them.”
- **Time:** 20–30 seconds.

### 2. The Energy Wall Is Structural
- **Message:** Data-center electricity demand is growing fast enough to motivate architectural alternatives.
- **Content:** 415 TWh in 2024 (1.5% of global electricity) → 945 TWh projected for 2030; 2.4× and more than 5× Brazilian residential consumption.
- **Visual:** Two very large numbers connected by an arrow; IEA and EPE in small source text.
- **Speaker cue:** Networking ML is one contributor; the paper does not claim to quantify its share.
- **Time:** 45–50 seconds.

### 3. Computation Is Only Part of the Energy Cost
- **Message:** Moving data between memory and processing also costs energy; different architectures reduce different parts of that cost.
- **Content:** Cache hierarchies and near-/in-memory computing as steps; neuromorphic execution as a related design point; SNN as model versus hardware implementation.
- **Visual:** Memory on the left, compute on the right, with data-movement arrows becoming shorter across three small panels.
- **Speaker cue:** An SNN running on a GPU or FPGA may still use separate weight memories.
- **Time:** 50–60 seconds.

### 4. Why Networking, and Why Two Bio-Inspired Routes?
- **Message:** Network data motivates event-driven experiments, while SNNs and HDC offer different representations and execution models.
- **Content:** Asynchronous and time-varying data, including data exported in batches; SNNs as the initial hardware path; HDC as a parallel software track.
- **Visual:** Telemetry/flow records branching into spikes (SNN) and hypervectors (HDC), clearly labeled as distinct routes.
- **Speaker cue:** Do not imply that all network data is naturally a spike train or that HDC is event-driven.
- **Time:** 50–60 seconds.

### 5. Three Networking Questions Remain Open
- **Message:** The research problem is not just “put an SNN on a chip.”
- **Content:** Representation without losing task-relevant information; mapping network functions to bio-inspired primitives; execution under high event rates and bounded latency.
- **Visual:** Three horizontally arranged question cards: Encode → Map → Execute.
- **Speaker cue:** Sampled traces may not predict behavior under sustained traffic.
- **Time:** 45–55 seconds.

### 6. Availability Is Not Openness
- **Message:** The ecosystem offers hardware and simulators, but not the inspectable experimental path this research needs.
- **Content:** Restricted research platforms; purchasable Akida boards with fixed vendor architecture and MetaTF workflow; simulation cannot establish dedicated-hardware energy/timing benefits; Lava repositories archived; Tofino as vendor-continuity risk.
- **Visual:** Three-column comparison: Research platform / Commercial accelerator / Software simulation. A small Tofino continuity footnote.
- **Speaker cue:** The gap is not hardware that can be bought, but hardware and experiments that can be examined, modified and reproduced.
- **Time:** 60–70 seconds.

### 7. The On-Ramp: Parallel Ecosystem Components
- **Message:** The platform supplies bio-inspired counterparts to the components networking researchers already expect from the ML ecosystem.
- **Content:** Software, hardware, encoding toolkit, reproducible artifacts and community access; distinguish existing, restricted/partial and envisioned components.
- **Visual:** Simplified version of the paper’s parallel-ecosystems table, with no more than five rows and short cell text.
- **Speaker cue:** The goal is not to reproduce the scale of PyTorch or Hugging Face, but to provide the components needed for networking experiments.
- **Time:** 60–70 seconds.

### 8. A Portable, Modular Hardware Path
- **Message:** One design should move from an accessible entry board to a datacenter target through well-defined platform interfaces.
- **Content:** Tang Nano 20K for entry-level development; AMD/Xilinx Alveo U55C for larger configurations; memory interfaces connected to platform modules or C++ mocks; NVIDIA L40S as conventional baseline.
- **Visual:** Two paths shown separately: CPU-based simulation → Tang Nano → Alveo, with the L40S as the baseline branch. Include “portability is an objective, not a demonstrated result.”
- **Speaker cue:** Platform support is modular; the presentation does not claim completed cross-platform validation.
- **Time:** 55–65 seconds.

### 9. The Project Complements Existing Open Efforts
- **Message:** The project occupies a networking-specific position within an existing open ecosystem.
- **Content:** Spiker+ generates application-specific accelerators; our track investigates a fixed overlay reconfigured through software; ReckOn provides open processor HDL; inNuCE is potential integration infrastructure.
- **Visual:** Ecosystem map with “accelerator generation,” “open processor HDL,” “research infrastructure,” and our networking-specific path in the middle.
- **Speaker cue:** This is complementary work, not a claim that other projects cannot be combined.
- **Time:** 45–55 seconds.

### 10. The First Reproducible Experiment
- **Message:** The immediate deliverable is an end-to-end workflow another researcher can repeat.
- **Content:** Network telemetry → alternative spike encodings → SNN training in software → hardware implementation → comparison. Planned metrics: throughput, inference latency, dynamic power and energy per inference. Release encodings, trained model, hardware description and measurement scripts with instructions.
- **Visual:** A single pipeline with release artifacts collected beneath it; three small roadmap stage markers.
- **Speaker cue:** No benchmark numbers are claimed in this presentation.
- **Time:** 55–65 seconds.

### 11. Impact Depends on Evidence
- **Message:** Open access is the immediate contribution; energy and application benefits remain to be measured.
- **Content:** Accessibility and reproducibility; environmental benefits conditional on measurements and lifecycle effects; low-cost entry point; safety-critical deployment requires validation and certification; FPGA ≠ ASIC; HDC maturity and sustained-rate limitations.
- **Visual:** Two columns: “What the platform enables now” and “What remains to be demonstrated.”
- **Speaker cue:** Lower energy per inference does not automatically imply lower total environmental impact.
- **Time:** 40–50 seconds.

### 12. Closing — Build the Door, Keep It Open
- **Message:** The on-ramp is the contribution.
- **Content:** One sentence: “Make bio-inspired AI experimentally accessible for networking, without depending on restricted access or a closed accelerator design.” Contact information and acknowledgment of FAPESP/SMARTNESS.
- **Visual:** Return to the opening path/door motif, now showing the pipeline as the path.
- **Speaker cue:** Invite networking researchers to help define the first workloads and challenge the mappings.
- **Time:** 20–30 seconds.

## Optional appendix slides

- Full reference list and source links.
- Expanded parallel-ecosystems table.
- Three-layer research-organization figure with a verbal explanation of research tracks.
- Additional technical clarification of rate, temporal and population encoding, without committing to a specific design.

## Design guidance

- 16:9 layout, light background, dark navy text, teal accent for existing components and amber for envisioned work.
- One message per slide; diagrams before paragraphs; short labels rather than full sentences wherever possible.
- Use large numerals for the energy figures and consistent status colors for existing, restricted/partial and envisioned components.
- Avoid stock brain images, dense tables copied directly from the paper, and claims of measured efficiency or completed portability.
