# Argo CD: ApplicationSet vs App of Apps
Both App of Apps and ApplicationSet are patterns used in Argo CD to manage multiple Kubernetes applications through GitOps.

However, they solve slightly different problems.

The easiest way to remember the difference is:
- App of Apps: One parent Argo CD Application manages multiple child Argo CD Applications.
- ApplicationSet: One ApplicationSet controller automatically generates multiple Argo CD Applications using templates and generators.
Both help you manage applications centrally, but the way they create and manage child applications is different.

Let's understand both with production-ready scenarios, architecture, YAML examples, and a decision guide.

**App of Apps uses explicitly defined child Application manifests. ApplicationSet generates child Application manifests dynamically from a template**

```mermaid
flowchart LR
    subgraph A["App of Apps"]
        P[Parent Application] --> C1[frontend.yaml<br/>Application]
        P --> C2[backend.yaml<br/>Application]
        P --> C3[redis.yaml<br/>Application]
    end
    subgraph B["ApplicationSet"]
        G[Generator<br/>list of values] --> S[ApplicationSet<br/>controller]
        T[One template] --> S
        S --> D1[app-dev]
        S --> D2[app-staging]
        S --> D3[app-prod]
    end
```

## 1. App of Apps pattern

### What is App of Apps?

App of Apps is a design pattern in which you create one parent Argo CD Application that manages multiple child Argo CD Applications.

Instead of creating and managing 20 applications individually through the Argo CD UI, you create one parent application that points to a Git directory containing all the child Application YAML files.

The parent Application deploys those child Application objects into the Argo CD control-plane cluster.

So instead of creating 20 applications one by one in the Argo CD UI, you create only the parent. The parent then creates the child Application objects in the cluster where Argo CD runs.

> **Note:** App of Apps is only a pattern. It is not a separate controller. The parent is a normal Argo CD Application.
***Production use case***

### Architecture
 
```mermaid
flowchart TD
    Dev[DevOps engineer] -->|git push| Git[(Git repository)]
    Dev -->|kubectl apply, one time| Root[Parent app<br/>ecommerce-prod]
    Git -->|reads apps/ folder| Root
    Root --> F[ecommerce-frontend]
    Root --> B[ecommerce-backend]
    Root --> R[ecommerce-redis]
    Root --> O[other child apps]
    F --> K[(Kubernetes cluster)]
    B --> K
    R --> K
    O --> K
```
 
### Production use case
 
Your company runs an e-commerce platform on Kubernetes.
 
| Application | Purpose |
|---|---|
| frontend | React frontend |
| backend | Java/Python APIs |
| redis | Cache |
| postgresql | Database |
| ingress-nginx | Ingress controller |
| monitoring | Prometheus and Grafana |
| logging | Loki |  

You want to manage all these applications from a single parent Application.

> **Note:** The community `ingress-nginx` controller was retired in 2026 and no longer gets security fixes. For a new setup, choose a Gateway API implementation or another maintained ingress controller.

### Git repository structure

**Option A: everything in one repository**


```text
ecommerce-gitops/
├── root-app/
│   └── application.yaml        # parent app
├── apps/                       # child Application files
│   ├── frontend.yaml
│   ├── backend.yaml
│   ├── redis.yaml
│   ├── postgresql.yaml
│   ├── ingress.yaml
│   ├── monitoring.yaml
│   └── logging.yaml
└── applications/               # Kubernetes manifests
    ├── frontend/
    │   ├── deployment.yaml
    │   ├── service.yaml
    │   ├── configmap.yaml
    │   └── external-secret.yaml
    ├── backend/
    │   ├── deployment.yaml
    │   ├── service.yaml
    │   ├── configmap.yaml
    │   └── external-secret.yaml
    ├── redis/
    │   ├── deployment.yaml
    │   └── service.yaml
    └── ...
```

**Option B: a separate GitOps repository**

Keep only `root-app/` and `apps/` in the GitOps repository. Keep the application manifests in one other repository, or in one repository per application.
 
> **Do not store plain Kubernetes Secrets in Git.** Base64 is not encryption. Use External Secrets Operator, Sealed Secrets or SOPS.

```text
ecommerce-gitops/
│
├── root-app/
│   └── application.yaml
│
└── apps/
│    ├── frontend.yaml
│    ├── backend.yaml
│    ├── redis.yaml
│    ├── postgresql.yaml
│    ├── ingress.yaml
│    └── monitoring.yaml
```
And rest applications code can keep in another signle repository or multiple repostory as per the app.

### Step 1: Create the parent Application
`root-app/application.yaml`
 
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ecommerce-prod
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/company/ecommerce-gitops.git
    targetRevision: main
    path: apps
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

What happens here?

- Argo CD connects to your Git repository.
- It reads the apps/ directory.
- It discovers all child Application manifests.
- It creates the child Applications in the argocd namespace.

### Step 2: Create a child Application

`apps/frontend.yaml`
 
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ecommerce-frontend
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/company/ecommerce-gitops.git
    targetRevision: main
    path: applications/frontend
  destination:
    server: https://kubernetes.default.svc
    namespace: frontend
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

Create one file like this for each application.

### Step 3: Commit and push to Git
 
Argo CD reads from Git, not from your laptop. Push the files before you deploy the parent.
 
```bash
git add root-app apps applications
git commit -m "Add ecommerce App of Apps"
git push origin main
```

### Step 4: Deploy the parent
 
```bash
kubectl apply -f root-app/application.yaml
kubectl get applications -n argocd
```
 
Expected result:
 
```text
NAME                   SYNC STATUS
ecommerce-prod         Synced
ecommerce-frontend     Synced
ecommerce-backend      Synced
ecommerce-redis        Synced
ecommerce-postgresql   Synced
ecommerce-ingress      Synced
ecommerce-monitoring   Synced
ecommerce-logging      Synced
```

***Important:*** App of Apps is a pattern, not a separate Argo CD controller. The parent is an ordinary Argo CD Application.

### When to use App of Apps
 
- You have a fixed set of applications.
- You want one central parent to manage them.
- Your platform has many independent services.
- You want to group applications by environment or platform.
- You want to manage infrastructure and business applications through Git.

### Real production example:

Your production Kubernetes cluster has 15 applications:
- 5 microservices
- 2 databases
- 1 Redis
- 1 ingress controller
- 1 cert-manager
- 1 monitoring stack
- 1 logging stack
- 3 other platform services
You can create one parent Application called production-platform, and it manages all 15 child Applications.

You don't need to create an ApplicationSet just because you have multiple applications.

> **Security warning:** App of Apps is an admin-level pattern. Anyone who can change the parent repository can get powerful control through Argo CD. Protect the repository, limit who can approve changes, and use restricted AppProjects.

## 2. ApplicationSet pattern

### What is ApplicationSet?

ApplicationSet is a Kubernetes custom resource managed by the ApplicationSet controller.

It automatically generates multiple Argo CD Applications using:
1. **Generators**: give the list of values (clusters, folders and so on).
2. **Template**: the Application layout where those values are filled in.
Think of it this way:

You define one Application template, and ApplicationSet creates multiple Applications by replacing template variables with generated values.

Unlike App of Apps, you don't need to manually write every child Application YAML.

ApplicationSet is particularly useful for large-scale deployments, multiple clusters, and multiple environments.

### Use case 1: One application, many clusters
 
| Cluster | Environment | Application |
|---|---|---|
| eks-dev | Development | Payment API |
| eks-staging | Staging | Payment API |
| eks-prod | Production | Payment API |

You want to deploy the same application to all three clusters.

Without ApplicationSet, you would maintain three separate Argo CD Application YAML files.

With ApplicationSet, you maintain one template.

```mermaid
flowchart LR
    Git[(payment-gitops<br/>base + overlays)] --> AS
    L[List generator<br/>dev, staging, prod] --> AS[ApplicationSet<br/>payment-api]
    AS --> A1[payment-api-dev]
    AS --> A2[payment-api-staging]
    AS --> A3[payment-api-prod]
    A1 --> C1[(eks-dev)]
    A2 --> C2[(eks-staging)]
    A3 --> C3[(eks-prod)]
```

#### Step 1: Register your clusters in Argo CD

The first value is the context name from your kubeconfig. `--name` sets the name shown in Argo CD.
 
```bash
argocd cluster add <dev-context> --name eks-dev
argocd cluster add <staging-context> --name eks-staging
argocd cluster add <prod-context> --name eks-prod
```
These commands register the clusters with Argo CD. They should be configured with appropriate credentials and permissions.
 
Give these registrations only the permissions they need. Use `argocd cluster list` to see each cluster's server URL.


#### Step 2: Create the ApplicationSet
payment-appset.yaml`
 
The `url` values below are examples. They must match the server URLs of your registered clusters.
 
```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: payment-api
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions:
    - missingkey=error
  generators:
    - list:
        elements:
          - cluster: eks-dev
            url: https://dev-api.example.com
            environment: dev
          - cluster: eks-staging
            url: https://staging-api.example.com
            environment: staging
          - cluster: eks-prod
            url: https://prod-api.example.com
            environment: prod
  template:
    metadata:
      name: 'payment-api-{{.environment}}'
    spec:
      project: default
      source:
        repoURL: https://github.com/company/payment-gitops.git
        targetRevision: main
        path: 'apps/payment-api/overlays/{{.environment}}'
      destination:
        server: '{{.url}}'
        namespace: payment
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
          - CreateNamespace=true
```

#### Step 3: Apply the ApplicationSet

```bash
kubectl apply -f payment-appset.yaml
kubectl get applications -n argocd
```

Expected Result:

```text
NAME                  SYNC STATUS
payment-api-dev       Synced
payment-api-staging   Synced
payment-api-prod      Synced
```

Notice something important:

You created only ONE ApplicationSet YAML, but Argo CD generated THREE Application resources.

Each generated Application has:
- A different name.
- A different destination cluster.
- A different Git overlay.
- The same overall Application template.
This is the biggest advantage of ApplicationSet.

#### Git repository structure
 
```text
payment-gitops/
└── apps/
    └── payment-api/
        ├── base/
        │   ├── deployment.yaml
        │   ├── service.yaml
        │   └── kustomization.yaml
        └── overlays/
            ├── dev/
            │   └── kustomization.yaml
            ├── staging/
            │   └── kustomization.yaml
            └── prod/
                └── kustomization.yaml
```
 
| Setting | DEV | STAGING | PROD |
|---|---|---|---|
| Replicas | 1 | 2 | 5 |
| CPU request | 100m | 250m | 500m |
| Memory request | 128Mi | 256Mi | 512Mi |
| App mode | Debug | Testing | Production |
 
The ApplicationSet generates the Applications, while Kustomize manages the environment-specific Kubernetes resources.

This separation is useful in real production environments.

### Production use case 2: Multiple applications deployed to multiple clusters***

Now let's take a more advanced example.

Suppose you have:

Applications:
- payment-api
- order-api
- user-api
Clusters:
- EKS-STAGING
- EKS-PROD
Your requirement is:

Deploy all three applications to both clusters.
You can achieve this using the Matrix generator, which combines the output of two generators.


```mermaid
flowchart LR
    G[Git generator<br/>payment, order, user] --> M[Matrix generator<br/>3 x 2]
    C[Cluster generator<br/>staging, prod] --> M
    M --> S[3 apps on eks-staging]
    M --> P[3 apps on eks-prod]
```
First, give each cluster a label:
 
```bash
argocd cluster set eks-staging --label environment=staging
argocd cluster set eks-prod --label environment=prod
```


For example:

Then create the ApplicationSet. The `microservices` AppProject must already exist and allow these clusters and namespaces.
 
```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: microservices
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions:
    - missingkey=error
  generators:
    - matrix:
        generators:
          # Generator 1: find applications
          - git:
              repoURL: https://github.com/company/gitops.git
              revision: main
              directories:
                - path: apps/*
          # Generator 2: find clusters
          - clusters:
              selector:
                matchExpressions:
                  - key: environment
                    operator: In
                    values:
                      - staging
                      - prod
  template:
    metadata:
      name: '{{.path.basename}}-{{.nameNormalized}}'
    spec:
      project: microservices
      source:
        repoURL: https://github.com/company/gitops.git
        targetRevision: main
        path: '{{.path.path}}/overlays/{{.metadata.labels.environment}}'
      destination:
        server: '{{.server}}'
        namespace: '{{.path.basename}}'
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
          - CreateNamespace=true
```
 
Git structure:
 
```text
gitops/
└── apps/
    ├── payment-api/
    │   ├── base/
    │   └── overlays/ (staging, prod)
    ├── order-api/
    │   ├── base/
    │   └── overlays/ (staging, prod)
    └── user-api/
        ├── base/
        └── overlays/ (staging, prod)
```
 

The Git generator discovers three directories.

The Cluster generator discovers two production clusters.

The Matrix generator combines the two outputs:

3 applications × 2 clusters = 6 generated Applications.

You can also change the cluster selector to target staging clusters instead.

The Matrix generator is particularly useful for this type of deployment.

### Types of ApplicationSet generators
| Generator | What it does | Practical use |
|---|---|---|
| List | Uses values you type in | Fixed cluster list |
| Cluster | Finds clusters registered in Argo CD | Deploy to selected clusters |
| Git (directories) | Finds folders in Git | One app per folder |
| Git (files) | Reads JSON/YAML files in Git | Config for each environment |
| Matrix | Combines two generators | Many apps x many clusters |
| Merge | Merges generator results | Override settings for one cluster |
| SCM Provider | Finds repositories in an organisation | Auto-deploy new repositories |
| Pull Request | Finds open pull requests | Preview environments |
| Cluster Decision Resource | Asks an external resource which clusters to use | Advanced cluster management |
| Plugin | Gets values from your own service | Custom automation |
| OCI | Reads folders or files from OCI artifacts | Artifact-based deployment |
 
Official documentation: <https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators/>

## 3. Which pattern should you use?
 
| Scenario | Requirement | Recommended | Why |
|---|---|---|---|
| 1 | One cluster, 15 fixed applications | App of Apps | Fixed list, simple central control |
| 2 | Payment API on DEV, STAGING and PROD | ApplicationSet | One template, easy to add a cluster |
| 3 | 30 microservices on 5 clusters | ApplicationSet with Matrix | Avoids 150 hand-written files |
| 4 | Platform setup first, then business apps | Both together | Fixed platform apps plus generated workloads |

```mermaid
flowchart TD
    Q1{Same layout repeated across<br/>many apps or clusters?}
    Q1 -->|No| A[App of Apps]
    Q1 -->|Yes| Q2{Also have fixed<br/>platform components?}
    Q2 -->|No| B[ApplicationSet]
    Q2 -->|Yes| C[Use both]
```
## 4. Using both together
 
This is a useful production design. Example: three EKS clusters (development, staging, production) with platform tools and microservices.

### Architecture
 
```mermaid
flowchart TD
    Root[Root Application] --> P[Platform Applications<br/>ingress, cert-manager,<br/>monitoring, logging]
    Root --> AS[ApplicationSets<br/>microservices, cluster add-ons]
    AS --> M[Generated Applications]
    P --> C[(EKS dev / staging / prod)]
    M --> C
```

## Repository structure
 
```text
company-gitops/
├── bootstrap/
│   └── root-app.yaml
├── platform/
│   ├── ingress.yaml
│   ├── cert-manager.yaml
│   ├── monitoring.yaml
│   └── logging.yaml
├── application-sets/
│   ├── microservices.yaml
│   └── cluster-addons.yaml
└── applications/
    ├── payment-api/
    ├── order-api/
    ├── user-api/
    └── notification-api/
```
 
### Root Application
 
The root app has to read two folders, so it uses `recurse` with an `include` filter.
 
`bootstrap/root-app.yaml`
 
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: platform-root
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/company/company-gitops.git
    targetRevision: main
    path: .
    directory:
      recurse: true
      include: '{platform/*.yaml,application-sets/*.yaml}'
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

How it works:
 
1. The root app creates the platform Applications and the ApplicationSets.
2. Platform Applications deploy the fixed infrastructure.
3. ApplicationSets generate the business Applications.
4. Generated Applications deploy to the right clusters.

### Deployment order
 
This setup does **not** guarantee that platform apps finish before business apps. To control order:
 
**1. Add sync waves** (lower numbers go first):
 
```yaml
metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "0"   # platform apps; use "1" for ApplicationSets
```

**2. Turn on health checks for child Applications.** Argo CD does not check child Application health by default, so add this to `argocd-cm`:
 
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
  labels:
    app.kubernetes.io/name: argocd-cm
    app.kubernetes.io/part-of: argocd
data:
  resource.customizations.health.argoproj.io_Application: |
    hs = {}
    hs.status = "Progressing"
    hs.message = ""
    if obj.status ~= nil then
      if obj.status.health ~= nil then
        hs.status = obj.status.health.status
        if obj.status.health.message ~= nil then
          hs.message = obj.status.health.message
        end
      end
    end
    return hs
```
 
 > **Limit:** A wave on an ApplicationSet orders only the ApplicationSet object. It does not wait for every generated Application to become healthy.

 ## 5. Production safety checklist
 
- Protect both the App of Apps and ApplicationSet repositories with branch rules and reviews.
- Restrict clusters, namespaces and resource types using AppProjects.
- Do not let untrusted users control templated fields, especially `project`.
- Be careful with `prune: true`. Removing something from Git can delete it from the cluster.
- Deleting an ApplicationSet also deletes its Applications and, by default, their resources. To keep the resources, set `spec.syncPolicy.preserveResourcesOnDeletion: true`.
- Consider manual sync or an approval step for production.
 