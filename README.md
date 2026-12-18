<<<<<<< HEAD
# Introduction to GitOps and Argo CD

# Chapter 1: Intro to GitOps & ArgoCD

## 1.1 What is GitOps?

GitOps is a modern approach to **continuous delivery (CD)** for Kubernetes and cloud-native applications. It uses Git repositories as the single source of truth for declaring the desired state of your system.

Instead of manually deploying or configuring applications, everything (apps, infrastructure, policies) is written as **declarative code** (YAML/JSON) and stored in Git. A GitOps operator (like ArgoCD) continuously ensures the cluster matches what’s in Git.

**In simple terms:**

-   **Git** stores what the infrastructure and applications should look
    like.
-   **Kubernetes** runs the actual infrastructure and applications.
-   **GitOps controller** compares the actual state with the desired
    state.
-   **Reconciliation** brings the cluster back in line with the desired
    state.

---

## 1.2 GitOps Principles

GitOps is built on four key principles:

1. **Declarative**

   * The desired state of the system is described declaratively (e.g., YAML manifests).
   * Example: A Deployment manifest defines how many replicas and which container image.

2. **Versioned & Immutable**

   * Desired state is stored in Git (or another versioned system).
   * Every change is auditable and traceable.

3. **Automated**

   * A controller (like ArgoCD) continuously watches Git and the cluster.
   * If there’s drift (difference), it automatically applies changes.

4. **Observable**

   * System health and deployment status are visible.
   * Git history + dashboards + alerts provide observability.

---

## 1.3 Traditional CI/CD vs GitOps

### Traditional CI/CD approach

``` text
Developer
   |
   | Push application code
   v
Jenkins / GitHub Actions
   |
   | Build -> Test -> Build Docker image -> Deploy
   v
Kubernetes Cluster
   |
   | Pipeline pushes deployment changes
   v
Running Application
```

In this model, the CI/CD pipeline typically has credentials and
permissions to deploy directly to the Kubernetes cluster.

### GitOps approach

``` text
Developer
   |
   | Push application code
   v
CI Pipeline (Jenkins / GitHub Actions)
   |
   | Build -> Test -> Scan -> Push Docker image
   v
Container Registry (e.g. AWS ECR)
   |
   | Update image tag in GitOps repository
   v
GitOps Repository (desired Kubernetes configuration)
   |
   | GitOps controller pulls configuration
   v
Argo CD / Flux CD
   |
   | Reconciles desired state
   v
Kubernetes Cluster
   |
   v
Running Application
```

**Key difference:** In GitOps, the deployment controller pulls
configuration from Git. The CI pipeline generally does not need direct
deployment credentials for the Kubernetes cluster.

---

## 1.4 Example: Desired state in Git

Suppose a Git repository contains this Kubernetes Deployment manifest:

``` yaml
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

-   Application: `nginx`
-   Replicas: `3`
-   Container image: `nginx:1.27`

### What happens if someone changes Kubernetes manually?

Imagine someone runs:

``` bash
kubectl scale deployment nginx --replicas=5
```

The live cluster now has 5 replicas, while Git still declares 3.

A GitOps controller can detect this difference, known as **configuration
drift**.

If automatic synchronization and self-healing are configured, the
controller reconciles the cluster back to 3 replicas.

This is called **drift detection and reconciliation**.

> Note: Drift correction depends on the controller's configuration.
> GitOps does not necessarily reverse every manual change automatically
> unless the relevant reconciliation and self-healing behavior is
> enabled.

---

## 1.5. What is Argo CD?

**Argo CD is a declarative, Kubernetes-native continuous delivery tool
that implements GitOps principles.**

It continuously monitors Git repositories and Kubernetes applications,
compares the desired configuration in Git with the live state in the
cluster, and helps synchronize the cluster with the desired state.

Argo CD is commonly used to deploy and manage applications on Kubernetes
clusters, including Amazon EKS, Azure AKS, and Google GKE.

Official documentation: <https://argo-cd.readthedocs.io/>

---

## 1.6 Argo CD architecture

Argo CD consists of several major components:

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  API Server                          Provides the web UI, CLI, API
                                      access, authentication, and
                                      application operations.

  Repository Server (Repo Server)     Fetches Git repositories and
                                      generates Kubernetes manifests from
                                      sources such as plain YAML, Helm,
                                      and Kustomize.

  Application Controller              Monitors applications, compares
                                      desired and live state, reports
                                      differences, and performs
                                      reconciliation/synchronization.

  Redis                               Caches application and
                                      repository-related information to
                                      improve performance.

  Dex (optional)                      Supports identity integrations in
                                      applicable configurations.
  -----------------------------------------------------------------------

A simplified view:

``` text
                   Git Repository
                         |
                         | Fetch manifests
                         v
                  Repository Server
                         |
                         | Generated manifests
                         v
+--------------------------------------------------+
|                    Argo CD                       |
|                                                  |
|   API Server  <---->  Redis                      |
|       |                                          |
|       v                                          |
|   Application Controller                         |
|       |                                          |
+-------|------------------------------------------+
        |
        | Compare / Synchronize
        v
   Kubernetes API Server
        |
        v
   Kubernetes Resources
   (Deployments, Services, ConfigMaps, etc.)
```

---

## 1.7 How Argo CD works

Consider an application running on an AWS EKS cluster.

Example Git repository:

``` text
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

Suppose an Argo CD Application points to the `applications/frontend`
directory.

Argo CD follows this general workflow:

1.  Connects to the configured Git repository.
2.  Reads the Kubernetes configuration files from the configured path
    and revision.
3.  Generates the desired Kubernetes manifests.
4.  Compares the desired manifests with the live resources in the
    destination cluster.
5.  Reports whether the application is synchronized or out of sync.
6.  Synchronizes the cluster when requested manually or when automatic
    synchronization is configured.

---

## 1.8 Important Argo CD concepts

  -----------------------------------------------------------------------
  Concept                             Meaning
  ----------------------------------- -----------------------------------
  Application                         Represents a deployed application,
                                      its source repository/path, and
                                      destination cluster/namespace.

  Project                             Groups applications and restricts
                                      which sources, destinations, and
                                      resource types they can use.

  Sync                                Applies the desired configuration
                                      to the destination cluster.

  Auto Sync                           Automatically synchronizes when
                                      Argo CD detects changes in the
                                      desired source.

  Self Heal                           Corrects live-state drift when the
                                      live cluster is changed outside the
                                      GitOps source.

  Prune                               Deletes managed resources that are
                                      no longer defined in the desired
                                      source, when pruning is enabled.

  Health                              Reports the health status of
                                      application resources.

  App of Apps                         Uses a parent Argo CD Application
                                      to manage other Argo CD
                                      Applications.

  ApplicationSet                      Generates and manages multiple Argo
                                      CD Applications from templates and
                                      generators, useful for multiple
                                      clusters or environments.
  -----------------------------------------------------------------------

**Important:** Auto Sync, Self Heal, and Prune are separate settings.
Enabling one does not automatically enable the others.


---
## 1.9 GitOps vs Traditional CI/CD

| Feature                | Traditional CI/CD (Jenkins, GitLab CI)            | GitOps (ArgoCD, FluxCD)                               |
| ---------------------- | ------------------------------------------------- | ----------------------------------------------------- |
| **Pipeline Direction** | CI/CD pipelines push changes into cluster (push)  | Cluster pulls changes from Git (pull)                 |
| **Source of Truth**    | CI/CD pipeline definitions                        | Git repo (manifests, Helm charts, Kustomize, etc.)    |
| **Security Model**     | CI/CD needs cluster credentials (risk of leakage) | GitOps tools run in-cluster, no external creds needed |
| **Rollback**           | Re-run pipeline with old commit (manual)          | Checkout old Git commit → cluster auto-rolls back     |
| **Drift Detection**    | Manual, often missed                              | Continuous monitoring, auto-healing                   |
| **Auditability**       | Logs in CI/CD server                              | Git history (clear, versioned, signed if needed)      |

**In short:** GitOps reduces manual errors, improves security, and ensures production always matches Git.

---
=======
# ArgoCD-Complete-Course
>>>>>>> d6923888b4638c328d86651ebad256c2c9d6e67f
