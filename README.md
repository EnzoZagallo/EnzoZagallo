## Enzo Vieira Lourenço

Economics student (B.Sc., Goethe University Frankfurt, graduating 2027) and working student in Finance & IT at a BaFin-supervised broker in Frankfurt, building toward **cloud architecture for financial services**.

I work on the platform side: identity, endpoints, automation and AI governance at work, and the data, billing and ML workloads that run on such platforms in my own projects.

---

### At work

The code is private, so here is the scope:

- **Identity & cloud:** Microsoft Entra ID, Azure and Dataverse administration; MFA in new-employee onboarding; the company GitHub organisation
- **Endpoints & data:** device patching with Intune; compliant data sanitisation of retired hardware
- **Automation:** SharePoint intranet and IT help-desk portal, Power Automate workflows, Python scripts for ticket handling
- **Cloud development:** a company web game on Firebase (React, Node.js, Firestore, Cloud Functions) with MFA-protected admin access
- **AI governance:** administering Claude and MCP tooling, assessing MCP tools for security and operational risk, co-authoring internal IT and AI guidelines; preparing internal AI enablement sessions for colleagues

---

### Projects

| Project | What it shows | Stack | Status |
|---|---|---|---|
| **TallyLink** *(private, hackathon)* | Backend of a booking and video-call platform for paid expert calls: billing engine in integer cents with an append-only ledger and post-call reconciliation, contract-first REST + WebSocket APIs, isolated AI service for transcription and scorecards. 466 backend tests, 100% coverage on money and presence logic | Python, FastAPI, PostgreSQL 16, WebSockets, OpenAPI/AsyncAPI, LLM APIs | Closed pilot |
| [**credit-risk-pd-model**](https://github.com/EnzoZagallo/credit-risk-pd-model) | Probability of default on 307,511 Home Credit applications (CRISP-DM). EDA and leakage-safe preparation done; gender excluded as a predictor and kept for fairness testing | Python, pandas, scikit-learn | In progress: WoE scorecard, LightGBM + SHAP, IFRS 9 ECL |
| [**financial-etl**](https://github.com/EnzoZagallo/financial-etl) | Market (Yahoo Finance) and macro (FRED) data into a 4-table PostgreSQL schema with idempotent upserts; returns, moving averages, RSI, volatility. 29 pytest tests | Python, PostgreSQL, Apache Airflow, Docker Compose | v1.0.0; CI and Azure deployment next |
| [**aws-terraform-s3**](https://github.com/EnzoZagallo/aws-terraform-s3) | Reusable module for a secure-by-default S3 bucket: public-access block, versioning, validated inputs | Terraform, AWS, LocalStack | In progress |
| [**neural-network-numpy**](https://github.com/EnzoZagallo/neural-network-numpy) | Feed-forward network from scratch: He init, backpropagation, softmax + cross-entropy, SGD | Python, NumPy | v1.0.0 |
| [**algorithmic-game-theory**](https://github.com/EnzoZagallo/algorithmic-game-theory) | Backward induction with memoisation, best responses, dominance elimination, pure Nash equilibria | Python | Ongoing (WS 26/27) |

---

### Stack

- **Cloud & infrastructure:** Azure · GCP / Firebase · AWS · Terraform · Docker · Kubernetes (LFS158) · Apache Airflow
- **Identity & security:** Entra ID · MFA · Intune · GitHub organisation admin · secret scanning
- **Backend & data:** Python · FastAPI · PostgreSQL · SQL · REST · WebSockets · pandas · NumPy · scikit-learn
- **Automation:** Power Automate · Power Apps · Dataverse · SharePoint · Excel Power Query
- **Applied AI:** LLM APIs · Claude Code (skills, hooks, plugins) · Model Context Protocol (MCP)

---

### Currently working towards

- **Cloud architecture:** AWS Solutions Architect – Associate
- **Credit risk:** WoE scorecard and LightGBM challenger in credit-risk-pd-model
- **FinTech regulation:** DORA and ICT risk in financial services
- **Later:** quantitative finance

---

### Certifications

Introduction to Kubernetes (LFS158, The Linux Foundation) · Bloomberg Finance Fundamentals · Anthropic AI Fluency, Claude Code in Action · Kaggle Python, Pandas, Intro to Machine Learning

### Languages

Portuguese (native) · English (C2) · German (C2) · Spanish (B1)

### Contact

[LinkedIn](https://www.linkedin.com/in/enzovilou) · [enzozagallovieira@gmail.com](mailto:enzozagallovieira@gmail.com)
