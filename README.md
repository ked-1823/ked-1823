<div align="center">

<a href="https://kedar-mane.vercel.app">
  <img src="./assets/hero-banner.svg" alt="Kedar Mane — AI Executive Engineer, AI/ML &amp; GenAI Developer" width="100%" />
</a>

<br />

<p align="center">
  <a href="https://kedar-mane.vercel.app"><img src="https://img.shields.io/badge/Portfolio-kedar--mane.vercel.app-F1F5F9?style=flat-square&logo=vercel&logoColor=0284C7" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/kedarmane18/"><img src="https://img.shields.io/badge/LinkedIn-kedarmane18-F1F5F9?style=flat-square&logo=linkedin&logoColor=2563EB" alt="LinkedIn" /></a>
  <a href="https://leetcode.com/u/kedar1823/"><img src="https://img.shields.io/badge/LeetCode-320_Solved-F1F5F9?style=flat-square&logo=leetcode&logoColor=D97706" alt="LeetCode" /></a>
  <a href="https://huggingface.co/kedar18"><img src="https://img.shields.io/badge/Hugging_Face-kedar18-F1F5F9?style=flat-square&logo=huggingface&logoColor=CA8A04" alt="Hugging Face" /></a>
  <a href="https://github.com/ked-1823"><img src="https://img.shields.io/badge/GitHub-ked--1823-F1F5F9?style=flat-square&logo=github&logoColor=0F172A" alt="GitHub" /></a>
  <a href="mailto:manekedar287@gmail.com"><img src="https://img.shields.io/badge/Email-manekedar287%40gmail.com-F1F5F9?style=flat-square&logo=gmail&logoColor=059669" alt="Email" /></a>
</p>

<p align="center">
  <sub>
    <a href="#01--character-profile--experience">Character Profile</a> &nbsp;·&nbsp;
    <a href="#02--technical-skill-tree">Skill Tree</a> &nbsp;·&nbsp;
    <a href="#03--mission-log--featured-projects">Featured Missions</a> &nbsp;·&nbsp;
    <a href="#04--quest-log--current-mission">Quest Log</a> &nbsp;·&nbsp;
    <a href="#05--achievements--live-telemetry">Live Telemetry</a>
  </sub>
</p>

</div>

<img src="./assets/divider.svg" alt="" width="100%" />

## 01 · Character Profile & Experience

<div align="center">
  <img src="./assets/character-profile.svg" alt="Kedar Mane Character Profile and Professional Experience" width="100%" />
</div>

<details>
<summary><strong>Inspect Detailed Experience Briefing — EDWPL Exposure &amp; USK Internship</strong></summary>

<br />

- **AI Executive — Electronics Devices Worldwide Pvt. Ltd. (EDWPL)** *(Nov 2026 – Present)*
  - *Current role focused on domain immersion and exploratory AI workflow analysis (active exposure areas, not deployed production AI claims).*
  - Studying industrial manufacturing and shop-floor processes, including mechanical and electrical work-in-progress (WIP) tracking.
  - Gaining domain exposure to industrial welding systems (**TIG**, **MIG**, **ATIG**), **Sigmaweld Alex AC/DC** power sources, and **WeldWeb IoT**.
  - Exploring opportunities for predictive analytics, business intelligence dashboards, and AI-powered technical enquiry workflows.
- **Backend Developer Intern — Udyog Suvidha Kendra (USK)** *(Oct – Nov 2026)*
  - Developing backend services and RESTful APIs for practical applications.
  - Working with databases, SQL queries, and backend integrations.
  - Testing and debugging APIs while writing secure, maintainable code.
  - Collaborating with frontend developers and using Git for reliable delivery.
- **Education**: **B.Tech in Information Technology**, St. John College of Engineering and Management, Mumbai University *(Expected 2027)* · **Palghar, Maharashtra, India**.

</details>

<img src="./assets/divider.svg" alt="" width="100%" />

## 02 · Technical Skill Tree

<div align="center">
  <img src="./assets/skill-tree.svg" alt="Technical Skill Tree across GenAI, ML, Backend, Computer Vision, CS, and Deployment" width="100%" />
</div>

<details>
<summary><strong>Expand Verified Capability Matrix by Engineering Domain</strong></summary>

<br />

| Domain | Verified Technologies &amp; Engineering Capabilities |
| :--- | :--- |
| **Generative AI &amp; LLMs** | Large Language Models, Retrieval-Augmented Generation (RAG), LangChain, ChromaDB, FAISS, Vector Embeddings, Semantic Search, Prompt Engineering, OpenRouter API, Hugging Face Transformers, AI Assistants &amp; Agentic Workflows |
| **Machine Learning &amp; Data Science** | Scikit-learn, TensorFlow, Keras, PyTorch, Pandas, NumPy, Data Preprocessing, Feature Engineering, Model Evaluation, Data Visualization (Plotly, Matplotlib) |
| **Backend &amp; App Development** | FastAPI, Flask, REST APIs, React, Next.js, Streamlit, Gradio, MySQL, Pytest |
| **Computer Vision &amp; Audio** | OpenCV, YOLOv8 (Ultralytics), Image Classification, Object Detection, Deep Learning (CNNs), Speech Feature Extraction (Librosa / MFCCs) |
| **Programming &amp; CS Core** | Python, JavaScript, TypeScript, SQL, Data Structures &amp; Algorithms (320 LeetCode), Object-Oriented Programming |
| **Deployment &amp; Dev Tooling** | Git &amp; GitHub, Docker, Vercel, Render, Hugging Face Spaces, Jupyter Notebook, Google Colab |

</details>

<img src="./assets/divider.svg" alt="" width="100%" />

## 03 · Mission Log — Featured Projects

> Three engineering missions selected from public repositories and model deployments — focused on grounded retrieval, safety guardrails, and from-scratch language model training.

### `MISSION 01` · RAG Personal Knowledge Assistant
**Class:** Full-Stack GenAI &amp; Vector Retrieval &nbsp;|&nbsp; **Repo:** [`ked-1823/rag-personal-knowledge-assistant`](https://github.com/ked-1823/rag-personal-knowledge-assistant) &nbsp;|&nbsp; **Live:** [Vercel App](https://rag-personal-knowledge-assistant.vercel.app)

- **Problem:** General LLMs lack access to private PDF documents and risk fabricating answers without grounded retrieval.
- **Built:** Full-stack RAG system that parses PDFs, chunks text, creates `text-embedding-3-small` embeddings via OpenRouter, stores per-session vectors in `ChromaDB`, retrieves top-k context (`k=10`), and generates source-cited responses with bounded conversation memory through a `FastAPI` backend and `Next.js` frontend (`Dockerfile` included).
- **Stack:** `Python` `FastAPI` `LangChain` `ChromaDB` `OpenRouter API` `Next.js` `React` `TypeScript` `Tailwind CSS` `Docker`

<details>
<summary>Architecture Trace</summary>

```text
PDF Upload -> Text Extraction -> Chunking -> OpenRouter Embeddings -> ChromaDB (Session Index)
                                                                              │
Next.js UI <- FastAPI /chat <- OpenRouter LLM (Grounded Prompt) <- Top-K Similarity Retrieval
```

</details>

---

### `MISSION 02` · Aster &amp; Row AI Support Agent
**Class:** Reliability-Focused RAG &amp; Guardrails &nbsp;|&nbsp; **Repo:** [`ked-1823/aster-row-support-agent`](https://github.com/ked-1823/aster-row-support-agent)

- **Problem:** Support agents must answer strictly from authoritative policies, resist prompt injection, and safeguard internal or missing order records.
- **Built:** Modular support agent using heading-aware Markdown chunking, in-memory `FAISS` similarity search with minimum score filtering (`>= 0.45`), active-document precedence rules, read-only `orders.json` lookup, prompt-injection guardrails, `Streamlit` chat interface, `pytest` regression suite, and an automated evaluation runner.
- **Stack:** `Python 3.11` `FAISS` `OpenRouter API` `OpenAI SDK` `Streamlit` `Pydantic` `PyYAML` `Pytest`

---

### `MISSION 03` · TrainAI Essays — Custom Small Language Model
**Class:** From-Scratch LLM Pretraining &nbsp;|&nbsp; **Model Hub:** [`kedar18/trainai-essays`](https://huggingface.co/kedar18/trainai-essays) *(Hugging Face)*

- **Problem:** Exploring language model pretraining mechanics directly—beyond API orchestration—by training a causal transformer from scratch.
- **Built:** Trained and exported a **5.3M-parameter** (`5,310,720` float32 weights in `safetensors`) `LlamaForCausalLM` base text-completion model (`4` layers, `4` attention heads, `256` hidden dim, `256` context length, `8,192`-token byte-level BPE tokenizer) trained for **1,862 steps** to a best validation loss of **2.8390**.
- **Stack:** `PyTorch` `LlamaForCausalLM` `Hugging Face Transformers` `Safetensors` `Byte-Level BPE`

<img src="./assets/divider.svg" alt="" width="100%" />

## 04 · Quest Log & Current Mission

| Quest ID | Active Objective | Status |
| :--- | :--- | :--- |
| `Q-01` | Building practical RAG applications with reliable chunking, metadata filtering &amp; grounding | `In Progress` |
| `Q-02` | Exploring agentic AI architectures, tool routing, evaluation harnesses &amp; safety guardrails | `In Progress` |
| `Q-03` | Leveling up production backend engineering (`FastAPI`, REST APIs, testing &amp; `Docker`) | `Active` |

> **Current Engineering Mission:** Advancing toward a high-ownership **AI/ML &amp; Software Engineer** profile focused on **LLM engineering**, **RAG systems**, **agentic AI**, **applied machine learning**, **production backend systems**, and **industrial predictive analytics**.

<img src="./assets/divider.svg" alt="" width="100%" />

## 05 · Achievements & Live Telemetry

<div align="center">
  <img src="./assets/achievements-console.svg" alt="Verified Achievements Console" width="100%" />
</div>

<br />

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=ked-1823&theme=default" alt="Kedar Mane GitHub Profile Summary and 1-Year Contribution Graph" width="820" />
</div>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=ked-1823&theme=default" alt="GitHub Stats" width="405" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=ked-1823&theme=default" alt="Top Languages by Repository" width="405" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=ked-1823&disable_animations=true&background=f8fafc&border=cbd5e1&ring=2563eb&fire=7c3aed&currStreakLabel=059669&sideLabels=475569&currStreakNum=0f172a&sideNums=0f172a&dates=64748b" alt="GitHub Contribution Streak" width="465" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=ked-1823&theme=default&utcOffset=5.5" alt="Commit Activity by Time (IST)" width="340" />
</p>

<div align="center">
  <a href="https://leetcode.com/u/kedar1823/">
    <img src="https://leetcard.jacoblin.cool/kedar1823?theme=light&font=baloo&ext=heatmap&animations=false" alt="LeetCode Stats and 52-Week Activity Heatmap" width="540" />
  </a>
</div>

<details>
<summary><strong>Certifications &amp; Verified Credentials</strong></summary>

<br />

- **Machine Learning with Python** — freeCodeCamp ([Verify](https://www.freecodecamp.org/certification/kedarmane/machine-learning-with-python-v7))
- **Machine Learning with Python (Level 1)** — IBM Cognitive Class ([Credly Badge](https://www.credly.com/badges/ac0a529a-756d-4513-a098-121174b58e87/linked_in_profile))
- **Data Analysis with Python** — IBM Cognitive Class ([Verify](https://courses.cognitiveclass.ai/certificates/ab3578492ebd43179157ea9c87dc80c8))
- **AI-ML Google Workshop Participant** — Eduskill

</details>

<img src="./assets/divider.svg" alt="" width="100%" />

<div align="center">

### `COMMS // CONNECT`

**Palghar, Maharashtra, India** &nbsp;·&nbsp; **B.Tech IT ('27)** &nbsp;·&nbsp; **AI Executive @ EDWPL**

[Portfolio](https://kedar-mane.vercel.app) &nbsp;·&nbsp; [GitHub](https://github.com/ked-1823) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/kedarmane18/) &nbsp;·&nbsp; [LeetCode](https://leetcode.com/u/kedar1823/) &nbsp;·&nbsp; [Hugging Face](https://huggingface.co/kedar18) &nbsp;·&nbsp; [manekedar287@gmail.com](mailto:manekedar287@gmail.com)

</div>
