---
theme: default
title: Making Bio-Inspired AI Experimentally Accessible for Networking and Beyond
info: |
  EADCA 2026 presentation by Arthur J. Simas.
  Early-stage research platform for networking experiments with SNNs and HDC.
class: text-slate-800
transition: slide-left
mdc: true
routerMode: hash
---

<div class="disclaimer-slide" style="position: absolute; left: 0; right: 0; bottom: 0;padding:20px 10px;text-align:left;background: white;">
  <h2 style="font-size:.9rem;font-weight:800;letter-spacing:-0.02em;margin-bottom:15px;color:var(--white)">ACKNOWLEDGMENTS &amp; DISCLAIMER</h2>

  <div style="color:var(--white);">
    <p style="line-height:1.2em;margin-bottom:0;font-size:.7rem;">
      This work was supported by Ericsson Telecomunicações LTDA
      <img src="/logos/ericsson.png" alt="Ericsson" style="display:inline-block;height:1.2em;vertical-align:top;">,
      and by the São Paulo Research Foundation (FAPESP)
      <img src="/logos/fapesp.png" alt="FAPESP" style="display:inline-block;height:1.2em;vertical-align:top;">,
      grant 2025/03491-2, CPE SMARTNESS
      <img src="/logos/smartness.png" alt="SMARTNESS" style="display:inline-block;height:1.2em;vertical-align:top;">.
      This study was partially funded by CAPES, Brazil – Finance Code 001.
    </p>
    <p style="margin-bottom:0;font-size:.7rem;">
      <b>This work has been performed within the framework of the FAPESP Engineering Research Center (ERC) Program under FAPESP grant agreement 2021/00199-8 (SMARTNESS).</b>
    </p>
    <p style="margin-top:0;font-size:.65rem;">
      <i>The information in this document reflects the SMARTNESS ERC's view, but the partner institutions of SMARTNESS are not liable for any use that may be made of any of the information contained therein. The opinions, hypotheses and conclusions or recommendations expressed in this material are the responsibility of the author(s) and do not necessarily reflect FAPESP's vision or the other granting authorities. The views expressed are solely those of the authors and do not necessarily represent Ericsson's official standpoint.</i>
    </p>
  </div>

  <div style="display:flex;justify-content:left;gap:10px;margin-top:10px;padding-top:10px;width:100%;max-width:1000px;">
    <img src="/logos/unicamp_bw.png" alt="UNICAMP" style="height:40px;">
    <img src="/logos/smartness_bw.png" alt="SMARTNESS" style="height:40px;">
  </div>
</div>

---

<style src="./style.css"></style>

<div class="cover-slide" style="position:absolute;inset:0;padding:58px 64px;">
  <div class="kicker">EADCA 2026 · DCA / FEEC / UNICAMP</div>
  <h1>Making Bio-Inspired AI<br>Experimentally Accessible<br>for Networking and Beyond</h1>
  <p class="lead" style="margin-top:22px;max-width:700px;">An open path from network data to inspectable, modifiable and reproducible hardware experiments.</p>
  <div style="display:flex;align-items:end;justify-content:space-between;margin-top:38px;">
    <div>
      <p style="font-size:1.05rem;font-weight:700;">Arthur J. Simas</p>
      <p class="muted" style="font-size:0.86rem;">Advisor: Christian E. Rothenberg</p>
      <p class="muted" style="font-size:0.76rem;margin-top:10px;">FAPESP · SMARTNESS</p>
    </div>
    <div class="door"></div>
  </div>
</div>

<!--
I am not presenting a new model or claiming energy savings yet. The subject is the infrastructure needed to evaluate them.
-->

---

<div class="kicker">01 · Motivation</div>

# The energy wall is structural

<div class="two-col" style="grid-template-columns:1fr 70px 1fr;align-items:center;margin-top:24px;">
  <div>
    <div class="big-number">415<small>TWh · data centers in 2024</small></div>
    <p class="small" style="margin-top:12px;">About 1.5% of global electricity</p>
  </div>
  <div class="number-arrow">→</div>
  <div>
    <div class="big-number">945<small>TWh projected for 2030</small></div>
    <p class="small" style="margin-top:12px;">More than double today's demand</p>
  </div>
</div>

<div class="card card-teal" style="margin-top:24px;padding:13px 18px;">
  <strong>Brazilian comparison:</strong> approximately <strong>2.4×</strong> residential consumption today, and <strong>more than 5×</strong> by 2030.
</div>

<p class="footnote">Sources: IEA, Energy and AI (2025); EPE, Anuário Estatístico de Energia Elétrica 2025 (base year 2024). Networking ML is one contributor; its share is not quantified here.</p>

<!-- The numbers motivate architectural alternatives, not a claim that networking dominates data-center demand. -->

---

<div class="kicker">02 · Data movement</div>

# Computation is only part of the energy cost

<div class="two-col" style="margin-top:20px;">
  <div class="card card-teal">
    <span class="tag tag-neutral">Step by step</span>
    <h3>Reduce the distance</h3>
    <p class="small">Cache hierarchies, near-memory processing and in-memory computing reduce different data-movement costs.</p>
  </div>
  <div class="card card-purple">
    <span class="tag tag-existing">Neuromorphic execution</span>
    <h3>Bring state and compute closer</h3>
    <p class="small">Dedicated architectures update neuron state when spikes arrive and place state near computation.</p>
  </div>
  <!--<div class="card card-purple">
    <span class="tag tag-proposed">Important distinction</span>
    <h3>Model ≠ implementation</h3>
    <p class="small">An SNN running on a GPU or FPGA may still store synaptic weights in separate memories.</p>
  </div>-->
</div>

<div class="flow" style="margin-top:25px;">
  <div class="node"><strong>Memory</strong><span>weights and activations</span></div>
  <div class="arrow">⇄</div>
  <div class="node"><strong>Data movement</strong><span>energy and latency</span></div>
  <div class="arrow">⇄</div>
  <div class="node"><strong>Compute</strong><span>CPU, GPU or FPGA</span></div>
</div>

<p class="footnote">SNNs are models. Neuromorphic hardware is one way to execute them.</p>

---

<div class="kicker">03 · Two bio-inspired routes</div>

# Why networking?

<p class="lead">Many network data sources are asynchronous and time-varying, even when exported as batches or periodic flow records.</p>

<div class="two-col" style="margin-top:24px;">
  <div class="card card-teal">
    <span class="tag tag-existing">Initial hardware path</span>
    <h3>Spiking Neural Networks</h3>
    <p>Event-based representations for temporal activity.</p>
    <div class="pill-list" style="margin-top:14px;">
      <span class="pill">Rate encoding</span><span class="pill">Temporal encoding</span><span class="pill">Population encoding</span>
    </div>
  </div>
  <div class="card card-purple">
    <span class="tag tag-proposed">Parallel software track</span>
    <h3>Hyperdimensional Computing</h3>
    <p>Long vectors and simple parallel operations, rather than an event-driven execution model.</p>
    <div class="pill-list" style="margin-top:14px;">
      <span class="pill">Binding, Bundling, Permutation</span><span class="pill">Dimensionality</span><span class="pill">Numeric representation</span>
    </div>
  </div>
</div>

<div class="flow" style="margin-top:25px;">
  <div class="node"><strong>Network telemetry</strong><span>asynchronous / batched</span></div>
  <div class="arrow">→</div>
  <div class="node"><strong>Spikes</strong><span>SNN</span></div>
  <div class="node"><strong>Hypervectors</strong><span>HDC</span></div>
</div>

---

<div class="kicker">04 · Open research questions</div>

# We cannot just "input the network telemetry on the SNN model"

<div class="three-col" style="margin-top:22px;">
  <div class="card">
    <div class="question-number">01</div>
    <h3>Encode</h3>
    <p class="small">Convert headers, flows and counters without losing task-relevant information.</p>
  </div>
  <div class="card">
    <div class="question-number">02</div>
    <h3>Map</h3>
    <p class="small">Connect classification, routing and congestion control to bio-inspired primitives.</p>
  </div>
  <div class="card">
    <div class="question-number">03</div>
    <h3>Execute</h3>
    <p class="small">Handle high event rates and bounded latency, including encoding and data movement.</p>
  </div>
</div>

<!--<div class="card card-amber" style="margin-top:25px;">
  <strong>Networking constraint:</strong> a model that works on sampled traces may not remain suitable under sustained traffic.
</div>-->

---

<div class="kicker">05 · The wall</div>

# Availability is not openness

<div class="three-col" style="margin-top:20px;">
  <div class="card card-amber">
    <span class="tag tag-limited">Restricted</span>
    <h3>Research platforms</h3>
    <p class="small">Vendor-mediated programs limit dependence and experimental control.</p>
  </div>
  <div class="card card-amber">
    <span class="tag tag-limited">Purchasable, fixed</span>
    <h3>Commercial accelerators</h3>
    <p class="small">Akida boards and MetaTF offer a deployment path, but not a user-modifiable hardware design.</p>
  </div>
  <div class="card card-amber">
    <span class="tag tag-limited">Simulation</span>
    <h3>Algorithmic ≠ hardware evidence</h3>
    <p class="small">GPU simulation cannot establish the energy or timing benefits of dedicated event-driven hardware.</p>
  </div>
</div>

<div class="two-col" style="margin-top:18px;">
  <div class="card">
    <strong>Lava:</strong> original repositories are archived.
  </div>
  <div class="card">
    <strong>Tofino:</strong> discontinuation illustrates vendor-controlled continuity risk.
  </div>
</div>

<p class="footnote">The missing element is an experimental platform that can be inspected, modified and reproduced.</p>

---

<div class="kicker">06 · The on-ramp</div>

# Parallel ecosystem components

<div class="table-like" style="margin-top:16px;">
  <div class="th">Component</div><div class="th">Conventional ML</div><div class="th">Bio-inspired AI path</div>
  <div class="rowhead">Software</div><div>PyTorch · TensorFlow</div><div>snnTorch · HDC libraries · archived Lava</div>
  <div class="rowhead">Hardware</div><div>Desktop → datacenter GPUs</div><div>Tang Nano 20K → Alveo U55C</div>
  <div class="rowhead">Encoding</div><div>Loaders · transforms</div><div>Telemetry → spikes / hypervectors</div>
  <div class="rowhead">Artifacts</div><div>Model zoos · recipes</div><div>Open designs, configurations and experiment recipes</div>
  <div class="rowhead">Access</div><div>Cloud · docs · tutorials</div><div>Documented, reproducible platform</div>
</div>

<!--
<div style="margin-top:14px;">
  <span class="tag tag-existing">existing</span>
  <span class="tag tag-limited">restricted / partial</span>
  <span class="tag tag-proposed">envisioned in this project</span>
</div>
-->

<p class="footnote">The goal is not to reproduce the scale of the conventional ML ecosystem, but to supply the components needed for networking experiments.</p>

---

<div class="kicker">07 · Modular hardware</div>

# From an accessible board to a datacenter target

<div class="flow" style="margin-top:20px;">
  <div class="node"><strong>CPU simulation</strong><span>snnTorch / HDC</span></div>
  <div class="arrow">→</div>
  <div class="node"><strong>Tang Nano 20K</strong><span>low-cost entry point</span></div>
  <div class="arrow">→</div>
  <div class="node"><strong>Alveo U55C</strong><span>larger configurations</span></div>
</div>

<div class="two-col" style="margin-top:20px;">
  <div class="card card-teal">
    <h3>Well-defined interfaces</h3>
    <p class="small">Platform-dependent resources, including memory, sit behind interfaces that reduce the effort required to support new platforms.</p>
  </div>
  <div class="card">
    <h3>Hardware module or C++ mock</h3>
    <p class="small">The same logical interface can connect to a platform module or to a software-testbench implementation.</p>
  </div>
</div>

<div class="card card-navy" style="margin-top:16px;padding:12px 18px;">
  <strong>Baseline:</strong> NVIDIA L40S <!--&nbsp;·&nbsp; <strong>Status:</strong> portability is an objective, not a demonstrated result.-->
</div>

<!--
---

<div class="kicker">08 · Ecosystem position</div>

# Complement, not replacement

<div class="four-col" style="margin-top:20px;">
  <div class="card">
    <span class="tag tag-neutral">Spiker+</span>
    <h3>Generate</h3>
    <p class="small">Application-specific FPGA accelerators.</p>
  </div>
  <div class="card card-teal">
    <span class="tag tag-existing">Our hardware track</span>
    <h3>Reconfigure</h3>
    <p class="small">A fixed overlay whose network can be updated through software.</p>
  </div>
  <div class="card">
    <span class="tag tag-neutral">ReckOn</span>
    <h3>Open HDL</h3>
    <p class="small">An open neuromorphic processor design.</p>
  </div>
  <div class="card card-purple">
    <span class="tag tag-proposed">inNuCE</span>
    <h3>Integrate</h3>
    <p class="small">Potential deployment and reproducibility infrastructure.</p>
  </div>
</div>

<div class="card card-teal" style="margin-top:24px;">
  <strong>Our position:</strong> a networking-specific experimental path linking telemetry encoding, modular hardware and reproducible experiments.
</div>
-->
---

<div class="kicker">08 · Experimentation workflow</div>

# A workflow another researcher can repeat

<div class="flow" style="margin-top:18px;">
  <div class="node"><strong>Telemetry</strong><span>network data</span></div>
  <div class="arrow">→</div>
  <div class="node"><strong>Encode</strong><span>alternative spikes</span></div>
  <div class="arrow">→</div>
  <div class="node"><strong>Train</strong><span>SNN in software</span></div>
  <div class="arrow">→</div>
  <div class="node"><strong>Implement</strong><span>FPGA design</span></div>
  <div class="arrow">→</div>
  <div class="node"><strong>Compare</strong><span>FPGA + L40S</span></div>
</div>

<div class="two-col" style="margin-top:20px;">
  <div class="card">
    <h3>Planned measurements</h3>
    <p class="small">Throughput · inference latency · dynamic power · energy per inference</p>
  </div>
  <div class="card card-teal">
    <h3>Reproducibility package</h3>
    <p class="small">Encodings · trained model · hardware description · measurement scripts · repetition instructions</p>
  </div>
</div>

<!--<p class="footnote">No benchmark numbers are claimed in this presentation.</p>-->

---

<div class="kicker">09 · Impact and limits</div>

# Impact depends on evidence

<div class="two-col" style="margin-top:20px;">
  <div class="card card-teal">
    <h3>What the platform enables</h3>
    <ul>
      <li>Accessible experimentation</li>
      <li>Reproducible workflows</li>
      <li>A low-cost entry point</li>
      <li>Inspectability and modification</li>
    </ul>
  </div>
  <div class="card card-amber">
    <h3>What it means to networking</h3>
    <ul>
      <li>Energy benefits and lifecycle effects</li>
      <li>Sustained-rate suitability</li>
      <li>Cross-platform portability</li>
      <li>Application-level value</li>
    </ul>
  </div>
</div>

<div class="card" style="margin-top:18px;">
  <p class="small"><strong>Boundaries:</strong> FPGA ≠ dedicated neuromorphic ASIC · HDC has lower hardware maturity · safety-critical deployment requires validation and certification.</p>
</div>

---

<div class="closing-slide" style="position:absolute;inset:0;padding:64px;">
  <div class="kicker">Closing</div>
  <h1>Build the door.<br>Keep it open.</h1>
  <p class="big-claim" style="margin-top:24px;">The on-ramp <span class="accent">is</span> the contribution.</p>
  <p class="lead" style="margin-top:20px;max-width:760px;">Make bio-inspired AI experimentally accessible for networking, without depending on restricted access or a closed accelerator design.</p>
  <div style="margin-top:38px;">
    <p><strong>Arthur J. Simas</strong> · a249927@dac.unicamp.br</p>
    <p class="small">FAPESP grants 2025/03491-2 and 2021/00199-8 (CPE SMARTNESS)</p>
  </div>
</div>

<!--
Invite networking researchers to help define the first workloads and challenge the mappings.
-->

---

<div class="kicker">Appendix A</div>

# Research organization

<div class="two-col-wide appendix-grid">
  <div class="figure-frame appendix-figure" style="flex: 1; min-width: 0; display: flex; align-items: center; justify-content: center;">
    <img src="/images/research_organization.png" alt="Three-layer research organization" style="max-width: 100%; max-height: 340px; height: auto; object-fit: contain;">
  </div>
  <div style="flex: 1; min-width: 0;">
    <p class="lead">The three layers provide application context; they do not replace the experimental pipeline.</p>
    <div class="stack" style="margin-top:18px;">
      <div class="card card-teal"><strong>Bio-inspired AI Foundation</strong><p class="small">Open software-hardware testbeds.</p></div>
      <div class="card"><strong>Enabling Technologies</strong><p class="small">5G/6G, IoT and MEC.</p></div>
      <div class="card card-purple"><strong>Use Cases</strong><p class="small">Smart grids, microgrids and logistics.</p></div>
    </div>
  </div>
</div>

---

<div class="kicker">Appendix B</div>

# Selected sources

<div class="two-col" style="margin-top:16px;">
  <div class="card">
    <h3>Motivation and foundations</h3>
    <ul style="font-size: 0.68rem; line-height: 1.35;">
      <li>IEA. <em>Energy and AI</em>, 2025.</li>
      <li>EPE. <em>Anuário Estatístico de Energia Elétrica 2025</em>, base year 2024.</li>
      <li>Horowitz. "Computing's Energy Problem," ISSCC 2014.</li>
      <li>Wulf & McKee. "Hitting the Memory Wall," 1995.</li>
      <li>Singh et al. "Near-Memory Computing," 2019.</li>
      <li>Schuman et al. "Opportunities for Neuromorphic Computing," 2022.</li>
      <li>Kanerva. "Hyperdimensional Computing," 2009.</li>
    </ul>
  </div>
  <div class="card">
    <h3>Platforms and ecosystem</h3>
    <ul style="font-size: 0.68rem; line-height: 1.35;">
      <li>BrainChip. <em>Akida Development Tools</em>.</li>
      <li>Eshraghian et al. "Training Spiking Neural Networks Using Lessons From Deep Learning," 2023.</li>
      <li>Lava architecture documentation and archived repository.</li>
      <li>Intel PCN 827577-00. <em>Tofino End of Life</em>, 2024.</li>
      <li>Carpegna et al. "Spiker+," 2025.</li>
      <li>Frenkel & Indiveri. "ReckOn," ISSCC 2022.</li>
      <li>Urgese et al. "The inNuCE Research Infrastructure," 2026.</li>
    </ul>
  </div>
</div>

<p class="footnote">Complete bibliographic metadata is available in the EADCA extended abstract.</p>
