# AI-300 Study Guide — Operationalizing Machine Learning & Generative AI Solutions

An interactive, browser-based study guide for the **Microsoft AI-300 beta exam**. The guide is built as a single self-contained HTML page that maps every exam domain and subtopic directly to the official Microsoft Learn documentation, so you can study with one click per topic.

---

## 📋 Exam at a Glance

| Field | Detail |
|---|---|
| **Exam code** | AI-300 |
| **Full title** | Operationalizing Machine Learning & Generative AI Solutions |
| **Certification** | Microsoft Certified: MLOps Engineer Associate |
| **Passing score** | 700 / 1000 |
| **Duration** | ~100 minutes |
| **Status** | Beta — GA expected May 2026 |
| **Official study guide** | [learn.microsoft.com/credentials/certifications/resources/study-guides/ai-300](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-300) |

---

## 🗂️ Exam Domains Covered

### Domain 1 — Design & Implement an MLOps Infrastructure *(15–20%)*

| Subdomain | Topics |
|---|---|
| Create & Manage Resources in a Machine Learning Workspace | Workspaces, datastores, compute targets, IAM |
| Create & Manage Assets in a Machine Learning Workspace | Data assets, environments, components, cross-workspace registries |
| Implement Infrastructure as Code (IaC) for Machine Learning | GitHub integration, Bicep/Azure CLI deployments, GitHub Actions, VNet restrictions, Git source control |

---

### Domain 2 — Implement ML Model Lifecycle & Operations *(25–30% · Highest weight)*

| Subdomain | Topics |
|---|---|
| Orchestrate Model Training | MLflow experiment tracking, AutoML, notebooks, hyperparameter sweeps, training scripts, distributed training, pipelines, job comparison |
| Implement Model Registration & Versioning | MLflow model registration, Responsible AI evaluation, model lifecycle & archiving |
| Deploy ML Models for Production | Real-time & batch endpoints, endpoint testing & troubleshooting, progressive rollout & safe rollback |
| Monitor & Maintain ML Models in Production | Data drift detection, production performance metrics, retraining / alert triggers |

---

### Domain 3 — Design & Implement a GenAIOps Infrastructure *(20–25%)*

| Subdomain | Topics |
|---|---|
| Implement Foundry Environments & Platform Configuration | Foundry resources & projects, managed identities & RBAC, private networking, Bicep/CLI deployment |
| Deploy & Manage Foundation Models for Production | Serverless APIs vs. managed compute, model selection, versioning strategies, provisioned throughput units |
| Implement Prompt Versioning & Management with Source Control | Prompt design & development, prompt variants & comparison, Git-based version control |

---

### Domain 4 — GenAI Quality Assurance & Observability *(10–15%)*

| Subdomain | Topics |
|---|---|
| Configure Evaluation & Validation for GenAI Apps and Agents | Test datasets, AI quality metrics (groundedness, relevance, coherence, fluency), risk & safety evaluations, automated evaluation workflows |
| Implement Observability for GenAI Applications and Agents | Continuous monitoring in Foundry, latency/throughput/response metrics, token-consumption cost tracking, logging & tracing |

---

### Domain 5 — Optimize GenAI Systems & Model Performance *(10–15%)*

| Subdomain | Topics |
|---|---|
| Optimize RAG Performance & Accuracy | Similarity thresholds, chunk sizes, retrieval strategies, embedding model selection, hybrid search (semantic + keyword), A/B testing |
| Implement Advanced Fine-Tuning & Model Customization | SFT/RFT fine-tuning, synthetic data generation, fine-tuned model performance monitoring, dev-to-production lifecycle |

---

## 🚀 How to Use

### Open locally

```bash
# Clone the repository
git clone https://github.com/DrUkachi/ai-300-study-guide.git
cd ai-300-study-guide

# Open the study guide in your browser (macOS)
open index.html

# Open the study guide in your browser (Linux)
xdg-open index.html

# Open the study guide in your browser (Windows)
start index.html
```

No build step or server is needed — `index.html` is fully self-contained.

### Navigation

- **Click any domain header** to expand or collapse its subtopics.
- **Click any topic link** to open the corresponding Microsoft Learn documentation page in a new tab.
- **Quick links** at the top of the page provide direct access to the official study guide, certification page, Azure ML docs, Foundry docs, the exam sandbox, and the Exam Readiness Zone video series.

---

## 📚 Core Study Resources

| Category | Resources |
|---|---|
| **Azure Machine Learning** | [AML Documentation Hub](https://learn.microsoft.com/en-us/azure/machine-learning/?view=azureml-api-2) · [MLOps v2 Architecture Guide](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/machine-learning-operations-v2) · [MLOps Maturity Model](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/mlops-maturity-model) · [Set Up MLOps with GitHub](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-setup-mlops-github-azure-ml?view=azureml-api-2) |
| **Microsoft Foundry (GenAI)** | [Foundry Documentation Hub](https://learn.microsoft.com/en-us/azure/foundry/) · [RAG in Foundry](https://learn.microsoft.com/en-us/azure/foundry/concepts/retrieval-augmented-generation) · [Fine-Tuning Overview](https://learn.microsoft.com/en-us/azure/ai-studio/concepts/fine-tuning-overview) · [GenAIOps for MLOps Teams](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/genaiops-for-mlops) |
| **Infrastructure & IaC** | [Deploy with Bicep](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-manage-workspace-bicep?view=azureml-api-2) · [MLOps with Azure DevOps](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-setup-mlops-azureml?view=azureml-api-2) · [GitHub Actions for AML](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-github-actions-machine-learning?view=azureml-api-2) |
| **Exam Prep** | [Official AI-300 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-300) · [Exam Readiness Zone (Video)](https://learn.microsoft.com/en-us/shows/exam-readiness-zone/) · [Exam Sandbox / Demo](https://aka.ms/examdemo) · [Microsoft Q&A Community](https://learn.microsoft.com/en-us/answers/products/) |

---

## 🤝 Contributing

Contributions are welcome! If a link breaks, a topic description is inaccurate, or you'd like to add new material:

1. Fork the repository.
2. Create a feature branch (`git checkout -b fix/broken-link` or `git checkout -b feature/new-topic`).
3. Make your changes to `index.html` (and this `README.md` if relevant).
4. Open a pull request describing what you changed and why.

Please keep changes focused — one logical change per pull request makes review faster.

---

## 📄 License

This study guide is an independent community resource. All linked content belongs to Microsoft. The exam content and study guide are prepared from the [official Microsoft Learn AI-300 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-300) (March 2026).