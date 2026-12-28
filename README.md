<div align="center">

# C M Yuktha

**AI / ML &nbsp;·&nbsp; Computer Vision &nbsp;·&nbsp; Biosignals (EEG/BCI) &nbsp;·&nbsp; Full-Stack Systems**

Bengaluru, India &nbsp;·&nbsp; [Portfolio — cmyuktha.netlify.app](https://cmyuktha.netlify.app)

*I build end-to-end intelligent systems — from raw sensors, vision models, and VLMs to low-latency web apps people can actually use.*

</div>

---

### What I Actually Build

I prefer problems where the model has to survive contact with real data, real hardware, and real users — not just notebook benchmarks.

#### 01. [EEGAI](https://github.com/CM-Yuktha/EEGAI) — Brain Signals × Physical Behavior
> *Does real-time EEG from a consumer headset reliably correlate with micro-expressions and movement?*
- **Offline research pipeline:** Muse S Athena (`muselsl` / `pylsl`) ingestion, MediaPipe facial tracking, feature extraction, and `scikit-learn` correlation modeling.
- **Live sync & replay app:** `FastAPI` backend streaming synchronized EEG + video into a `React` / `TypeScript` / `Vite` + `uPlot` dashboard for real-time inspection.
- **Stack:** `Python` `FastAPI` `MediaPipe` `scikit-learn` `LSL` `React` `TypeScript` `uPlot`

#### 02. [GlamFit — Virtual Try-On](https://github.com/CM-Yuktha/GlamFit-Virtual-Try-On) — Diffusion + Real-Time CV
> *Dual-pipeline AI styling: realistic garment transfer and instant facial makeup overlay in one app.*
- **Garment try-on:** `IDM-VTON` diffusion pipeline orchestrated via Gradio / Hugging Face Spaces.
- **Makeup try-on:** Dedicated `FastAPI` + `MediaPipe` landmark service for real-time cosmetic rendering.
- **Frontend:** `Next.js 15` / `React 19` / `TypeScript` — [Live Demo](https://glam-fit-virtual-try-on-a2ch-83evjqi57-cm-yukthas-projects.vercel.app/)
- **Stack:** `Next.js` `TypeScript` `FastAPI` `MediaPipe` `IDM-VTON` `Gradio`

#### 03. [NutriAI (Āhāra-Viśleṣaṇam)](https://github.com/CM-Yuktha/NutriAI) — Multimodal Food Intelligence
> *Snap a meal, get micro/macro breakdowns, track patterns, and receive personalized diet guidance.*
- **Multimodal pipeline:** `Gemini VLM` + optional `YOLOv8` detection with multi-provider LLM fallback (`Groq`, `OpenAI`, `Anthropic`).
- **Full-stack platform:** `React 18`, `TypeScript`, `Tailwind`, `Express`, `PostgreSQL` + `Drizzle ORM`.
- **Stack:** `Gemini VLM` `YOLOv8` `TypeScript` `React` `Express` `PostgreSQL` `Drizzle`

---

### Technical Toolkit

<table>
  <tr>
    <td><strong>AI / ML & Vision</strong></td>
    <td>PyTorch · scikit-learn · YOLOv8 · MediaPipe · Diffusion Models (IDM-VTON) · Vision LLMs (Gemini, OpenAI, Groq, Anthropic)</td>
  </tr>
  <tr>
    <td><strong>Signal & Data</strong></td>
    <td>EEG / BCI Processing · Muse S Athena · muselsl · pylsl · Real-Time Stream Synchronization</td>
  </tr>
  <tr>
    <td><strong>Systems & Web</strong></td>
    <td>Python · TypeScript · JavaScript · Java · FastAPI · Next.js · React · Express · PostgreSQL · Drizzle · Tailwind</td>
  </tr>
</table>

---

### Focus & Signal

<details>
<summary><strong>What I'm optimizing for right now</strong></summary>

- Turning research prototypes into **reproducible, well-documented systems** with real-time UIs.
- Deeper work in **multimodal ML, applied computer vision, and brain-computer interfaces**.
- **Open to AI/ML Engineering roles, research collaborations, and ambitious builds.**

</details>

---

<div align="center">

**Hiring for AI/ML or building something weird and hard?**

Check out **[cmyuktha.netlify.app](https://cmyuktha.netlify.app)** · Star a repo if it caught your eye · Open an issue if you want to build together.

</div>
