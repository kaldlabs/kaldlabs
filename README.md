<div align="center">
  <h1>Do Ly Anh Kiet (Kiet Do)</h1>
  <p><strong>AI Engineer · LLM Agents, Grounded RAG &amp; Degraded OCR</strong></p>
  <p>Ho Chi Minh City, Vietnam · First Author in <em>IEEE Access</em> (SJR Q1, 2025; Published 2026)</p>

  <p>
    <a href="https://kaldlabs.github.io/kietdo-portfolio/">
      <img src="https://img.shields.io/badge/Portfolio-Live_Site-0284C7?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" />
    </a>
    <a href="https://doi.org/10.1109/ACCESS.2026.3718998">
      <img src="https://img.shields.io/badge/IEEE_Access-SJR_Q1-00629B?style=flat-square&logo=ieee&logoColor=white" alt="IEEE Access" />
    </a>
    <a href="https://www.linkedin.com/in/kiet-do-715a8b28b/">
      <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="mailto:kietdo14.it@gmail.com">
      <img src="https://img.shields.io/badge/Email-kietdo14.it%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
    </a>
  </p>
</div>

---

## About Me

AI Engineer specializing in multi-tenant **LLM agents**, **grounded hybrid RAG**, **VLM/OCR for handwritten & degraded records**, and **multilingual NLP**.

- **Current Role:** AI Engineer (Full-time) at **AILOGY** (`Mar 2026 – Present`)
- **Published Research:** First author of **VietJobs-37K & VieJobBERT** in *IEEE Access* (vol. 14, pp. 119006–119026, 2026)
- **Education:** Data Science & Engineering, Van Lang University (`2022 – 2026`) · IELTS 6.0

---

## Experience & Production Systems

### AI Engineer (Full-time) · AILOGY *(Mar 2026 – Present)*
- **[Ofivi — Office Intelligence Platform](https://ofivi.com):** Built the multi-tenant document RAG core serving 200+ users via Qdrant hybrid retrieval with inline passage citations, alongside a streaming tool-calling LLM agent (`NestJS`, `Vercel AI SDK`) generating docs, formula sheets, and `python-pptx` decks with `SGLang`/`vLLM` Qwen fallback.
- **Handwritten & Degraded OCR Pipeline:** Engineered a VLM + LLM verification pipeline extracting 186-field schemas from skewed/handwritten dossiers, paired with a block-level bounding-box QA workspace converting human corrections into verified training pairs.

### Freelance Infrastructure · HUIT AI Teaching Lab
- Provisioned a Dell PowerEdge R750 (`2× NVIDIA A2`) with **Proxmox VE** GPU passthrough and multi-user **JupyterHub** containers for isolated university AI coursework.

### Software Development Engineer (Part-time) · Advanced Technology & Equipment *(Oct 2024 – Apr 2025)*
- Automated Python/Selenium tax & e-invoice crawlers (`ScrapingTaxData`) exporting to PostgreSQL/Excel via Docker & Jenkins, and built YOLOv8/OpenCV inspection + Flask review UIs.

---

## Selected Repositories

| Repository | Domain | Highlights |
| :--- | :--- | :--- |
| **[VieJobBERT](https://github.com/kaldlabs/VieJobBERT)** | NLP Research | *IEEE Access* (Q1, 2026) · 37,274 Vietnamese job postings, 60 occupation labels, 6-seed PhoBERT-v2 benchmark |
| **[TurnipEnglish](https://github.com/kaldlabs/TurnipEnglish)** | LLM & Multi-Agent | LangGraph state machine (`Tutor`, `Roleplay`, `Assessor`, `Planner`), L1/L2/L3 memory, `ChromaDB` + `BAAI/bge-m3` + `faster-whisper` |
| **[Tempops](https://github.com/kaldlabs/Tempops)** | Full-Stack & Risk ML | FastAPI async SQLAlchemy, Next.js 16 Gantt workspace, WebSockets, deterministic schedule-risk analysis |
| **[DeepLearning-BrainTumor-Classifier](https://github.com/kaldlabs/DeepLearning-BrainTumor-Classifier)** | Medical Vision | Fine-tuned Xception MRI tumor classifier (**99.4% test accuracy** on 656 scans) + React & Flask inference UI |
| **[kietdo-portfolio](https://github.com/kaldlabs/kietdo-portfolio)** | WebGL & Portfolio | Next.js 15 + WebGL Fluid Silk generative art portfolio ([Live Site](https://kaldlabs.github.io/kietdo-portfolio/)) |

---

## Core Technical Stack

- **Languages:** Python, TypeScript / JavaScript, SQL, Java
- **AI / ML & NLP:** PyTorch, TensorFlow, Hugging Face, LangGraph, LangChain, Vercel AI SDK, OpenCV, YOLOv8
- **Inference & Retrieval:** vLLM, SGLang, Ollama, Qdrant, ChromaDB, `BAAI/bge-m3`, `faster-whisper`
- **Applications:** FastAPI, NestJS, Next.js, React, Flask, Tailwind CSS
- **Data & Infrastructure:** PostgreSQL, Redis, Docker, Proxmox VE, CUDA, JupyterHub, MLflow
