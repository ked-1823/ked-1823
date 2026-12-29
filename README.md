<div align="center">

<a href="https://kedar-mane.vercel.app">
  <img src="./assets/hero-banner.svg" alt="Kedar Mane — AI Executive Engineer, AI/ML &amp; GenAI Developer" width="100%" />
</a>

<br />

<p align="center">
  <a href="https://kedar-mane.vercel.app"><img src="https://img.shields.io/badge/Portfolio-kedar--mane.vercel.app-0F172A?style=flat-square&logo=vercel&logoColor=38BDF8" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/kedarmane18/"><img src="https://img.shields.io/badge/LinkedIn-kedarmane18-0F172A?style=flat-square&logo=linkedin&logoColor=70A5FD" alt="LinkedIn" /></a>
  <a href="https://leetcode.com/u/kedar1823/"><img src="https://img.shields.io/badge/LeetCode-320_Solved-0F172A?style=flat-square&logo=leetcode&logoColor=F59E0B" alt="LeetCode" /></a>
  <a href="https://huggingface.co/kedar18"><img src="https://img.shields.io/badge/Hugging_Face-kedar18-0F172A?style=flat-square&logo=huggingface&logoColor=FACC15" alt="Hugging Face" /></a>
  <a href="https://github.com/ked-1823"><img src="https://img.shields.io/badge/GitHub-ked--1823-0F172A?style=flat-square&logo=github&logoColor=E2E8F0" alt="GitHub" /></a>
  <a href="mailto:manekedar287@gmail.com"><img src="https://img.shields.io/badge/Email-manekedar287%40gmail.com-0F172A?style=flat-square&logo=gmail&logoColor=34D399" alt="Email" /></a>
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
<summary><strong>Inspect Detailed Experience Briefing — EDWPL Exposure &amp; Null Class Internship</strong></summary>

<br />

- **AI Executive — Electronics Devices Worldwide Pvt. Ltd. (EDWPL)** *(Nov 2026 – Present)*
  - *Current role focused on domain immersion and exploratory AI workflow analysis (active exposure areas, not deployed production AI claims).*
  - Studying industrial manufacturing and shop-floor processes, including mechanical and electrical work-in-progress (WIP) tracking.
  - Gaining domain exposure to industrial welding systems (**TIG**, **MIG**, **ATIG**), **Sigmaweld Alex AC/DC** power sources, and **WeldWeb IoT**.
  - Exploring opportunities for predictive analytics, business intelligence dashboards, and AI-powered technical enquiry workflows.
- **Data Science Intern — Null Class** *(Aug – Sep 2025)*
  - Built applied machine learning and computer vision pipelines for **Age Detection**, **Car Color Classification**, and **Speech Emotion Recognition**.
  - Executed dataset preprocessing, audio/image feature extraction, model training, and evaluation using **Python**, **TensorFlow**, **Keras**, **Scikit-learn**, and **OpenCV**.
  - Speech Emotion Recognition achieved approximately **80%** evaluation performance.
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

> Six engineering missions selected from public repositories and model deployments — focused on grounded retrieval, safety guardrails, from-scratch model training, ML systems, and computer vision.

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

---

### `MISSION 04` · LifeScreen Analytics — Behavioral Risk Intelligence
**Class:** End-to-End Applied ML &nbsp;|&nbsp; **Repo:** [`ked-1823/LifeScreen-Analytics`](https://github.com/ked-1823/LifeScreen-Analytics) &nbsp;|&nbsp; **Demo:** [Streamlit App](https://lifescreen-analytics.streamlit.app/)

- **Problem:** Translating multi-factor daily smartphone behavior into interpretable addiction risk assessments and habit benchmarks.
- **Built:** Evaluated Logistic Regression, Decision Tree, and **Random Forest** models on a 7,500-row smartphone usage dataset, deploying the best model inside an interactive `Streamlit` and `Plotly` dashboard comparing user inputs against population averages across Low, Moderate, and High risk tiers.
- **Stack:** `Python` `Scikit-learn` `Random Forest` `Pandas` `NumPy` `Plotly` `Streamlit` `Joblib`

---

### `MISSION 05` · Mental Health Emotion Detection API &amp; Space
**Class:** Fine-Tuned NLP Deployment &nbsp;|&nbsp; **Repo:** [`ked-1823/text-identification-fastapi-project`](https://github.com/ked-1823/text-identification-fastapi-project) &nbsp;|&nbsp; **Live:** [HF Gradio Space](https://huggingface.co/spaces/kedar18/distil-bert-model) · [Render API Docs](https://text-identification-fastapi-project.onrender.com/docs)

- **Problem:** Classifying text across mental-health risk states (`Normal`, `Depression`, `Suicidal`, `Anxiety`) with confidence scores and alert thresholds.
- **Built:** Fine-tuned `DistilBertForSequenceClassification`, exposed a `FastAPI` `POST /predict` endpoint returning per-class probabilities and high-confidence suicidal alert flags, evaluated with `classification_report`, and shipped a `Gradio` UI on Hugging Face Spaces alongside a Render API deployment.
- **Stack:** `Python` `PyTorch` `DistilBERT` `Hugging Face Transformers` `FastAPI` `Uvicorn` `Gradio` `Scikit-learn` `Render` `HF Spaces`

---

### `MISSION 06` · Computer Vision Detection Suite
**Class:** Real-Time Vision &amp; Analytics &nbsp;|&nbsp; **Repos:** [`ked-1823/car_color_detection`](https://github.com/ked-1823/car_color_detection) · [`ked-1823/Senior-Citizen-Detector`](https://github.com/ked-1823/Senior-Citizen-Detector)

- **Problem:** Automating vehicle color differentiation, people counting, and demographic attribute detection across images and video streams.
- **Built:** Implemented a `YOLOv8` + `OpenCV` vehicle and person detector with color-coded bounding boxes and Tkinter GUI (`car_color_detection`), alongside an `OpenCV` + `Keras` CNN video analyzer (`Senior-Citizen-Detector`) that predicts age/gender (`83.76%` gender accuracy) and logs senior citizens (aged 60+) to CSV.
- **Stack:** `Python` `OpenCV` `YOLOv8 (Ultralytics)` `TensorFlow` `Keras` `Pillow` `Tkinter`

<details>
<summary><strong>Archive · Additional Verified Engineering Repositories</strong></summary>

<br />

| Repository | Focus | Core Stack |
| :--- | :--- | :--- |
| [`agentic-multi-channel-onboarding-system`](https://github.com/ked-1823/agentic-multi-channel-onboarding-system) | 6-agent modular lead ingestion, reconciliation, scoring &amp; unit tests | `Python` `JSON State` `Unit Tests` |
| [`langchain-movie-recommendation`](https://github.com/ked-1823/langchain-movie-recommendation) | LLM movie recommender with structured prompt templates | `Python` `LangChain` `OpenRouter` `Streamlit` |
| [`emotion-detection-from-speech`](https://github.com/ked-1823/emotion-detection-from-speech) | Audio spectrogram &amp; MFCC CNN classifier (`~80%` eval perf) | `Python` `TensorFlow` `Keras` `Librosa` `Streamlit` |
| [`Extremist_detection`](https://github.com/ked-1823/Extremist_detection) | GRU neural text classifier served via Flask web app | `Python` `TensorFlow` `GRU` `Flask` |
| [`my_portfolio`](https://github.com/ked-1823/my_portfolio) | Personal portfolio &amp; MDX project case studies ([Live](https://kedar-mane.vercel.app)) | `Next.js 16` `React 19` `TypeScript` `Tailwind CSS` |

</details>

<img src="./assets/divider.svg" alt="" width="100%" />

## 04 · Quest Log & Current Mission

| Quest ID | Active Objective | Status |
| :--- | :--- | :--- |
| `Q-01` | Building practical RAG applications with reliable chunking, metadata filtering &amp; grounding | `In Progress` |
| `Q-02` | Exploring agentic AI architectures, tool routing, evaluation harnesses &amp; safety guardrails | `In Progress` |
| `Q-03` | Leveling up production backend engineering (`FastAPI`, REST APIs, testing &amp; `Docker`) | `Active` |
| `Q-04` | Exploring industrial AI, shop-floor workflows &amp; predictive analytics applications (EDWPL) | `Active Exposure` |
| `Q-05` | Strengthening system design and Data Structures &amp; Algorithms while shipping real software | `Ongoing` |

> **Current Engineering Mission:** Advancing toward a high-ownership **AI/ML &amp; Software Engineer** profile focused on **LLM engineering**, **RAG systems**, **agentic AI**, **applied machine learning**, **production backend systems**, and **industrial predictive analytics**.

<img src="./assets/divider.svg" alt="" width="100%" />

## 05 · Achievements & Live Telemetry

<div align="center">
  <img src="./assets/achievements-console.svg" alt="Verified Achievements Console" width="100%" />
</div>

<br />

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=ked-1823&theme=tokyonight" alt="Kedar Mane GitHub Profile Summary and 1-Year Contribution Graph" width="820" />
</div>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=ked-1823&theme=tokyonight" alt="GitHub Stats" width="405" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=ked-1823&theme=tokyonight" alt="Top Languages by Repository" width="405" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=ked-1823&disable_animations=true&background=1a1b27&border=2a2d42&ring=70a5fd&fire=bf91f3&currStreakLabel=38bdae&sideLabels=94a3b8&currStreakNum=f8fafc&sideNums=f8fafc&dates=64748b" alt="GitHub Contribution Streak" width="465" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=ked-1823&theme=tokyonight&utcOffset=5.5" alt="Commit Activity by Time (IST)" width="340" />
</p>

<div align="center">
  <a href="https://leetcode.com/u/kedar1823/">
    <img src="https://leetcard.jacoblin.cool/kedar1823?theme=dark&font=baloo&ext=heatmap&animations=false" alt="LeetCode Stats and 52-Week Activity Heatmap" width="540" />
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
