<p align="center">
  <a href="https://cmyuktha.netlify.app">
    <img src="./assets/hero.svg" alt="C M Yuktha — AI/ML Research Engineer" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://cmyuktha.netlify.app"><img src="https://img.shields.io/badge/Portfolio-cmyuktha.netlify.app-0ea5e9?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://github.com/CM-Yuktha?tab=repositories"><img src="https://img.shields.io/badge/GitHub-All_Repositories-7c3aed?style=for-the-badge&logo=github&logoColor=white" alt="Repositories" /></a>
  <a href="https://glam-fit-virtual-try-on-a2ch-83evjqi57-cm-yukthas-projects.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-GlamFit_AI-10b981?style=for-the-badge&logo=sparkles&logoColor=white" alt="GlamFit Live Demo" /></a>
</p>

<br/>

```text
$ cat research_thesis.txt
> Most AI demos fail when they hit ambiguity, silent eval bias, or latency budgets.
> I build the systems that fix that:
    1. Active-perception & closed-loop guardrails for GUI agents (HoverDelta++)
    2. Statistically rigorous, zero-API audit gates for LLM benchmarks (eval-validity)
    3. Real-time diffusion, vision-language & multimodal apps that ship to users.
> Open to AI/ML Engineering & Applied Research roles — Bengaluru / Remote.
```

<br/>

### Flagship Research *(Shipping to GitHub Soon)*

<p align="center">
  <img src="./assets/benchmarks.svg" alt="Flagship Research Benchmarks — HoverDelta++ and eval-validity" width="100%" />
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>⚡ HoverDelta++ — Active Perception &amp; Click Guardrails for GUI Agents</h4>
      <p>Desktop GUI agents either blindly mis-click ambiguous toolbar icons or burn 9,000+ vision tokens re-encoding full screenshots on every hover.</p>
      <ul>
        <li><b>Peak-Cluster Entropy Gate + Conformal CRC:</b> collapses wide buttons to <code>0%</code> false hovers with finite-sample risk bounds.</li>
        <li><b>Two-Phase Micro-Dwell + Info-Gain GRPO:</b> encodes asymmetric crops in <code>&lt;= 81</code> frozen vision tokens (<b>66.1× fewer tokens</b>, <b>2.8× faster</b> than Hoverclick).</li>
        <li><b>DeltaGuard++:</b> Siamese <b>DINOv2 + 6-ch DiffCNN</b> verifies click effects in <b>14.6 ms</b> with loop-free typed rollback.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>📐 eval-validity — Statistical Reliability &amp; Bias Audits for LLM Evals</h4>
      <p><i>"Would your benchmark still pass if every judge abstention were handled correctly?"</i></p>
      <ul>
        <li><b>Zero-API, offline auditing</b> for <b>Inspect AI</b>, <b>DeepEval</b>, <b>Promptfoo</b> &amp; JSONL logs via Python, CLI, or CI GitHub Action.</li>
        <li><b>Catches real failures:</b> surfaces <b>+0.094</b> self-family inflation on Arena-Hard-Auto (<code>p = 3.5e-7</code>) and exposes zero-filled abstention false passes.</li>
        <li><b>Full psychometrics:</b> Krippendorff's α, Fleiss' κ, Gwet's AC1, BCa bootstrap CIs, leave-one-rater-out influence &amp; simulator <code>ICC(A,1)</code>.</li>
      </ul>
    </td>
  </tr>
</table>

<br/>

### Shipped Multimodal &amp; Side Builds

<table>
  <tr>
    <td width="33.3%" valign="top">
      <h4><a href="https://github.com/CM-Yuktha/GlamFit-Virtual-Try-On">GlamFit Virtual Try-On</a></h4>
      <p><sub><b>DIFFUSION + REAL-TIME CV</b></sub></p>
      <p>Dual-pipeline AI styling combining <b>IDM-VTON</b> garment transfer with a <b>FastAPI + MediaPipe</b> facial makeup engine in <b>Next.js 15</b>.</p>
      <p><code>IDM-VTON</code> <code>MediaPipe</code> <code>Next.js</code> <code>FastAPI</code></p>
    </td>
    <td width="33.3%" valign="top">
      <h4><a href="https://github.com/CM-Yuktha/NutriAI">NutriAI (Āhāra-Viśleṣaṇam)</a></h4>
      <p><sub><b>MULTIMODAL VLM + DETECTION</b></sub></p>
      <p>Food image intelligence using <b>Gemini VLM</b>, optional <b>YOLOv8</b> detection, multi-LLM fallback, and <b>PostgreSQL</b> diet tracking.</p>
      <p><code>Gemini VLM</code> <code>YOLOv8</code> <code>React</code> <code>PostgreSQL</code></p>
    </td>
    <td width="33.3%" valign="top">
      <h4><a href="https://github.com/CM-Yuktha/EEGAI">EEGAI</a> <sub><i>(Side Project)</i></sub></h4>
      <p><sub><b>BIOSIGNALS × BEHAVIOR</b></sub></p>
      <p>Muse S Athena EEG + MediaPipe facial tracking research pipeline (<code>scikit-learn</code>) with a live <code>FastAPI + uPlot</code> sync/replay studio.</p>
      <p><code>Python</code> <code>MediaPipe</code> <code>scikit-learn</code> <code>uPlot</code></p>
    </td>
  </tr>
</table>

<br/>

### Technical Depth

<p align="center">
  <img src="https://img.shields.io/badge/Python-0b1120?style=flat-square&logo=python&logoColor=38bdf8" />
  <img src="https://img.shields.io/badge/PyTorch-0b1120?style=flat-square&logo=pytorch&logoColor=f97316" />
  <img src="https://img.shields.io/badge/GRPO_%2F_RL-0b1120?style=flat-square&logo=openai&logoColor=22d3ee" />
  <img src="https://img.shields.io/badge/DINOv2_%2F_CV-0b1120?style=flat-square&logo=meta&logoColor=60a5fa" />
  <img src="https://img.shields.io/badge/ONNX_Runtime-0b1120?style=flat-square&logo=onnx&logoColor=34d399" />
  <img src="https://img.shields.io/badge/SciPy_%2F_Stats-0b1120?style=flat-square&logo=scipy&logoColor=a78bfa" />
  <img src="https://img.shields.io/badge/scikit--learn-0b1120?style=flat-square&logo=scikitlearn&logoColor=fb923c" />
  <img src="https://img.shields.io/badge/YOLOv8-0b1120?style=flat-square&logo=yolo&logoColor=c084fc" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Gemini_VLM-0b1120?style=flat-square&logo=googlegemini&logoColor=60a5fa" />
  <img src="https://img.shields.io/badge/IDM--VTON-0b1120?style=flat-square&logo=huggingface&logoColor=facc15" />
  <img src="https://img.shields.io/badge/MediaPipe-0b1120?style=flat-square&logo=google&logoColor=22d3ee" />
  <img src="https://img.shields.io/badge/FastAPI-0b1120?style=flat-square&logo=fastapi&logoColor=34d399" />
  <img src="https://img.shields.io/badge/Next.js-0b1120?style=flat-square&logo=nextdotjs&logoColor=f8fafc" />
  <img src="https://img.shields.io/badge/TypeScript-0b1120?style=flat-square&logo=typescript&logoColor=38bdf8" />
  <img src="https://img.shields.io/badge/PostgreSQL-0b1120?style=flat-square&logo=postgresql&logoColor=60a5fa" />
  <img src="https://img.shields.io/badge/GitHub_Actions-0b1120?style=flat-square&logo=githubactions&logoColor=38bdf8" />
</p>

<br/>

<div align="center">
  <sub>
    Hiring for <b>AI / ML Engineering</b> or <b>Applied Research</b>?
    See more at <a href="https://cmyuktha.netlify.app"><b>cmyuktha.netlify.app</b></a> — watch this space for <b>HoverDelta++</b> &amp; <b>eval-validity</b> dropping soon.
  </sub>
</div>
