# FreeLunch — Company Intro + Product Requirements Document

# 1. Company Intro

## 1.1 What is FreeLunch?

**FreeLunch is a meta-company. We spawn startups, and support them with our platforms forever. Our goal is to provide our startups with all the devtools they need so thay can just focus, as much as possible, on business-specific logic forever.** We want small engineering teams to scale software-intensive companies without having to build/buy devtools or hire experts; while maintianing full visibility and control for engineers.

Our core platform is a **human-centric software factory for applications at scale**. We are starting with engineering, but have future plans to support all facets of a company: finance, hr, supply chain, gaphical design, marketing, sales, technical upskilling, offices, and any other shared infrastructure that can help multiple child startups.

### Similar Orgs

1. Business-as-a-Service (everything needed to go from idea to an operational digital business):
- [NanoCorp](https://www.nanocorp.so/)
- [Cofounder](https://cofounder.co/how-to/scale)
- [Polsia](https://polsia.com/)

2. Meta-companies (create/acquire and operate/support child comapnies):
- [Long Lake](https://llmh.com/)
- [Valsoft](https://www.valsoftcorp.com/) 
- [Redesign Health](https://www.redesignhealth.com/)

But these companies don't support well applications at scale neither focus on human understanding/control. They use AI but forget platform engineering is fundamental for guardrails, predictability, reproducibility, lower cost and human control.

## 1.2 Business Model

Holding Comapany. We profit based on the profit of our child comapnies.

## 1.3 Strategy

FreeLunch will be built in phases. We will first establish the engineering platform, use it to launch an application startup, and then expand the platforms based on the needs of that startup and subsequent companies.

### Phase 1 — Engineering Platform MVP (2 months)

Build the Engineering Platform MVP: the minimum set of capabilities an application team needs to develop and operate scalable backends on top of a GitOps- and Kubernetes-based platform. During development, Benny's example music app will be used to validate the platform. By the end of this phase, the platform should be demonstrable in a way that is already sufficient to support fundraising.

### Phase 2 — App Startup MVP (1 month)

Build an AI Music Creation startup MVP on top of the Engineering Platform MVP. This will be a pure SaaS business. We will use the platform to code, build, deploy, monitor, observe, and debug the startup's backend system. Frontend development, MLOps, and other advanced capabilities not yet supported by the platform will be handled ad hoc. At this stage, the startup MVP should make fundraising straightforward.

### Phase 3 — Software Factory (3 months)

Improve the application and the engineering platform in parallel, using the application's needs to guide development. Each need will be classified as either an application-logic change (application layer) or a platform-capability change (platform layer). Platform-layer changes will be implemented in the Engineering Platform with future applications in mind: capabilities must be reusable and must not be custom-fitted to the Music App.

### Phase 4 — Business-as-a-Service (3 months)

Expand beyond engineering into other areas of a startup, including finance, sales, and marketing. Create a separate platform for non-coding needs, based on what the Music App requires, and continuously improve that platform as those needs evolve.

### Phase 5 — Startup Factory

Build new application startups on top of the same platforms and continue improving the platforms based on the needs of all the startups. These companies will not necessarily be pure SaaS businesses, so the platforms will need additional capabilities to support the implementation and management of physical operations and work.

## 1.4 Product Vision

FreeLunch's software foactory (engineering platform) is called *freelunch-ide*. It is an **IDE-based internal developer platform for cloud applications** that supports the entire SDLC in a single place.

The core analogy is:

> **IDE + Internal Developer Platform as a single product, with AI Software Factory on top of it**

Developers should be able to compose services and infrastructure visually, write application code, deploy through GitOps, observe the running system, and diagnose production issues without needing to become/hire experts in the underlying Kubernetes/cloud-native ecosystem.

The platform provides higher-level abstractions while preserving direct interaction with the underlying tools (e.g., K8s, IaC, etc).

### Core principles

* **Developer-first:** infrastructure complexity should not dominate application development.
* **Git-native:** Git remains the source of truth for desired state and changes.
* **Kubernetes-native:** use Kubernetes and its ecosystem rather than replacing them.
* **Portable:** customers retain standard deployment artifacts and GitOps workflows.
* **Layered:** simple abstractions for developers, direct access to lower-level artifacts for platform engineers.
* **AI-native:** existing coding agents receive platform context and operational capabilities.
* **Composable:** integrate existing cloud-native tools rather than rebuilding them.

## 1.5 Competitive Position

FreeLunch combines ideas from or uses under the hood:

* **Kubero / Kubefirst** — developer-friendly Kubernetes and GitOps.
* **Backstage** — unified developer platform.
* **Tilt** — local development and experimentation.
* **Ray** — higher-level distributed programming abstractions.
* **Karmada** — multi-cluster abstraction.
* **Terraform / Crossplane** — infrastructure management.
* **SigNoz / OpenTelemetry** — observability.
* **OpenCost** — cost visibility.
* **Infisical / Vault** — secrets management.
* **SkyPilot** — ephemeral workloads.
* **MLflow / Langfuse** — AI/ML experimentation and observability.
* **n8n / ReactFlow** — visual composition.

FreeLunch's differentiation is combining these capabilities into a **single application-centric development and operations experience**, rather than another collection of independent platform tools.

---

# 2. Product Requirements Document

## 2.1 Product

**FreeLunch IDE / Developer Platform**

A Kubernetes-native, GitOps-based development environment for building, deploying, observing, and operating distributed applications.

The IDE and Dev Portal are the **same product surface**. The CLI provides setup and inspection capabilities.

## 2.2 Initial Product Goal

The first goal is to prove that FreeLunch can make scaling a stateless application significantly easier than using the underlying Kubernetes/cloud-native tooling directly.

The Demo must demonstrate:

1. Modeling and building multiple services.
2. Deploying them through GitOps.
3. Automatically scaling them under increased traffic.
4. Observing application behavior, deployments, and costs.
5. Diagnosing a failure using platform context and an AI coding agent.
6. Rolling back safely.

The Demo is a validation artifact, **not yet the MVP**.

---

# 3. Demo Product Experience

## 3.1 Build

A developer can create a stateless application consisting of:

* A Service built from source.
* A Service imported from an existing container image.
* Connections between Services.
* A virtual Service representing an externally managed dependency.

Source-based Services use **Cloud Native Buildpacks**, avoiding the need to manually create Dockerfiles.

The developer interacts primarily with FreeLunch abstractions rather than Kubernetes manifests.

## 3.2 Deploy

The normal deployment flow is:

```text
Developer change
    ↓
Git
    ↓
CI
    ↓
Generate deployment artifacts
    ↓
Git commit
    ↓
ArgoCD
    ↓
Kubernetes
```

FreeLunch does not normally mutate the cluster directly.

## 3.3 Scale

The developer can generate increasing traffic against the sample application.

Kubernetes automatically scales workloads according to their configured policies.

The Demo focuses on workload autoscaling rather than cloud-node autoscaling.

## 3.4 Observe

The developer can inspect:

* Application logs, metrics, and traces.
* Workload health.
* Deployment and rollout state.
* CI/CD status.
* Resource usage.
* Estimated workload costs.

Observability is provided through **OpenTelemetry + SigNoz**, while **OpenCost** provides cost allocation.

## 3.5 Diagnose

A coding agent can use the FreeLunch platform context to investigate failures.

The agent receives:

* Workload state.
* Deployment state.
* CI/test results.
* Recent errors.
* Observability data.
* Cost information.
* Platform documentation.

The agent can modify the repository using its normal Git/GitHub workflow, but the FreeLunch Agent API itself is **read-only**.

## 3.6 Roll Back

Deployments use **Argo Rollouts** for blue-green delivery.

The previous revision remains available for rollback.

Rollback follows the GitOps model rather than allowing the CLI or agent to directly mutate the cluster.

---

# 4. Architecture

## 4.1 Layered Application Model

FreeLunch provides two conceptual layers.

### Layer 1 — Developer Abstraction

The developer declares application intent using FreeLunch's platform model.

The model is represented using **CUE**.

CUE is used for:

* schema validation,
* constraints and defaults,
* deterministic evaluation,
* compilation of the higher-level application model.

CUE is **not the deployment artifact** and should not be treated as a second Kubernetes manifest format.

### Layer 2 — Deployment Artifacts

The platform model is compiled into customer-visible Kubernetes/Helm deployment artifacts.

```text
FreeLunch Application Model
        ↓
       CUE
        ↓
  L2 Kubernetes/Helm
        ↓
       Git
        ↓
     ArgoCD
        ↓
   Kubernetes
```

L2 remains inspectable and directly operable by platform engineers.

The generated artifacts are versioned in Git, allowing developers and platform engineers to see exactly what will be deployed.

## 4.2 GitOps

Git is the central mutation mechanism.

The platform should avoid direct imperative deployment operations wherever possible.

```text
IDE / CLI / Agent
       ↓
     Git
       ↓
      CI
       ↓
  Generated L2
       ↓
    ArgoCD
       ↓
 Kubernetes
```

## 4.3 Platform Logic

FreeLunch primarily acts as a **build-time/compiler layer**, not a Kubernetes controller.

Existing Kubernetes controllers should own domain-specific operational behavior:

* ArgoCD → GitOps reconciliation.
* Argo Rollouts → progressive delivery.
* HPA → workload scaling.
* External Secrets → secret synchronization.
* Other specialized controllers → their respective domains.

FreeLunch composes these capabilities into a coherent developer experience.

---

# 5. Personas 

### Platform Admin Persona

Owns the platform, organization configuration, identity, and emergency permissions.

### Platform Engineer Persona

Defines platform capabilities, policies, infrastructure, and deployment configuration. 

### Platform Lead Grant

Grant that a Platform Engineers gets to be able to merge and request changes on Platform-level PRs.

### Developer Persona

Builds, deploys, observes, and operates applications through the platform.

### Tech Lead Grant

Grant that a Developer gets to be able to merge and request changes on Application-level PRs.

---

# 6. Demo Scope

## 5.1 Required

### Developer Experience

* FreeLunch IDE built on Eclipse Theia.
* VS Code-compatible extension ecosystem through Open VSX.
* Visual application composition.
* Minimal CLI.
* Git-native workflows.
* Platform documentation.
* Local development/experimentation environment.

### Application Platform

* Stateless Services.
* Source-to-image builds with Cloud Native Buildpacks.
* Container-image Services.
* Virtual Services.
* Kubernetes deployment.
* Helm/L2 artifacts.
* Workload autoscaling.

### CI/CD

* GitHub Actions.
* Act for local CI emulation.
* Dagger for reusable CI execution.
* Pre-commit hooks.
* Unit, integration, functional, and load testing.
* Security scanning.

### Deployment

* ArgoCD.
* Argo Rollouts.
* Blue-green deployments.
* Rollback.
* Ephemeral staging environments.
* GitHub and Kubernetes permissions.

### Operations

* OpenTelemetry.
* SigNoz.
* OpenCost.
* Workload health.
* Deployment state.
* CI/CD state.
* Logs, metrics, and traces.
* Cost visibility.

### AI Integration

* Read-only Coding Agent API.
* OpenAPI contract.
* First-party FreeLunch skill.
* Documentation-backed agent workflows.

---

# 7. Explicitly Out of Demo Scope

The Demo does **not** attempt to solve the entire platform vision.

A list of things that won't be in the Demo:

* Stateful services.
* Database/queue lifecycle management.
* DAG workflows.
* GPU workloads.
* Frontend application management.
* Public-cloud deployment.
* Multi-cloud.
* On-premise clusters.
* Embedded devices.
* Remote Kubernetes development environments.
* Full multi-cluster management.
* Data engineering support.
* MLOps support
* Confidential computing.
* Distributed programming framework.
* Arbitrary new L1 abstraction types.
* Fully tool-agnostic IaC.
* Public/private reusable-block marketplace.
* Automated detach/eject.
* Agent-triggered platform mutations.
* Project management.
* Agent management.
* IDE action logging.
* DORA analytics (for users) 
* Platform Monitoring, Observability and Analytics (for us).
* Budget enforcement and deployment cost gates.
* A/B testing.
* Alpha/Beta/Canary Deployments and Feature Flags
* Time-travel/slow-motion trace replay.
* System-wide experiment tracking.
* DataOps promotion workflows.
* Full OpenLineage integration.
* Monitoring actions directly from IDE widgets.
* DAST, Pentesting/Readteaming and Chaos Enigneering support.
* Optimal Technical KPI Goal Definitions (automatically defined goals for latency, throughput, availability, precision, recall, etc to optimize business KPIs, optimize cost, while having a total dedication budget contraint that takes into account how hard is to improve each technical KPI)

---

# 8. Demo vs MVP

The Demo proves the **core developer experience**.

The MVP requires the platform to become useful to a real scaleup.

Major additions include:

* Stateful workloads.
* Real cloud deployment.
* Proper authentication.
* Proper security.
* A/B testing.
* Validation with a real scaleup. Nrth star metric: DORA metrics modulated by the startup's growth rate (DORA metrics are harder the faster a company is is changing its product and adapating to more users).

The most important validation is not feature completeness: it is demonstrating that a real scaleup can operate and grow applications with significantly less platform complexity and headcount.

---

# 9. Key Technical Decisions

## Theia instead of a VS Code fork

FreeLunch is ultimately a distributed-systems workbench rather than a code editor.

Theia provides a replaceable IDE shell while allowing FreeLunch to make services, deployments, topology, observability, and runtime state first-class concepts.

Monaco, xterm, LSP, and DAP can provide code-centric experiences where needed.

## Go + TypeScript

Go is the primary backend/CLI language because of its cloud-native ecosystem, performance, and team familiarity.

TypeScript is used for the IDE frontend.

## CUE-based compilation

CUE provides the declarative modeling, validation, constraints, and deterministic evaluation required for the higher-level application model.

FreeLunch compiles that model into standard deployment artifacts rather than implementing a custom Kubernetes runtime controller.

## GitOps over direct deployment

Git provides auditability, review, reproducibility, rollback, and portability.

ArgoCD is responsible for reconciling approved desired state into Kubernetes.

## Kubernetes-native rather than Kubernetes replacement

FreeLunch should make Kubernetes easier to use rather than hide it permanently.

Platform engineers retain access to the underlying Kubernetes and generated artifacts.

## Local-first Demo

The Demo uses a fully local Kubernetes environment to reduce iteration time and infrastructure cost.

The target local environment is:

* Proxmox
* Talos Linux
* Kubernetes
* Terraform

The local environment is intended to exercise a realistic infrastructure path rather than merely emulate Kubernetes.

---

# 10. Freelunch's Development Environment

FreeLunch's own development environment should be reproducible and lightweight:

* Linux / WSL2.
* Docker Dev Container
* Git + GitHub.
* Girus for Kubernetes experimentation where useful.

The development repository should provide:

* Reproducible development environment.
* Linting and formatting.
* Automated tests.
* Build tasks.
* Release/publishing workflows.
* IDE binary publishing.
* Go CLI/module publishing.
* Documentation website generation.
