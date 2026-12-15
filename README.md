# Dmitry Zhuravlev

## Cloud DevOps, SRE, Platform Engineering & AI Infrastructure Portfolio

An ecosystem of cloud engineering platforms focused on reliability, secure software delivery, reusable CI infrastructure, container release governance, observability, and cloud cost optimization. Implemented primarily on Google Cloud, the projects demonstrate independent engineering capabilities through practical implementations, documented validation, and operational evidence. AI infrastructure and governed AI-assisted operations extend this foundation.

**GitHub Developer Program Member**

**Focus Areas:** Platform Engineering · SRE · DevSecOps · Google Cloud · Kubernetes · CI/CD · GitOps · Observability · FinOps · Infrastructure as Code · AI Infrastructure

## Portfolio Architecture

![Portfolio Ecosystem — Architecture Blueprint v1.0](assets/diagrams/portfolio-ecosystem-v1.svg)

The blueprint presents the target architecture of the portfolio, with a shared CI layer and two complementary delivery approaches: GitOps-based delivery focused on reliability and GCP-native delivery focused on security and trust. Trail Supply is the intended common reference workload.


## Platform Engineering Approach

The platforms in this portfolio are designed around reusable engineering capabilities rather than individual application deployments. They separate application-specific logic from shared infrastructure, automation, governance, and operational controls through explicit interfaces and well-defined system boundaries.

Each platform is designed to evolve independently while supporting different workloads, environments, or engineering workflows. Reference workloads exercise these capabilities without defining the boundaries of the platforms themselves.

## Core Engineering Platforms

### 1. [SRE Platform](https://github.com/DimitryZH/sre-platform)

*Reliability Engineering & SLO-Driven Progressive Delivery*

A GitOps-based Kubernetes platform focused on service reliability, error-budget governance, progressive delivery, and incident response. Release decisions are driven by service-level signals rather than infrastructure metrics alone.

**Platform Capability:** Reusable reliability controls for Kubernetes workloads through GitOps, SLO-based release governance, progressive delivery, and incident management.

**Core Stack:** GKE · Argo CD · Argo Rollouts · Helm · Prometheus · Grafana · k6 · PagerDuty · Terraform

**Engineering Outcomes:**

- Validated SLO-driven canary promotion and automated abort at 10% and 50% traffic gates.
- Multi-window burn-rate evaluation, error-budget monitoring, and deterministic failure testing.
- Recorded recovery from failed rollouts and PagerDuty incident lifecycle.

[Architecture](https://github.com/DimitryZH/sre-platform/blob/main/docs/architecture.md) · [Rollout Case Study](https://github.com/DimitryZH/sre-platform/blob/main/docs/case-study/slo_rollout_demo.md) · [Validation History](https://github.com/DimitryZH/sre-platform/blob/main/docs/validation-history.md)

### 2. [Secure Delivery Platform](https://github.com/DimitryZH/secure-delivery-platform)

*Trusted Software Supply Chain & Controlled Cloud Delivery*

A GCP-native delivery platform that connects immutable artifacts, independent verification, separate signing, policy-enforced admission, and controlled deployment across Kubernetes environments.

**Platform Capability:** A reusable trusted delivery architecture that separates artifact production, verification, signing, admission control, and environment promotion.

**Core Stack:** Cloud Build · Artifact Registry · Cloud KMS · Binary Authorization · Cloud Deploy · GKE · OpenTelemetry · Cloud Monitoring · Terraform

**Engineering Outcomes:**

- Digest-bound attestations and enforced admission through Binary Authorization, with separated build, signing, and deployment authority.
- Recorded Dev → Stage → Prod promotion of one trusted microservices release without rebuilding its images.
- Validated application traces, metrics, and correlated logs, alongside a successful native Cloud Deploy rollback after a failed staging deployment.

[Architecture](https://github.com/DimitryZH/secure-delivery-platform/blob/main/docs/architecture/overview.md) · [Release v0.3.0](https://github.com/DimitryZH/secure-delivery-platform/releases/tag/v0.3.0) · [Rollback Evidence](https://github.com/DimitryZH/secure-delivery-platform/blob/main/docs/native-rollback-acceptance.md)

### 3. [CI Build Platform](https://github.com/DimitryZH/ci-build-platform)

*On-Demand CI Infrastructure & Ephemeral Build Runners*

A Google Cloud-based CI platform that provisions ephemeral self-hosted GitHub Actions runners on Compute Engine through a Cloud Run controller, separating build execution from application deployment and runtime operations.

**Platform Capability:** Shared, on-demand build infrastructure designed to execute CI workloads independently of application source ownership and downstream deployment systems.

**Core Stack:** GitHub Actions · GitHub REST API · Cloud Run · Compute Engine · Terraform · Docker · Buildx · Docker Hub

**Engineering Outcomes:**

- Historically validated runner provisioning, ephemeral registration, container build, and publication workflows.
- An implemented external-source build interface using pinned application revisions, explicit component selection, and verified image identity checks.
- Structured build-result metadata for downstream release composition; live acceptance of the new microservices build path remains pending.

[GitHub Integration](https://github.com/DimitryZH/ci-build-platform/blob/main/docs/github-integration.md) · [Validation Evidence](https://github.com/DimitryZH/ci-build-platform/blob/main/docs/github-integration-validation.md) · [Microservices Build Interface](https://github.com/DimitryZH/ci-build-platform/blob/main/docs/online-shop-builds.md)

### 4. [Container Platform](https://github.com/DimitryZH/container-platform)

*Immutable Container Releases & Release Governance*

A release-control platform that defines complete application releases from independently built OCI images, separates image distribution from release decisions, and prepares validated release definitions for downstream deployment.

**Platform Capability:** A standardized release-control layer that composes independently built container images into immutable, validated, and reviewable application releases.

**Core Stack:** Python · OCI Images · Docker Hub · JSON Schema · Docker Compose · GitHub Actions

**Engineering Outcomes:**

- Versioned release contracts, digest-pinned image inventories, and deterministic release-policy validation.
- Registry metadata verification, pull-request checks, and generated Compose configurations.
- A recorded hosted smoke test of a 12-component application profile.

[Architecture](https://github.com/DimitryZH/container-platform/blob/main/docs/architecture.md) · [Release Contract](https://github.com/DimitryZH/container-platform/blob/main/docs/release-contract.md) · [Hosted Smoke Evidence](https://github.com/DimitryZH/container-platform/actions/runs/40046455406)

### 5. [FinOps Assessment Platform](https://github.com/DimitryZH/finops-assessment-platform)

*Cloud Cost Intelligence & Resource Optimization*

A read-only Google Cloud assessment platform that transforms resource and utilization data into evidence-backed optimization findings, quantified savings estimates, and stakeholder-ready reports.

**Platform Capability:** A reusable assessment engine for applying consistent resource discovery, cost evaluation, and optimization rules across multiple cloud projects.

**Core Stack:** Python · Google Cloud APIs · Deterministic Evaluation Rules · Reporting · Cloud Run and Terraform architecture

**Engineering Outcomes:**

- Multi-project assessment with structured discovery, normalization, evaluation, and reporting.
- A portfolio sample covering four projects and nine findings, with $1,868 in estimated potential monthly savings.
- A recorded benchmark covering six findings across two projects with no false positives or false negatives in that benchmark set.

[Architecture](https://github.com/DimitryZH/finops-assessment-platform/blob/main/docs/architecture/architecture.md) · [Sample Report](https://github.com/DimitryZH/finops-assessment-platform/blob/main/docs/sample/sample_assessment_report.md) · [Validation Summary](https://github.com/DimitryZH/finops-assessment-platform/blob/main/docs/validation/validation_summary.md)

Selected architecture, validation, and implementation material is public; protected commercial logic remains separate. The [Cloud Optimization Engine](https://github.com/DimitryZH/cloud-optimization-engine) is the earlier open-source foundation.

## Application Engineering

### 6. [Application Modernization Lab](https://github.com/DimitryZH/application-modernization-lab)

*Cloud-Native Application Modernization & Observability*

A laboratory for cloud-native application modernization, portable build and runtime contracts, and application-level observability. Trail Supply, an instrumented polyglot microservices application, serves as the reference workload for the portfolio’s target architecture.

**Engineering Capability:** Repeatable application modernization experiments and portable reference workloads with explicit build, runtime, and observability contracts.

**Core Stack:** OpenTelemetry · OTLP · W3C Trace Context · gRPC · Docker · Docker Compose · Kubernetes · .NET Aspire

**Engineering Outcomes:**

- Manual OpenTelemetry instrumentation across eleven source components, including distributed tracing, application metrics, and trace-correlated logging.
- Explicit per-component build inputs, portable runtime requirements, and source-build validation.
- Documented Docker Compose-to-.NET Aspire migration experiments and an accepted Trail Supply storefront foundation.

[Trail Supply](https://github.com/DimitryZH/application-modernization-lab/tree/main/workloads/trail-supply) · [Telemetry](https://github.com/DimitryZH/application-modernization-lab/blob/main/workloads/trail-supply/docs/TELEMETRY.md) · [Modernization Experiments](https://github.com/DimitryZH/application-modernization-lab/tree/main/experiments)

## AI Infrastructure & Operations

### 7. [AI Operations Platform](https://github.com/DimitryZH/ai-operations-platform)

*Governed AI-Assisted Engineering & Cloud Operations*

A GCP-first AI operations control-plane initiative designed to separate durable operational state, executor capabilities, validation, and human approval from individual AI agent sessions.

**Platform Capability:** An extensible control-plane foundation designed to coordinate replaceable AI executors, durable operational workflows, and human-governed actions across engineering domains.

**Core Stack:** Python · Google Cloud · Terraform · Compute Engine · Secret Manager · IAP · GitHub

**Engineering Outcomes:**

- A private stateful agent runtime and context lifecycle foundation.
- An accepted architecture decision defining replaceable executors, capability verification, and explicit approval boundaries.
- A validated governed application-modernization experiment with independent defect detection and human-controlled review.

Cross-platform incident investigation, remediation, and operational executor integration remain future development scope.

[Architecture](https://github.com/DimitryZH/ai-operations-platform/blob/main/docs/architecture.md) · [Orchestration ADR](https://github.com/DimitryZH/ai-operations-platform/blob/main/docs/adr/0001-primary-orchestrator-foundation.md) · [Modernization Case Study](https://github.com/DimitryZH/ai-operations-platform/blob/main/docs/case-studies/experiment-06-online-boutique-compose-to-aspire.md)

### 8. [AI Agent Host](https://github.com/DimitryZH/ai-agent-host)

*Self-Hosted AI Agent Runtime Infrastructure*

An operator-controlled cloud infrastructure foundation for hosting and evaluating self-managed AI agent runtimes, focused on private access, durable state, runtime isolation, security, observability, and recovery. The project explores reusable hosting patterns without committing to a single agent framework.

**Infrastructure Capability:** A reusable infrastructure foundation for hosting self-managed AI agent runtimes with private access, persistent state, security controls, and operational recovery.

**Core Stack:** Compute Engine · Stateful MIG · Cloud Run · Docker · Persistent Disk · IAP · Secret Manager · Terraform · systemd · Cloud Monitoring

**Engineering Outcomes:**

- Validated Cloud Run proof of concept and a stateful VM runtime with private access and preserved persistent state.
- Recorded restart, instance-recreation, and isolated snapshot-restore validation.
- Read-only GitHub access, status-only Telegram operations, and recurring service-state monitoring within explicit capability boundaries.

[Architecture](https://github.com/DimitryZH/ai-agent-host/blob/main/docs/architecture.md) · [Stateful VM Runtime](https://github.com/DimitryZH/ai-agent-host/tree/main/gcp/openclaw_stateful_vm) · [AI Operations Handoff](https://github.com/DimitryZH/ai-agent-host/blob/main/docs/project-transition-to-ai-operations-platform.md)

## Engineering Principles

- **Clear system boundaries:** independent ownership, explicit interfaces, and separation of concerns.
- **Reusable infrastructure and automation:** modular Infrastructure as Code and repeatable engineering workflows.
- **Security and governance:** least-privilege access, immutable artifact identities, and explicit authorization boundaries.
- **Reliability and observability:** measurable service behavior, controlled failure testing, and documented recovery.
- **Evidence-driven engineering:** validation records, architectural decisions, and transparent implementation limitations.
- **Cost awareness:** resource-conscious infrastructure and deliberate operational trade-offs.

The portfolio consists of engineering reference implementations, not continuously operated production services. Validation results apply to their documented revisions, environments, and execution conditions.

## Supporting Work

[Cloud DevOps Toolkit](https://github.com/DimitryZH/cloud-devops-toolkit) collects supporting implementations, infrastructure modules, automation scripts, and technical experiments that complement the featured platforms. It covers cloud infrastructure, CI/CD, Kubernetes, GitOps, observability, and automation.
