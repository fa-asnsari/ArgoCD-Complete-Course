<div align="center">

# 🚀 Introduction to GitOps and Argo CD

### A practical guide to GitOps principles, Argo CD architecture, and Kubernetes delivery

![GitOps](https://img.shields.io/badge/Approach-GitOps-2ea44f?style=for-the-badge)
![Kubernetes](https://img.shields.io/badge/Platform-Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Argo CD](https://img.shields.io/badge/Delivery-Argo%20CD-EF7B4D?style=for-the-badge)

**Chapter 1 · Fundamentals · Architecture · Deployment workflow**

</div>

---

## 📑 Table of Contents

- [1.1 What is GitOps?](#11-what-is-gitops)
- [1.2 GitOps Principles](#12-gitops-principles)
- [1.3 Traditional CI/CD vs GitOps](#13-traditional-cicd-vs-gitops)
- [1.4 Example: Desired State in Git](#14-example-desired-state-in-git)
- [1.5 What is Argo CD?](#15-what-is-argo-cd)
- [1.6 Argo CD Architecture](#16-argo-cd-architecture)
  - [Architecture overview](#architecture-overview)
  - [Core components](#core-components-and-responsibilities)
  - [Component details](#component-details)
- [1.7 How Argo CD Works](#17-how-argo-cd-works)
- [1.8 Important Argo CD Concepts](#18-important-argo-cd-concepts)
- [1.9 GitOps vs Traditional CI/CD](#19-gitops-vs-traditional-cicd)
- [Key Takeaways](#-key-takeaways)
- [Official Documentation](#-official-documentation)

---

# Chapter 1: Introduction to GitOps & Argo CD

## 1.1 What is GitOps?

**GitOps is an operational approach for managing and delivering applications and infrastructure using Git as the source of truth for the desired system state.**

Instead of manually deploying or configuring applications, teams describe the desired state declaratively (for example, using Kubernetes YAML, Helm charts, or Kustomize) and store those definitions in a version-controlled Git repository.

A GitOps controller, such as **Argo CD** or **Flux CD**, observes the repository and the target environment. It compares the declared state with the live state and reconciles differences according to its configuration.

### GitOps in simple terms

| Element | Responsibility |
|---|---|
| **Git** | Stores the desired configuration of applications and infrastructure. |
| **Kubernetes** | Runs the actual applications and resources. |
| **GitOps controller** | Observes Git and the cluster, compares their states, and coordinates reconciliation. |
| **Reconciliation** | Brings the live environment toward the declared desired state. |

> 💡 **Think of Git as the blueprint and Kubernetes as the running building.** The GitOps controller checks whether the running environment matches the blueprint.

### Desired state vs live state

- **Desired state:** What the configuration in Git declares should exist.
- **Live state:** What currently exists in the Kubernetes cluster.
- **Drift:** A difference between the desired state and the live state.
- **Reconciliation:** The process of detecting and correcting differences, subject to the controller's configuration.

---

## 1.2 GitOps Principles

GitOps is commonly described through four core principles.

### 1. Declarative

The desired state is described declaratively rather than through a sequence of manual commands.

For example, a Kubernetes Deployment manifest describes the required number of replicas and the container image.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

### 2. Versioned and immutable history

Desired configuration is stored in Git or another version-controlled system.

- Changes can be reviewed through pull requests.
- Git history provides an audit trail.
- Previous revisions can be inspected or restored.
- Branch protection and commit-signing policies can strengthen change control.

*Note: Git history is versioned; a repository is not automatically immutable. Immutability depends on repository controls and policy.*

### 3. Automated

A GitOps controller observes the desired state and the target environment.

- It detects changes in the source repository.
- It compares desired and live resources.
- It can synchronize changes automatically when automated sync is configured.
- Self-healing can correct certain live changes made outside Git when enabled.

### 4. Observable

Teams should be able to understand what is deployed and whether it is operating as expected.

- Application sync status.
- Resource health status.
- Git commit history.
- Deployment events and logs.
- Dashboards and notifications.

---

## 1.3 Traditional CI/CD vs GitOps

Both approaches automate software delivery, but they differ in how deployment changes reach Kubernetes.

### Traditional CI/CD approach — push-based deployment

```text
Developer
   |
   | Push application code
   v
Jenkins / GitHub Actions
   |
   | Build -> Test -> Build Docker image
   v
Container Registry
   |
   | Pipeline deploys manifests
   v
Kubernetes Cluster
   |
   v
Running Application
```

In this model, the CI/CD pipeline typically has credentials and permissions to connect to Kubernetes and deploy application changes.

### GitOps approach — pull-based reconciliation

```text
Developer
   |
   | Push application code
   v
CI Pipeline (Jenkins / GitHub Actions)
   |
   | Build -> Test -> Scan -> Build image
   v
Container Registry (e.g. AWS ECR)
   |
   | Update image tag in GitOps repository
   v
GitOps Repository
(desired Kubernetes configuration)
   |
   | Controller observes / pulls configuration
   v
Argo CD / Flux CD
   |
   | Compare and reconcile desired state
   v
Kubernetes Cluster
   |
   v
Running Application
```

### Key difference

In a GitOps workflow, the deployment controller running with access to the target cluster retrieves the desired configuration from Git and reconciles the cluster.

The CI pipeline generally does not need direct Kubernetes deployment credentials when Argo CD or another GitOps controller is responsible for deployment.

> **Important:** CI is still responsible for activities such as testing, building, scanning, and publishing container images. GitOps changes how the deployment configuration is delivered to the cluster; it does not replace the entire CI process.

---

## 1.4 Example: Desired State in Git

Suppose a Git repository contains this Kubernetes Deployment manifest:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

The desired state is:

| Property | Desired value |
|---|---|
| Application | `nginx` |
| Replicas | `3` |
| Container image | `nginx:1.27` |
| Container port | `80` |

### What happens if someone changes Kubernetes manually?

Imagine someone runs:

```bash
kubectl scale deployment nginx --replicas=5
```

The live cluster now has five replicas, while Git still declares three.

This difference is called **configuration drift**.

| State | Replica count |
|---|---:|
| Desired state (Git) | **3** |
| Live state (Kubernetes) | **5** |

A GitOps controller can detect this difference.

If the relevant automatic synchronization and self-healing behavior is configured, the controller can reconcile the cluster back to three replicas.

> ⚠️ **Note:** Drift correction depends on controller configuration. Detecting drift does not mean every manual change is automatically reverted.

---

## 1.5 What is Argo CD?

**Argo CD is a declarative, Kubernetes-native continuous delivery tool that implements GitOps principles.**

It monitors configured Git repositories and Kubernetes applications, compares the desired configuration in Git with the live state in the cluster, and provides mechanisms to synchronize the cluster with the desired state.

Argo CD is commonly used to deploy and manage applications on Kubernetes clusters, including:

- Amazon EKS
- Azure AKS
- Google GKE
- Self-managed Kubernetes clusters

### What does Argo CD do?

1. Connects to a configured Git repository.
2. Retrieves application configuration from the configured revision and path.
3. Generates Kubernetes manifests from supported sources.
4. Compares desired manifests with live cluster resources.
5. Reports synchronization and health status.
6. Synchronizes resources manually or automatically, depending on configuration.

**Official documentation:** [Argo CD Documentation](https://argo-cd.readthedocs.io/)

---

## 1.6 Argo CD Architecture

<<<<<<< HEAD
<img src="./argocd-arc.jpg" />
=======
Argo CD is made up of several components that work together to retrieve application configuration, generate manifests, compare desired and live state, and synchronize Kubernetes resources.
>>>>>>> 8d37efe (Chapter1)

### Architecture overview

```mermaid
flowchart TD
    DEV["Developer / Platform Engineer"] --> GIT["Git Repository<br/>Desired configuration"]
    GIT -->|"Fetch / revision"| REPO["Repository Server<br/>argocd-repo-server"]
    REPO -->|"Generated manifests"| CTRL["Application Controller<br/>argocd-application-controller"]
    CTRL <-->|"Read live state / apply changes"| KAPI["Kubernetes API Server"]
    KAPI --> WORK["Kubernetes Resources<br/>Deployments · Services · Pods"]

    USER["User / CLI / Automation"] --> API["Argo CD API Server<br/>argocd-server"]
    API --> CTRL

    IDP["Dex / OIDC Identity Provider<br/>(optional)"] -. "Authentication" .-> API
    REDIS[("Redis Cache")] -. "Cache" .-> API
    REDIS -. "Cache" .-> REPO

    APPSET["ApplicationSet Controller"] -. "Generates Applications" .-> CTRL
    NOTIFY["Notifications Controller"] -. "Application event notifications" .-> USER
```

> 💡 **Architecture principle:** Git stores the desired state. Argo CD retrieves and renders that configuration, compares it with the live cluster state, and coordinates synchronization.

### Main architecture components

1. Git Repository
2. Argo CD API Server
3. Repository Server (Repo Server)
4. Application Controller
5. Redis
6. Dex / Identity Provider (optional)
7. Kubernetes API Server
8. ApplicationSet Controller
9. Notifications Controller

### Core components and responsibilities

| Component | Kubernetes workload | Responsibility |
|---|---|---|
| **API Server** | `argocd-server` | Web UI, CLI, REST/gRPC API, authentication, authorization, RBAC, and application operations. |
| **Repository Server** | `argocd-repo-server` | Retrieves repositories and generates Kubernetes manifests from YAML, Helm, Kustomize, Jsonnet, and configured plugins. |
| **Application Controller** | `argocd-application-controller` | Compares desired and live state, reports differences, assesses health, and coordinates reconciliation/synchronization. |
| **Redis** | `argocd-redis` | Caches application and repository-related information to improve performance. |
| **Dex Server (optional)** | `argocd-dex-server` | Supports identity integration with external identity providers in applicable configurations. |
| **ApplicationSet Controller** | `argocd-applicationset-controller` | Generates and manages multiple Argo CD Applications using generators and templates. |
| **Notifications Controller** | `argocd-notifications-controller` | Sends application and deployment status notifications through configured integrations. |

*The exact components and workload configuration depend on the Argo CD version and installation method.*

### Component details

#### A. API Server

The API Server is the entry point for users and external systems.

**Responsibilities:**

- Provides the Argo CD Web UI.
- Handles Argo CD CLI and API requests.
- Supports authentication and authorization.
- Enforces configured RBAC permissions.
- Provides application management operations.
- Handles sync and rollback requests.
- Receives configured Git webhook events.

Example commands:

```bash
# Login to Argo CD
argocd login argocd.example.com

# List applications
argocd app list

# Synchronize an application
argocd app sync my-app
```

These commands communicate with the Argo CD API Server.

#### B. Repository Server (Repo Server)

The Repo Server retrieves application configuration from Git and generates the Kubernetes manifests Argo CD needs for comparison and synchronization.

**Supported configuration sources include:**

- Plain Kubernetes YAML.
- Helm charts.
- Kustomize.
- Jsonnet.
- Config Management Plugins.

Example repository:

```text
my-application/
├── deployment.yaml
├── service.yaml
├── configmap.yaml
└── ingress.yaml
```

For Helm and Kustomize applications, the Repo Server renders the configured source into Kubernetes manifests.

> **Important:** The Repo Server generates manifests. It does not directly create or manage Pods in Kubernetes.

#### C. Application Controller

The Application Controller is responsible for monitoring and reconciling application state.

**It monitors:**

- Desired state from Git.
- Live state in the Kubernetes cluster.
- Application health.
- Application synchronization status.

Example:

Git declares:

```yaml
spec:
  replicas: 3
```

Someone manually changes the Deployment:

```bash
kubectl scale deployment nginx --replicas=1
```

| State | Replica count |
|---|---:|
| Desired state (Git) | **3** |
| Live state (Kubernetes) | **1** |

Argo CD identifies the difference and reports **`OutOfSync`**.

If automated synchronization and self-healing are enabled, Argo CD can reconcile the cluster back to three replicas.

#### D. Redis

Redis is Argo CD's caching layer.

It helps reduce repeated work by caching information used during application and repository processing.

Redis is not the primary persistent database for Argo CD. Its cache can be rebuilt.

#### E. Dex Server

Dex can integrate Argo CD with external identity providers through OpenID Connect (OIDC).

Example authentication flow:

```text
Employee
   |
   v
External Identity Provider
(e.g. Google Workspace)
   |
   v
Dex / OIDC
   |
   v
Argo CD Authentication
   |
   v
RBAC Authorization
```

Depending on the identity provider and configuration, Argo CD can also integrate with OIDC providers directly without Dex.

#### F. ApplicationSet Controller

Suppose an organization has 20 microservices and three environments:

- Development
- Staging
- Production

Managing 60 Argo CD Applications individually can become difficult.

The ApplicationSet Controller automates Application generation using **generators and templates**. This helps manage applications across multiple repositories, clusters, and environments.

#### G. Notifications Controller

The Notifications Controller sends notifications about application events, such as:

- Application synchronization succeeded.
- Application synchronization failed.
- Application became unhealthy.
- Application entered an `OutOfSync` state.

It supports configured integrations such as Slack, email, and other notification services.

---

## 1.7 How Argo CD Works

Consider an application running on an AWS EKS cluster.

### Example Git repository

```text
eks-gitops/
│
├── applications/
│   ├── frontend/
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   │
│   └── backend/
│       ├── deployment.yaml
│       └── service.yaml
│
└── argocd/
    └── application.yaml
```

Suppose an Argo CD Application points to the `applications/frontend` directory.

### GitOps deployment lifecycle

```mermaid
flowchart TD
    A["1. Developer commits and pushes change"] --> B["2. Argo CD detects repository change"]
    B --> C["3. Repo Server fetches and renders configuration"]
    C --> D["4. Application Controller compares desired and live state"]
    D --> E{"5. Are the states different?"}
    E -->|"No"| F["Application is Synced"]
    E -->|"Yes"| G["6. Sync is initiated"]
    G --> H["7. Kubernetes controllers reconcile workloads"]
    H --> I["8. Argo CD reports sync and health status"]
```

### Step-by-step explanation

1. **Developer pushes a change**  
   The developer commits and pushes application or Kubernetes manifest changes to GitHub.

2. **Argo CD detects the change**  
   Argo CD periodically checks the repository. A configured Git webhook can also notify the Argo CD API Server to accelerate change detection.

3. **Repo Server retrieves the configuration**  
   The Repo Server retrieves the required Git revision and renders Helm, Kustomize, or other supported configuration sources into Kubernetes manifests.

4. **Application Controller compares states**  
   The Application Controller compares the desired manifests with the live resources in Kubernetes.

5. **Argo CD identifies differences**  
   If the desired and live states differ, the application is reported as `OutOfSync`.

6. **Synchronization happens**  
   If automated sync is enabled, Argo CD applies the required changes. Otherwise, an authorized user can initiate a manual sync.

7. **Kubernetes updates workloads**  
   Kubernetes controllers reconcile the Deployment, ReplicaSets, and Pods to reach the requested state.

8. **Argo CD reports application status**  
   Argo CD monitors the resources and displays their synchronization status and health.

---

## 1.8 Important Argo CD Concepts

| Concept | Meaning |
|---|---|
| **Application** | Represents a deployed application, its source repository/path, and destination cluster/namespace. |
| **Project** | Groups Applications and restricts which sources, destinations, and resource types they can use. |
| **Sync** | Applies the desired configuration to the destination cluster. |
| **Auto Sync** | Automatically synchronizes when Argo CD detects changes in the desired source. |
| **Self Heal** | Corrects live-state drift when the live cluster is changed outside the GitOps source, when enabled. |
| **Prune** | Deletes managed resources that are no longer defined in the desired source, when pruning is enabled. |
| **Health** | Reports the health status of application resources. |
| **App of Apps** | Uses a parent Argo CD Application to manage other Argo CD Applications. |
| **ApplicationSet** | Generates and manages multiple Argo CD Applications from templates and generators. |
| **Rollback** | Restores a previous application state using supported Argo CD operations and configuration. |

### Sync, Auto Sync, Self Heal, and Prune

These features are related, but they are not the same:

| Feature | What it does |
|---|---|
| **Manual Sync** | An authorized user starts synchronization. |
| **Auto Sync** | Argo CD automatically synchronizes detected Git changes. |
| **Self Heal** | Argo CD corrects certain live-state changes made outside Git. |
| **Prune** | Argo CD deletes managed resources removed from the desired source, when enabled. |

> ⚠️ **Important:** Auto Sync, Self Heal, and Prune are separate settings. Enabling one does not automatically enable the others.

---

## 1.9 GitOps vs Traditional CI/CD

| Feature | Traditional CI/CD (Jenkins, GitLab CI) | GitOps (Argo CD, Flux CD) |
|---|---|---|
| **Pipeline direction** | CI/CD pipeline pushes changes into the cluster. | In-cluster controller pulls desired configuration from Git. |
| **Source of truth** | Often pipeline definitions and deployment files. | Git repository containing manifests, Helm charts, Kustomize, etc. |
| **Security model** | CI/CD system typically needs cluster deployment credentials. | GitOps controller holds the permissions needed for its target cluster. |
| **Rollback approach** | Often rerun a pipeline with an earlier revision or artifact. | Revert the Git change or restore a previous desired revision, then synchronize. |
| **Drift detection** | Often needs additional tooling or configuration. | Continuous comparison is built into GitOps controllers. |
| **Auditability** | Pipeline logs and deployment records. | Git history plus controller and cluster records. |
| **Self-healing** | Requires additional automation. | Supported by Argo CD when self-heal is configured. |

**In short:** GitOps makes the desired deployment configuration reviewable and version-controlled in Git, while a controller continuously compares and reconciles the target environment.

---

## 🎯 Key Takeaways

- **Git is the source of truth** for the declared desired state.
- **GitOps is declarative**: configuration describes what should run.
- **CI builds and publishes** application artifacts; GitOps CD deploys the declared configuration.
- **Argo CD monitors Git** and compares desired state with live Kubernetes resources.
- **Repo Server renders manifests**; the Application Controller coordinates comparison and reconciliation.
- **OutOfSync** means desired and live state differ; it does not by itself mean the application is unhealthy.
- **Auto Sync, Self Heal, and Prune** are separate capabilities and should be configured deliberately.
- **Pull-based reconciliation** reduces the need for CI systems to hold direct cluster deployment credentials.

<div align="center">

### 💡 Remember

> **Git defines the desired state. Argo CD observes, compares, and reconciles Kubernetes to match it.**

</div>

---

## 🔗 Official Documentation

- [Argo CD Documentation](https://argo-cd.readthedocs.io/)
- [Argo CD Architecture](https://argo-cd.readthedocs.io/en/stable/operator-manual/architecture/)
- [Argo CD Getting Started](https://argo-cd.readthedocs.io/en/stable/getting_started/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [OpenGitOps Principles](https://opengitops.dev/)

---

<div align="center">
<sub>Learning notes · Chapter 1 · GitOps · Argo CD · Kubernetes</sub>
</div>
