## 🛠️ About Me

Hi there 👋 I'm a Cloud Engineer & SRE with 10+ years across network engineering, cloud infrastructure, and reliability, including lead and staff roles. I'm extending that work into AI/ML platforms and infrastructure: making models and agents run reliably, securely, and cost-effectively in production.

I write technical deep dives, hands-on implementation guides, CLI helper scripts, and architecture diagrams covering cloud, Kubernetes, MLOps, and AI runtimes.

📂 **Portfolio:** [blog.jennasrunbooks.com/page/projects](https://blog.jennasrunbooks.com/page/projects)

---

## 🚀 Featured Projects

| Project | What it does | Links |
| :--- | :--- | :--- |
| **ConsoleTrack** | Catches out-of-band AWS changes, links them to EKS incidents, and triages with a read-only AI agent over two MCP servers. One evaluated auto-fix behind a validator, dry run, and rollback. | [Demo](https://consoletrack-demo.jennasrunbooks.com) · [Video](https://youtu.be/dhfp_0nMhyo) · [Article](https://blog.jennasrunbooks.com/defending-an-mcp-server-against-prompt-injection-through-cloudtrail) · [Repo](https://github.com/jennasrunbooks/consoletrack) |
| **FaultTrack** | Classifies microservice faults (CPU, memory, disk, socket, network delay, packet loss) from metrics, with leakage-safe grouped evaluation and a cross-system generalization check. | [Live API](https://faulttrack.jennasrunbooks.com/docs) · [Article](https://blog.jennasrunbooks.com/evaluation-isn-t-one-number-lessons-from-a-microservice-fault-classifier) · [Repo](https://github.com/jennasrunbooks/faulttrack) |
| **PathTrack** | Predicts a speed test's final throughput from its first 1–3 seconds, and says when the test can stop early. 21% median error after 1 second vs 37% for the speed so far, on public M-Lab data. Served with ONNX Runtime on AWS Lambda. | [Live API](https://pathtrack.jennasrunbooks.com/docs) · [Results](https://pathtrack.jennasrunbooks.com) · [Article](https://blog.jennasrunbooks.com/an-xgboost-model-on-aws-lambda-without-xgboost-onnx-on-arm64) · [Repo](https://github.com/jennasrunbooks/pathtrack) |

**Earlier work**

| Project | What it does | Links |
| :--- | :--- | :--- |
| **terraform-azuread-users** | Terraform module for managing Azure AD users, published on the Terraform Registry | [Repo](https://github.com/jksprattler/terraform-azuread-users) · [Registry](https://registry.terraform.io/modules/jksprattler/users/azuread/latest) |
| **azure-security** | Azure AD security and RBAC tutorials, with a two-part video series (1.3K+ views on part 1) | [Repo](https://github.com/jksprattler/azure-security) · [Part 1](https://youtu.be/nVf5pYGeNTc) · [Part 2](https://youtu.be/cIqvYL9burQ) |
| **aws-security** | AWS security scripts and demos, including a Lambda + SES + Boto3 + Terraform IAM password-expiry notifier (my most-read post, 1.7K+ views; featured in weekly.tf #122) | [Repo](https://github.com/jksprattler/aws-security) · [Article](https://blog.jennasrunbooks.com/aws-lambda-function-iam-user-password-expiry-notice-ses-boto3-terraform) |

---

## ✍️ Recent Writing

- [An XGBoost Model on AWS Lambda Without XGBoost: ONNX on arm64](https://blog.jennasrunbooks.com/an-xgboost-model-on-aws-lambda-without-xgboost-onnx-on-arm64)
- [An SRE reads the MCP spec for trust boundaries, and passes the MCPA](https://blog.jennasrunbooks.com/an-sre-reads-the-mcp-spec-for-trust-boundaries-and-passes-the-mcpa)
- [MCP tool errors vs protocol errors and what my agent actually sees](https://blog.jennasrunbooks.com/mcp-tool-errors-vs-protocol-errors-and-what-my-agent-actually-sees)
  
---

## 📌 Writing & Focus Areas


| Topic | Focus Areas |
| :--- | :--- |
| **1. AI Infra & Platform** | Model serving and inference (ONNX, serverless), Kubernetes, compute and runtimes, GPU scheduling |
| **2. MLOps & Reliability** | Terraform IaC, CI/CD, observability, FinOps, security (incl. AI agents and MCP), model evaluation |
| **3. Cloud Architectures** | Multi-cloud system design and service mappings (AWS, Azure, GCP), cross-cloud data and ML pipelines, managed vs self-hosted AI |
| **4. DevEx** | CLI tools and scripts, local environments, agentic workflows (Claude Code, guardrail hooks, MCP) |

---

## 📜 Certifications & Recognition

[![CKA](https://img.shields.io/badge/CKA-Certified_Kubernetes_Administrator-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://www.credly.com/badges/b088a213-3e73-4720-bc09-2bc5744ed413/public_url)
[![MCPA](https://img.shields.io/badge/MCPA-Model_Context_Protocol_Associate-8B8FFF?style=for-the-badge&labelColor=000000&logo=modelcontextprotocol&logoColor=white)](https://www.credly.com/badges/de7fd1ec-6eb2-49be-9a73-10805e224574/public_url)
[![Terraform Associate](https://img.shields.io/badge/Terraform_Associate-003-844FBA?style=for-the-badge&logo=terraform&logoColor=white)](https://www.credly.com/badges/50f661cc-e6d7-41ab-b249-90a45578b040/public_url)

- ✅ [DataTalks.Club AI Dev Tools Zoomcamp (2026)](https://certificate.datatalks.club/ai-dev-tools/2026/0c3c3b02081c81271e90025a09b7cdcfa09e3a3a.pdf)
- 🔄 DataTalks.Club ML Zoomcamp (fall 2026 cohort)
- 🔄 In progress: AWS Certified Machine Learning Engineer – Associate
- 📰 Featured twice in weekly.tf:
  - [Issue #112](https://www.weekly.tf/p/issue-112-localstack-styra-hands-on-workshop-what-is-terraform-silence-refreshing-state-demystify-te): [Silence Refreshing State: Highlight Changes in GitHub Actions Terraform Plan Output](https://blog.jennasrunbooks.com/silence-refreshing-state-highlight-changes-in-github-actions-terraform-plan-output)
  - [Issue #122](https://www.weekly.tf/p/issue-122-migrating-from-terraform-cloud-iam-user-password-expiry-notice-moving-resources-between-st): [AWS Lambda IAM User Password Expiry Notice (SES, Boto3, Terraform)](https://blog.jennasrunbooks.com/aws-lambda-function-iam-user-password-expiry-notice-ses-boto3-terraform)
- 🔐 AWS Community Builder, Security & Identity (selected 2023)

---

## 🧰 Tech Stack & Tools

**Cloud & IaC**

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Azure](https://img.shields.io/badge/azure-%230089D6.svg?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![Google Cloud](https://img.shields.io/badge/GoogleCloud-%234285F4.svg?style=for-the-badge&logo=google-cloud&logoColor=white)
![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/ansible-%23EE0000.svg?style=for-the-badge&logo=ansible&logoColor=white)
![Github Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

**Platform & Observability**

![Kubernetes](https://img.shields.io/badge/kubernetes-%23326CE5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=for-the-badge&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=for-the-badge&logo=opentelemetry&logoColor=white)

**ML & AI**

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)

**Scripting**

![Bash](https://img.shields.io/badge/bash-%234EAA25.svg?style=for-the-badge&logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-%235391FE.svg?style=for-the-badge&logo=powershell&logoColor=white)

---

## 🌐 Let's Connect

[![Portfolio](https://img.shields.io/badge/Portfolio-Projects-1B2A3A?style=for-the-badge)](https://blog.jennasrunbooks.com/page/projects)
[![Hashnode](https://img.shields.io/badge/Hashnode-2962FF?style=for-the-badge&logo=hashnode&logoColor=white)](https://blog.jennasrunbooks.com/)
[![LinkedIn](https://img.shields.io/badge/linkedin-%230077B5.svg?&style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jennasprattler)
[![YouTube](https://img.shields.io/badge/youtube-%23FF0000.svg?&style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@jennasrunbooks)
