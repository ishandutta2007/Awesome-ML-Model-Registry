<p align="center">
  <img src="assets/banner.svg" alt="Awesome ML Model Registry Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-ML-Model-Registry

## 🏆 Top ML Model Registry Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Model Versioning, Artifact Lineage, OCI Model Packaging, Governance & Deployment Lifecycle*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **ML Model Registries**. These systems provide a centralized repository for storing, versioning, annotating, and governing machine learning and foundation models—tracking training lineage, dataset hashes, evaluation metrics, stage transitions (Staging, Production, Archived), RBAC approvals, and OCI-compliant model packaging for inference runtimes.

**Examples** include Palantir Model Registry, Weights & Biases, MLflow, Comet ML, Neptune.ai, Google Cloud Vertex AI, Amazon SageMaker, ClearML, Hugging Face Hub, and Databricks (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted model registries (MLflow, Kubeflow Model Registry, ClearML, Aim, ModelDB), Git-based model/data versioning (DVC, lakeFS, GTO), OCI/CNCF model packaging and distribution (KitOps, ModelPack, Harbor, Ollama, ORAS), and end-to-end MLOps platforms (ZenML, Flyte, Metaflow, BentoML, Polyaxon) — ideal for ML engineers, MLOps architects, and AI platform teams building reproducible, vendor-independent model governance.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [☕ Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global MLOps and Model Registry market is estimated at **$4.4B–$5.8B in 2026** (up from ~$3.0B–$4.1B in 2025, growing at ~40–45% CAGR). The sector exhibits a **hybrid market structure**: it is **moderately fragmented at the open-source and point-solution layer** (with tools like MLflow, DVC, KitOps, and Aim), while **increasingly concentrated at the enterprise platform layer** around cloud hyperscalers (AWS, GCP, Azure) and unified AI suites (Databricks, Palantir, Hugging Face) driven by AI governance and compliance mandates.

---

## ☁️ SaaS / Hosted Platforms

*Sorted descending by Company Size (Revenue / Valuation).*

| Platform | Description | Starting Price | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon SageMaker Model Registry](https://aws.amazon.com/sagemaker/)** | Enterprise model catalog tracking model package groups, CI/CD approval workflows, model cards, and multi-account deployment pipelines. | **$0.05/hr** (`ml.t3.medium` Studio) / **$0.23/hr** (`ml.m5.large` training) | **2-month free trial** (250 hrs/mo `ml.t3.medium` Studio + 50 hrs/mo `ml.m4.xlarge` training) | **~$2.3T+ parent market cap** (Amazon / AWS >$100B+ ARR) |
| **[Google Cloud Vertex AI Model Registry](https://cloud.google.com/vertex-ai)** | Managed repository for organizing, versioning, and deploying custom and foundation models with BigQuery ML integration and automated evaluation pipelines. | **$0.19/vCPU-hr** + **$0.025/GB-hr** (custom prediction endpoints) | **90-day free trial** with **$300** in cloud credits | **~$2.2T+ parent market cap** (Alphabet / Google Cloud >$40B+ ARR) |
| **[Palantir Model Registry (Foundry / AIP)](https://www.palantir.com)** | Enterprise model governance and deployment registry binding versioned ML and LLM models directly to organizational ontologies, lineage graphs, and access controls. | **~$250,000/yr** (single-use-case commercial deployment) | **No self-serve free tier**; scoped AIP Bootcamp / pilot evaluations only | **~$450B–$490B market cap** (NYSE: PLTR) |
| **[Databricks Unity Catalog & Managed MLflow](https://www.databricks.com)** | Unified enterprise governance and model registry offering cross-workspace model sharing, lineage tracking, and automated inference endpoints. | **$0.15/DBU** (Jobs Compute) + underlying cloud VM costs | **Forever free** Free Edition (1 serverless workspace, daily limits, no GPUs); **28-day** business trial ($400 credits) | **$236B valuation** (>$8B ARR) |
| **[Hugging Face Hub](https://huggingface.co)** | Collaborative cloud platform and Git-LFS backed registry hosting open-weight LLMs, diffusion models, datasets, model cards, and safetensors artifacts. | **$9/mo** (PRO) / **$20/user/mo** (Team) | **Forever free** tier (100 GB private storage + best-effort public storage) | **~$11.9B acquisition valuation** ($4.5B Series D; >$150M ARR) |
| **[Weights & Biases (W&B Registry)](https://wandb.ai)** | Collaborative MLOps and LLMOps registry centralizing model artifacts, lineage graphs, benchmark evaluations, and automated webhook deployment triggers. | **$60/mo** (Pro plan, up to 10 seats, 100 GB storage) | **Forever free** Personal tier (non-commercial, up to 5 seats, 5 GB storage/mo, 1 GB Weave ingestion/mo) | **$1.25B valuation** (~$50M–$100M est. revenue; acquired by CoreWeave) |
| **[Comet ML](https://www.comet.com)** | Experiment tracking and model production management platform providing centralized model versioning, drift monitoring, and team governance workflows. | **$19/user/mo** (Team/Pro starting tier) | **Forever free** individual tier (up to 25,000 experiments/project, 100 models/experiment, 15,000 values/metric) | **~$68M–$70M funding** (~$15M–$30M est. ARR) |
| **[ClearML Enterprise](https://clear.ml)** | End-to-end AI orchestration and model registry platform automating model artifact cataloging, autoscaling inference, and hybrid cloud governance. | **$15/user/mo** + usage (Pro tier, up to 10 users) | **Forever free** Community tier (up to 3 users, 100 GB artifact storage, 1 GB metric events, 1M API calls/mo) | **~$11M–$16M funding** (~$3.4M–$4.5M est. ARR) |
| **[Neptune.ai](https://neptune.ai)** | Metadata store and model registry engineered for foundation model and large-scale ML teams to track checkpoints, metrics, and model readiness. | **$49/mo** (Team/Scale starting tier) | **Forever free** Individual tier (1 user, up to 200 GB storage, unlimited experiments) | **~$18M+ funding** (private SaaS) |
| **[Valohai](https://valohai.com)** | MLOps automation platform featuring immutable model artifact versioning, full execution lineage, and audit-ready enterprise model registries. | **~$350/user/mo** (Pro tier) | **14-day free trial** with full core access & pre-configured serverless cloud credits | **~$1.8M funding** (private boutique enterprise) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted descending by GitHub Stars_Count.*

- **[Ollama (`ollama/ollama`)](https://github.com/ollama/ollama)** [![GitHub_Stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers)  
  Open-source local LLM runtime and OCI-compatible model registry (`Modelfile`) enabling teams to pull, tag, customize, and distribute quantized GGUF weights.

- **[Harbor (`goharbor/harbor`)](https://github.com/goharbor/harbor)** [![GitHub_Stars](https://img.shields.io/github/stars/goharbor/harbor?style=social&color=white)](https://github.com/goharbor/harbor/stargazers)  
  CNCF graduated open-source cloud-native registry supporting OCI ML model artifacts (`ModelKits` / `ORAS`), Cosign cryptographic signing, and vulnerability scanning.

- **[MLflow Model Registry (`mlflow/mlflow`)](https://github.com/mlflow/mlflow)** [![GitHub_Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers)  
  Linux Foundation open-source MLOps standard providing centralized model versioning, aliases, tags, lineage tracking, and S3/GCS/Azure artifact storage.

- **[DVC (`iterative/dvc`)](https://github.com/iterative/dvc)** [![GitHub_Stars](https://img.shields.io/github/stars/iterative/dvc?style=social&color=white)](https://github.com/iterative/dvc/stargazers)  
  Open-source Git-native data and model version control system turning any Git repository and S3/GCS bucket into a reproducible model registry.

- **[Metaflow (`Netflix/metaflow`)](https://github.com/Netflix/metaflow)** [![GitHub_Stars](https://img.shields.io/github/stars/Netflix/metaflow?style=social&color=white)](https://github.com/Netflix/metaflow/stargazers)  
  Netflix's open-source human-centric ML framework automatically versioning and cataloging every model artifact, parameter, and execution run in cloud object stores.

- **[BentoML (`bentoml/BentoML`)](https://github.com/bentoml/BentoML)** [![GitHub_Stars](https://img.shields.io/github/stars/bentoml/BentoML?style=social&color=white)](https://github.com/bentoml/BentoML/stargazers)  
  Open-source model packaging, versioning, and serving framework with a built-in local/remote model store for standardizing ML and LLM deployments.

- **[Flyte (`flyteorg/flyte`)](https://github.com/flyteorg/flyte)** [![GitHub_Stars](https://img.shields.io/github/stars/flyteorg/flyte?style=social&color=white)](https://github.com/flyteorg/flyte/stargazers)  
  Linux Foundation Kubernetes-native workflow orchestration platform offering strongly typed data/model artifact lineage and reproducible versioning.

- **[Sigstore Cosign (`sigstore/cosign`)](https://github.com/sigstore/cosign)** [![GitHub_Stars](https://img.shields.io/github/stars/sigstore/cosign?style=social&color=white)](https://github.com/sigstore/cosign/stargazers)  
  Cryptographic signing and verification tool for ML model artifacts and OCI ModelKits to prevent supply-chain tampering.

- **[Pachyderm (`pachyderm/pachyderm`)](https://github.com/pachyderm/pachyderm)** [![GitHub_Stars](https://img.shields.io/github/stars/pachyderm/pachyderm?style=social&color=white)](https://github.com/pachyderm/pachyderm/stargazers)  
  Immutable, data-driven ML pipelines with cryptographic provenance linking datasets to trained models.

- **[Aim (`aimhubio/aim`)](https://github.com/aimhubio/aim)** [![GitHub_Stars](https://img.shields.io/github/stars/aimhubio/aim?style=social&color=white)](https://github.com/aimhubio/aim/stargazers)  
  High-performance open-source AI metadata and experiment tracker capable of indexing and comparing thousands of model checkpoints, hyperparameters, and metrics.

- **[ZenML (`zenml-io/zenml`)](https://github.com/zenml-io/zenml)** [![GitHub_Stars](https://img.shields.io/github/stars/zenml-io/zenml?style=social&color=white)](https://github.com/zenml-io/zenml/stargazers)  
  Extensible open-source MLOps and LLMOps framework featuring a built-in Model Control Plane unifying artifact versioning, lineage, and deployment pipelines.

- **[lakeFS (`treeverse/lakeFS`)](https://github.com/treeverse/lakeFS)** [![GitHub_Stars](https://img.shields.io/github/stars/treeverse/lakeFS?style=social&color=white)](https://github.com/treeverse/lakeFS/stargazers)  
  Open-source Git-like version control layer over object storage (S3, GCS, Azure Blob) enabling zero-copy branching and atomic commits for massive model weights and datasets.

- **[SwanLab (`SwanHubX/SwanLab`)](https://github.com/SwanHubX/SwanLab)** [![GitHub_Stars](https://img.shields.io/github/stars/SwanHubX/SwanLab?style=social&color=white)](https://github.com/SwanHubX/SwanLab/stargazers)  
  Open-source, self-hostable AI experiment tracking and model checkpoint visualization tool.

- **[Sacred (`IDSIA/sacred`)](https://github.com/IDSIA/sacred)** [![GitHub_Stars](https://img.shields.io/github/stars/IDSIA/sacred?style=social&color=white)](https://github.com/IDSIA/sacred/stargazers)  
  Open-source Python experiment configuration and artifact tracking framework storing model binaries, source code hashes, and metrics in MongoDB or file stores.

- **[Hugging Face `huggingface_hub` (`huggingface/huggingface_hub`)](https://github.com/huggingface/huggingface_hub)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/huggingface_hub?style=social&color=white)](https://github.com/huggingface/huggingface_hub/stargazers)  
  Apache-2.0 Python client managing Git-LFS model repositories, Xet storage, and model cards.

- **[Polyaxon (`polyaxon/polyaxon`)](https://github.com/polyaxon/polyaxon)** [![GitHub_Stars](https://img.shields.io/github/stars/polyaxon/polyaxon?style=social&color=white)](https://github.com/polyaxon/polyaxon/stargazers)  
  Kubernetes-native MLOps platform with a built-in model registry, artifact lineage, and experiment tracking.

- **[ORAS (`oras-project/oras`)](https://github.com/oras-project/oras)** [![GitHub_Stars](https://img.shields.io/github/stars/oras-project/oras?style=social&color=white)](https://github.com/oras-project/oras/stargazers)  
  OCI Registry As Storage CLI and library for pushing and pulling arbitrary ML model weights, safetensors, and ONNX files to any OCI container registry.

- **[ModelDB (`VertaAI/modeldb`)](https://github.com/VertaAI/modeldb)** [![GitHub_Stars](https://img.shields.io/github/stars/VertaAI/modeldb?style=social&color=white)](https://github.com/VertaAI/modeldb/stargazers)  
  Open-source machine learning model versioning, metadata, and experiment management system designed for reproducibility and team collaboration.

- **[KitOps (`kitops-ml/kitops`)](https://github.com/kitops-ml/kitops)** [![GitHub_Stars](https://img.shields.io/github/stars/kitops-ml/kitops?style=social&color=white)](https://github.com/kitops-ml/kitops/stargazers)  
  CNCF sandbox open-source standard packaging ML models, datasets, code, and configs into tamper-proof OCI-compliant `ModelKits` stored in any container registry.

- **[Guild AI (`guildai/guildai`)](https://github.com/guildai/guildai)** [![GitHub_Stars](https://img.shields.io/github/stars/guildai/guildai?style=social&color=white)](https://github.com/guildai/guildai/stargazers)  
  Open-source, framework-agnostic experiment tracking and local model artifact manager requiring zero code changes to capture runs and checkpoints.

- **[ClearML Server (`clearml/clearml-server`)](https://github.com/clearml/clearml-server)** [![GitHub_Stars](https://img.shields.io/github/stars/clearml/clearml-server?style=social&color=white)](https://github.com/clearml/clearml-server/stargazers)  
  Apache-2.0 self-hosted MLOps suite featuring an automated model repository, experiment manager, pipeline orchestrator, and serving engine.

- **[Weights & Biases Local Server (`wandb/server`)](https://github.com/wandb/server)** [![GitHub_Stars](https://img.shields.io/github/stars/wandb/server?style=social&color=white)](https://github.com/wandb/server/stargazers)  
  Self-hostable community server image enabling teams to run W&B experiment tracking and model artifact registries inside private VPCs.

- **[CNCF ModelPack (`modelpack/model-spec`)](https://github.com/modelpack/model-spec)** [![GitHub_Stars](https://img.shields.io/github/stars/modelpack/model-spec?style=social&color=white)](https://github.com/modelpack/model-spec/stargazers)  
  Open-source OCI artifact specification standardizing AI/ML model packaging, layer deduplication, and secure distribution across container registries.

- **[Kubeflow Model Registry (`kubeflow/model-registry`)](https://github.com/kubeflow/model-registry)** [![GitHub_Stars](https://img.shields.io/github/stars/kubeflow/model-registry?style=social&color=white)](https://github.com/kubeflow/model-registry/stargazers)  
  CNCF-backed cloud-native repository for indexing, versioning, and managing ML and LLM model metadata and artifacts across Kubernetes and KServe clusters.

- **[GTO (`iterative/gto`)](https://github.com/iterative/gto)** [![GitHub_Stars](https://img.shields.io/github/stars/iterative/gto?style=social&color=white)](https://github.com/iterative/gto/stargazers)  
  Git Tag Operations CLI turning any Git repository into an artifact and model registry using semantic versioning and stage promotions.

**Frameworks for building custom systems**: Combine **MLflow** or **Kubeflow Model Registry** with **DVC / lakeFS** (for large weight & dataset versioning), **KitOps + Harbor + Cosign** (for signed OCI model distribution), and **KServe / BentoML / vLLM** for a complete, production-grade open-source MLOps registry stack.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-ML-Model-Registry&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-ML-Model-Registry&type=date&legend=top-left)

---

## ☕ Support

Thank you for visiting **Awesome-ML-Model-Registry**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your ML/MLOps community

You can also support my open-source work by buying me a coffee via my [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007) ☕!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- ML model registries managing production models in regulated domains (finance, healthcare, defense, autonomous systems) must comply with AI governance frameworks (EU AI Act, NIST AI RMF, ISO/IEC 42001), model card documentation standards, and audit lineage rules.
