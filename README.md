<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:8b5cf6&section=header&height=140&animation=fadeIn" width="100%" alt="" />

<img src="photo.jpg" width="130" alt="Shruti Thakkar" />

# Shruti Thakkar

AI/ML Engineer · Healthcare AI · Bengaluru, India

<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=500&size=18&duration=3200&pause=900&color=8B5CF6&vCenter=true&width=560&height=32&lines=Production+ECG+inference+on+AWS;RAG+clinical+decision+support%2C+100%25+local;Human-in-the-loop+agentic+AI+with+LangGraph;Multimodal+chest+X-ray+%2B+report+models" alt="Typing intro" />

<img src="https://komarev.com/ghpvc/?username=shruti353&style=flat-square&color=1a1a1a&label=profile+views" alt="Profile views" />

---

#### About

AI/ML engineer at **Neurosynaptic** building healthcare AI that runs in real hospitals. I own models end to end: from model selection and training to inference services, async pipelines, CI/CD and cloud deployment on AWS. M.Sc. in Data Science from Alliance University.

---

#### Experience

**AI/ML Engineer · Neurosynaptic Communications** · Jul 2026 – Present

Designed and deployed a production ECG inference platform used in a hospital.

- **Inference service** - FastAPI + PyTorch microservice serving a ResNet1D multilabel ECG model, isolated via pure-function design
- **Scalability** - Gunicorn multi-process workers for CPU-bound inference (~3–4 s/request); each worker loads the model once at startup
- **Async pipeline** - Redis Streams job queue, PostgreSQL state and S3 clinical PDFs; HMAC-SHA256 signed webhooks with exponential backoff and a reaper worker for fault recovery
- **Cloud** - multi-stage Docker builds on AWS EC2 Spot + ALB + ASG with health checks, auto-recovery and IAM role-based ECR access (zero hardcoded credentials)
- **CI/CD** - GitHub Actions pipeline for Docker build, ECR push and EC2 deploy on every staging merge
- **Ownership** - Git branching (issue → feat → dev → staging) and a monorepo with CODEOWNERS isolation

**AI Engineer Intern · Neurosynaptic Communications** · Apr 2026 – Jul 2026

- **AI Nurse Assistant** - RAG clinical decision-support assistant indexing 10,000+ consultations (19 fields, incl. 6 vitals) as 768-dim embeddings in Qdrant
- **Clinical workflow** - 2-stage FastAPI flow: Qwen3-14B asks 3–6 follow-up questions, then returns a 6-field JSON assessment from the top-5 cases above a 0.70 similarity threshold
- **Privacy & safety** - runs 100% locally (Ollama + Qdrant), LOW-confidence referral fallback, JSON-schema validation, Docker and 15 pytest tests

**AI Research Intern · CoE in Computer Vision, Alliance University** · Feb 2026 – Apr 2026

- **Multimodal learning** - fused chest X-rays and radiology reports for 14 thoracic disease categories on ~20K MIMIC-CXR-JPG images
- **Benchmarking** - DenseNet-121, ResNet-50, BioClinicalBERT and LSTM across 12 fusion configurations; best model reached **0.997 test AUC** and **0.964 F1** (paper under review)

---

#### Now

- Open to **AI/ML and LLM engineering roles** (Bengaluru or remote)
- Building [FlowPilot AI](https://github.com/shruti353/flowpilot-ai) - human-in-the-loop agentic workflow automation

#### Stack

<img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,sklearn,fastapi,docker,aws,gcp,postgres,redis,githubactions,git&theme=dark&perline=12" alt="Stack icons" />

`Python` `PyTorch` `TensorFlow` `scikit-learn` `LangGraph` `LangChain` `MCP` `Hugging Face` `Ollama` `Qdrant` `FAISS` `FastAPI` `Gunicorn` `Redis Streams` `PostgreSQL` `Docker` `GitHub Actions` `MLflow` `n8n` `AWS (EC2, ECR, S3, ALB, ASG, IAM)` `GCP`

#### Selected Work

| Project | What it is | Stack |
|---|---|---|
| [FlowPilot AI](https://github.com/shruti353/flowpilot-ai) | Human-in-the-loop agent: natural-language requests → validated multi-action plans → approval → execution, with retry, partial-failure recovery and duplicate-send protection. 288 passing tests | LangGraph, FastAPI, React, Ollama, n8n, Docker |
| ECG Inference Platform *(work, private)* | Production ResNet1D ECG inference with async Redis Streams pipeline on AWS | PyTorch, FastAPI, Gunicorn, Redis, PostgreSQL, AWS |
| AI Nurse Assistant *(work, private)* | Local RAG clinical decision support over 10,000+ consultations | Qdrant, Ollama, Qwen3-14B, FastAPI |
| Multimodal Chest X-ray Classification *(research)* | X-ray + radiology report fusion, 0.997 AUC across 14 disease categories | PyTorch, DenseNet, BioClinicalBERT |

→ [View all repositories](https://github.com/shruti353?tab=repositories)

#### Links

<a href="https://www.linkedin.com/in/shruti-thakkar-8522b8259/"><img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" width="22" alt="LinkedIn" /></a>&nbsp;&nbsp;&nbsp;<a href="mailto:shrutithakkar72@gmail.com"><img src="https://cdn.simpleicons.org/gmail/EA4335" width="22" alt="Email" /></a>

---

#### GitHub Stats

<img src="https://streak-stats.demolab.com?user=shruti353&hide_border=true&background=0d1117&ring=8b5cf6&fire=8b5cf6&currStreakLabel=e6edf3&sideLabels=8b949e&currStreakNum=e6edf3&sideNums=8b949e&dates=484f58" width="100%" alt="GitHub Streak" />

<img src="profile-summary-card-output/github_dark/1-repos-per-language.svg" width="32%" alt="Repos per language" />
<img src="profile-summary-card-output/github_dark/3-stats.svg" width="32%" alt="GitHub stats" />
<img src="profile-summary-card-output/github_dark/2-most-commit-language.svg" width="32%" alt="Most commit language" />

#### Contribution Snake

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/shruti353/shruti353/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/shruti353/shruti353/output/github-contribution-grid-snake.svg" />
  <img alt="github-snake" src="https://raw.githubusercontent.com/shruti353/shruti353/output/github-contribution-grid-snake.svg" />
</picture>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8b5cf6,100:0d1117&section=footer&height=90" width="100%" alt="" />
