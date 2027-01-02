# Cloud Engineering Portfolio

**AWS-certified cloud engineer focused on serverless architecture, security automation, and cost-aware GenAI systems.**

Computer Science student (Class of 2027) · PMP · Interested in cloud engineering and pre-sales / solutions engineering roles

[Featured Projects](#-featured-projects) · [Architecture Gallery](#-architecture-gallery) · [Quick Start](#-quick-start) · [What's New](#-whats-new)

<p align="center">
  <a href="https://github.com/Date0302/my-projects-lab/actions/workflows/ci.yml"><img src="https://github.com/Date0302/my-projects-lab/actions/workflows/ci.yml/badge.svg" alt="CI Pipeline"></a>
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT">
  <img src="https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/AWS-Serverless-orange?logo=amazon-aws&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/github/last-commit/Date0302/my-projects-lab" alt="Last Commit">
  <img src="https://img.shields.io/github/stars/Date0302/my-projects-lab?style=social" alt="GitHub stars">
</p>

<table>
<tr>
<td align="center">
<b>GenAI Document Assistant</b><br>
<img src="assets/genai.png" width="320">
</td>
<td align="center">
<b>Image Processing System</b><br>
<img src="assets/image-processing.png" width="320">
</td>
<td align="center">
<b>Security Audit Platform</b><br>
<img src="assets/security-platform.png" width="320">
</td>
</tr>
</table>

## 🆕 What's New

- **2027-01** — CI Pipeline repaired and green; repository Topics, description, and pinning completed.
- **2026-12** — README repositioned as a cloud engineering portfolio; contributing guide added; A\* visualization fixed and verified runnable.

#### 🌐 Language / 言語 / 语言

&nbsp;&nbsp;🇺🇸 English: [README.md](README.md)                     &nbsp;&nbsp;🇯🇵 日本語: [README.ja.md](README.ja.md)                        &nbsp;&nbsp;🇨🇳 中文: [README.zh-CN.md](README.zh-CN.md)

## 📊 Portfolio Overview

| Metric | Value |
|:----:|:----:|
| 🏗️ **End-to-End AWS Projects** | **3** |
| 🧩 **AWS Services Used** | **15+** |
| 📐 **Architecture Design Docs** | **10+** |
| ⚡ **Serverless Lambda Functions** | **8** |
| 🤖 **Core Focus** | **AI + Cloud + Security** |
| 🔄 **CI/CD Ready** | ✅ |
| 🌐 **Multilingual Documentation** | **English / 中文 / 日本語** |
| 🔒 **Least Privilege IAM Design** | ✅ |

## 🎯 Why This Repository?

This repository showcases practical cloud engineering capabilities — not just source code.

☁️Each AWS project includes:

| ✓ Architecture Diagrams | ✓ IAM Policies | ✓ Deployment Guides |
|:-----------:|:----------:|:---------:|
| ✓ Monitoring Config | ✓ Security Design | ✓ Sample Data |
| ✓ Project Management Plan | ✓ Multilingual Docs | ✓ Troubleshooting Guide |

## 🗂️ Project Index

| Project | Problem it solves | Core architecture | Key trade-off | Evidence |
|---|---|---|---|---|
| [Cost-Aware GenAI Document Assistant](./AWS%20Project/Cost-Aware%20GenAI%20Document%20Assistant/README.md) | Document Q&A without paying full LLM cost for every query | S3 + SQS + Lambda + Bedrock RAG | Cost-aware routing: vector search vs. direct LLM call | Architecture diagram, IAM design |
| [Serverless Image Processing System](./AWS%20Project/Images%20Processing%20Project/README.md) | Automatic thumbnails and metadata after user uploads | Cognito + presigned URL + S3 + SQS + Lambda + DynamoDB | Async pipeline over synchronous processing | CI-tested image service |
| [Security Incident Automation & Compliance Audit Platform](./AWS%20Project/Security%20Incident%20Automation%20%26%20Compliance%20Audit%20Platform%20Project/README.md) | Centralized security log analysis and automated response | CloudTrail + KMS + EventBridge + Step Functions + Athena | Auditability and least privilege over convenience | IAM policies, audit queries |
| [Algorithms & Data Science](#-algorithms--data-science) | Classic algorithm and ML implementations | Python | Readable implementations over frameworks | Runnable source code |

## 🏆 Featured Projects

### ☁️ AWS Cloud Projects

#### 1. Cost-Aware GenAI Document Assistant

> **Intelligent cost-optimized serverless RAG system — balancing accuracy and cost**

**Architecture Flow**
```
S3 Upload → SQS → Lambda (Document Processor)
                    ↓
            Embedding Generator → Vector Store
                    ↓
Query Router (Vector Search / Direct LLM) → Bedrock → Response
```

**AWS Services**: Lambda · S3 · SQS · Bedrock · IAM · CloudWatch

**Key Highlights**
- 🧠 Cost-aware query routing, intelligently choosing between vector search or direct LLM calls
- ⚡ 4 Lambda functions working together, asynchronous pipeline design
- 🔒 Complete least-privilege IAM architecture

➡️ **[Learn More →](./AWS%20Project/Cost-Aware%20GenAI%20Document%20Assistant/README.md)**

#### 2. Serverless Image Processing System

> **Auto-scaling image upload and processing pipeline — zero server operations**

**Architecture Flow**
```
Cognito User → Lambda (Generate Upload URL) → S3 Presigned URL
                                              ↓
                                        S3 Upload Event
                                              ↓
                                      SQS → Lambda (Image Processor)
                                              ↓
                                    DynamoDB (Metadata) + SNS (Notification)
```

**AWS Services**: Lambda · S3 · SQS · Cognito · DynamoDB · SNS · CloudWatch

**Key Highlights**
- 🔐 Secure presigned URL uploads based on Cognito authentication
- 📦 Original/processed images stored separately, isolated by user directories
- 📊 Custom S3 storage metrics, integrated with CloudWatch dashboards

➡️ **[Learn More →](./AWS%20Project/Images%20Processing%20Project/README.md)**

#### 3. Security Incident Automation & Compliance Audit Platform

> **AWS centralized security log analysis — automated detection & audit-ready**

**Architecture Flow**
```
CloudTrail → S3 (KMS Encrypted)
                ↓
        EventBridge Rules → Lambda → Step Functions (Incident Response)
                ↓
            Athena (Ad-hoc Queries) → QuickSight (Dashboards)
```

**AWS Services**: CloudTrail · S3 · KMS · EventBridge · Lambda · Step Functions · Athena · QuickSight · IAM

**Key Highlights**
- 🛡️ End-to-end KMS encryption + least-privilege IAM
- 🔄 Automated incident detection + Step Functions response workflow
- 📈 Compliance-ready architecture with Athena audit queries

➡️ **[Learn More →](./AWS%20Project/Security%20Incident%20Automation%20%26%20Compliance%20Audit%20Platform%20Project/README.md)**

## 🖼️ Architecture Gallery

<table>
<tr>
<td align="center">
<b>Image Processing System</b><br>
<img src="assets/image-processing.png" width="320">
</td>
<td align="center">
<b>Security Audit Platform</b><br>
<img src="assets/security-platform.png" width="320">
</td>
<td align="center">
<b>GenAI Document Assistant</b><br>
<img src="assets/genai.png" width="320">
</td>
</tr>
</table>

## 🐍 Algorithms & Data Science

| Project | Description | Tech Points |
|:----:|:----:|:------:|
| [A\* Pathfinding](./Python%20code/Python%20code/A-start.py) | Classic heuristic search algorithm | Heuristic search, path optimization |
| [K-Means Clustering](./Python%20code/Python%20code/K-means.py) | Unsupervised ML clustering | Centroid clustering, unsupervised learning |
| [Fuzzy Inference System](./Python%20code/Python%20code/Fuzzy_Inference.py) | Fuzzy logic inference engine | Membership functions, rule-based reasoning |
| [VGG-16](./Python%20code/Python%20code/VGG-16.py) | CNN image classification model | Deep learning, transfer learning |
| [Web Crawler](./Python%20code/Python%20code/Web%20Crawler.py) | Web data scraping and extraction | HTTP requests, HTML parsing |

## 🛠️ Tech Stack

| Category | Technologies |
|------|------|
| **☁️ Cloud Computing** | AWS Lambda, S3, SQS, SNS, Cognito, DynamoDB, CloudTrail, Athena, QuickSight, EventBridge, Step Functions, Bedrock, KMS, IAM, CloudWatch |
| **🐍 Programming Languages** | Python, Java, C++, SQL |
| **🏗️ Infrastructure** | Serverless architecture, IAM policies, CI/CD (GitHub Actions) |
| **🤖 Machine Learning / AI** | RAG, vector embeddings, K-Means, fuzzy logic, CNN (VGG-16), A* algorithm |
| **🔧 Tools** | Git, Draw.io, Pillow, Boto3 |

## 🗺️ Roadmap

Future plans:

- [ ] Terraform / AWS CDK — Infrastructure as Code for all projects
- [ ] Amazon EKS — Kubernetes container orchestration
- [ ] Multi-Account Landing Zone — Enterprise-grade AWS Organization architecture
- [ ] CI/CD Enhancement — Complete automated testing and deployment pipeline
- [ ] AI Agent — Autonomous AI agent with tool-calling capabilities
- [ ] Observability Suite — X-Ray + CloudWatch unified monitoring

## 📁 Project Structure

```
my-projects-lab/
├── AWS Project/
│   ├── Cost-Aware GenAI Document Assistant/   # Cost-aware RAG system
│   ├── Images Processing Project/             # Serverless image processing pipeline
│   └── Security Incident Automation &         # Security log analysis & compliance audit
│       Compliance Audit Platform Project/
├── Python code/                               # Algorithms, machine learning, tools
├── Java code/                                 # Java applications and examples
├── C++ code/                                  # Systems programming projects
├── LICENSE
├── SECURITY.md
└── README.md
```

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/Date0302/my-projects-lab.git

# Navigate to the project directory
cd my-projects-lab/AWS\ Project/Images\ Processing\ Project/

# Follow the project README for deployment
```

Each AWS project includes complete deployment guides, architecture diagrams, and IAM policy templates — deployable directly to your own AWS account.

## 💰 Cost, Security & Cleanup

These are learning and portfolio projects, not production systems. If you deploy them in your own AWS account:

- **Cost**: Serverless components (Lambda, SQS, SNS, EventBridge) cost little when idle, but storage (S3, DynamoDB), KMS keys, CloudTrail, Athena queries, and Bedrock model calls can incur charges. Set a billing alarm before deploying.
- **Security**: IAM policies follow least privilege; uploads use Cognito-authenticated presigned URLs; security logs are KMS-encrypted. Never commit AWS credentials, account IDs, or personal data — see [SECURITY.md](SECURITY.md).
- **Cleanup**: After experimenting, delete the stacks/resources you created (S3 buckets and objects, DynamoDB tables, KMS keys scheduled for deletion, CloudTrail trails) and verify in Cost Explorer that nothing keeps billing.

## 📬 Contact

Feel free to reach out about cloud architecture, security, and AI opportunities.
- 📧 **Email**: LQHJFCQY@gmail.com
- 🔗 **GitHub**: [Date0302](https://github.com/Date0302)

Issues and Pull Requests are welcome! 🙌

If this portfolio helps you learn AWS architecture or prepare for cloud interviews, consider giving it a ⭐ — it helps more people discover the projects.

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
