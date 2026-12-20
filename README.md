# Awesome-ML-Model-Registry

# Top ML Model Registry Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Model Versioning, Artifact Lineage, OCI Model Packaging, Governance & Deployment Lifecycle*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **ML Model Registries**. These systems provide a centralized repository for storing, versioning, annotating, and governing machine learning and foundation models—tracking training lineage, dataset hashes, evaluation metrics, stage transitions (Staging, Production, Archived), RBAC approvals, and OCI-compliant model packaging for inference runtimes.

**Examples** include Palantir Model Registry, Weights & Biases, MLflow, Comet ML, Neptune.ai, Google Cloud Vertex AI, Amazon SageMaker, ClearML, Hugging Face Hub, and Databricks (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted model registries (MLflow, Kubeflow Model Registry, ClearML, Aim, ModelDB), Git-based model/data versioning (DVC, lakeFS), OCI/CNCF model packaging and distribution (KitOps, ModelPack, Harbor, Ollama), and end-to-end MLOps platforms (ZenML, Flyte, Metaflow) — ideal for ML engineers, MLOps architects, and AI platform teams building reproducible, vendor-independent model governance.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Model Registry (Foundry / AIP)](https://palantir.com)**  
  Enterprise model governance and deployment registry binding versioned ML and LLM models directly to organizational ontologies, lineage graphs, and access controls.

- **[Weights & Biases (W&B Registry)](https://wandb.ai)**  
  Collaborative MLOps and LLMOps registry centralizing model artifacts, lineage graphs, benchmark evaluations, and automated webhook deployment triggers.

- **[Databricks Unity Catalog & Managed MLflow](https://databricks.com)**  
  Unified enterprise governance and model registry offering cross-workspace model sharing, lineage tracking, and automated inference endpoints.

- **[Comet ML](https://comet.com)**  
  Experiment tracking and model production management platform providing centralized model versioning, drift monitoring, and team governance workflows.

- **[Neptune.ai](https://neptune.ai)**  
  Metadata store and model registry engineered for foundation model and large-scale ML teams to track checkpoints, metrics, and model readiness.

- **[Google Cloud Vertex AI Model Registry](https://google.com)**  
  Managed repository for organizing, versioning, and deploying custom and foundation models with BigQuery ML integration and automated evaluation pipelines.

- **[Amazon SageMaker Model Registry](https://amazon.com)**  
  Enterprise model catalog tracking model package groups, CI/CD approval workflows, model cards, and multi-account deployment pipelines.

- **[ClearML Enterprise](https://clear.ml)**  
  End-to-end AI orchestration and model registry platform automating model artifact cataloging, autoscaling inference, and hybrid cloud governance.

- **[Hugging Face Hub](https://huggingface.co)**  
  Collaborative cloud platform and Git-LFS backed registry hosting open-weight LLMs, diffusion models, datasets, model cards, and safetensors artifacts.

- **[Valohai](https://valohai.com)**  
  MLOps automation platform featuring immutable model artifact versioning, full execution lineage, and audit-ready enterprise model registries.

## Open-Source GitHub Projects

- **[MLflow Model Registry (`mlflow/mlflow`)](https://github.com)**  
  Linux Foundation open-source MLOps standard providing centralized model versioning, aliases, tags, lineage tracking, and S3/GCS/Azure artifact storage.

- **[Kubeflow Model Registry (`kubeflow/model-registry`)](https://github.com)**  
  CNCF-backed cloud-native repository for indexing, versioning, and managing ML and LLM model metadata and artifacts across Kubernetes and KServe clusters.

- **[ClearML (`clearml/clearml-server`)](https://github.com)**  
  Apache-2.0 self-hosted MLOps suite featuring an automated model repository, experiment manager, pipeline orchestrator, and serving engine.

- **[DVC (`iterative/dvc`) & GTO](https://github.com)**  
  Open-source Git-native data and model version control system paired with Git Tag Operations (`GTO`) to turn any Git repository and S3/GCS bucket into a model registry.

- **[KitOps (`kitops-ml/kitops`)](https://github.com)**  
  CNCF sandbox open-source standard packaging ML models, datasets, code, and configs into tamper-proof OCI-compliant `ModelKits` stored in any container registry.

- **[CNCF ModelPack (`modelpack/model-spec`)](https://github.com)**  
  Open-source OCI artifact specification standardizing AI/ML model packaging, layer deduplication, and secure distribution across container registries.

- **[Harbor (`goharbor/harbor`)](https://github.com)**  
  CNCF graduated open-source cloud-native registry supporting OCI ML model artifacts (`ModelKits` / `ORAS`), Cosign cryptographic signing, and vulnerability scanning.

- **[lakeFS (`treeverse/lakeFS`)](https://github.com)**  
  Open-source Git-like version control layer over object storage (S3, GCS, Azure Blob) enabling zero-copy branching and atomic commits for massive model weights and datasets.

- **[ZenML (`zenml-io/zenml`)](https://github.com)**  
  Extensible open-source MLOps and LLMOps framework featuring a built-in Model Control Plane unifying artifact versioning, lineage, and deployment pipelines.

- **[Aim (`aimhubio/aim`)](https://github.com)**  
  High-performance open-source AI metadata and experiment tracker capable of indexing and comparing thousands of model checkpoints, hyperparameters, and metrics.

- **[ModelDB (`VertaAI/modeldb`)](https://github.com)**  
  Open-source machine learning model versioning, metadata, and experiment management system designed for reproducibility and team collaboration.

- **[Weights & Biases Local Server (`wandb/server`)](https://github.com)**  
  Self-hostable open-source/community server image enabling teams to run W&B experiment tracking and model artifact registries inside private VPCs.

- **[Flyte (`flyteorg/flyte`)](https://github.com)**  
  Linux Foundation Kubernetes-native workflow orchestration platform offering strongly typed data/model artifact lineage and reproducible versioning.

- **[Metaflow (`Netflix/metaflow`)](https://github.com)**  
  Netflix's open-source human-centric ML framework automatically versioning and cataloging every model artifact, parameter, and execution run in cloud object stores.

- **[Sacred + Omniboard (`IDSIA/sacred`)](https://github.com)**  
  Open-source Python experiment configuration and artifact tracking framework storing model binaries, source code hashes, and metrics in MongoDB or file stores.

- **[Guild AI (`guildai/guildai`)](https://github.com)**  
  Open-source, framework-agnostic experiment tracking and local model artifact manager requiring zero code changes to capture runs and checkpoints.

- **[Ollama (`ollama/ollama`)](https://github.com)**  
  Open-source local LLM runtime and OCI-compatible model registry (`Modelfile`) enabling teams to pull, tag, customize, and distribute quantized GGUF weights.

### Additional Strong Open-Source Options

- **[ORAS (`oras-project/oras`)](https://github.com)** for pushing and pulling arbitrary ML model weights, safetensors, and ONNX files to any OCI container registry.
- **[Hugging Face `huggingface_hub` (`huggingface/huggingface_hub`)](https://github.com)** for the Apache-2.0 Python client managing Git-LFS model repositories, Xet storage, and model cards.
- **[Sigstore Cosign (`sigstore/cosign`)](https://github.com)** for cryptographically signing and verifying ML model artifacts and OCI ModelKits to prevent supply-chain tampering.
- **[SwanLab (`SwanHubX/SwanLab`)](https://github.com)** for an open-source, self-hostable AI experiment tracking and model checkpoint visualization tool.
- **[Pachyderm Community Edition (`pachyderm/pachyderm`)](https://github.com)** for immutable, data-driven ML pipelines with cryptographic provenance linking datasets to trained models.

**Frameworks for building custom systems**: Combine **MLflow** or **Kubeflow Model Registry** with **DVC / lakeFS** (for large weight & dataset versioning), **KitOps + Harbor + Cosign** (for signed OCI model distribution), and **KServe / vLLM** for a complete, production-grade open-source MLOps registry stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- ML model registries managing production models in regulated domains (finance, healthcare, defense, autonomous systems) must comply with AI governance frameworks (EU AI Act, NIST AI RMF, ISO/IEC 42001), model card documentation standards, and audit lineage rules.
