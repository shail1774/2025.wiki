To add a new Kubernetes cluster into an existing FluxCD GitOps setup with an Azure Git repository, follow these general steps:

Steps to Add a New Cluster into Existing FluxCD GitOps Setup
Prepare the New Cluster

Create or have access to the new Kubernetes cluster (e.g., AKS in Azure).

Ensure kubectl is configured to communicate with this new cluster.

Bootstrap FluxCD on the New Cluster
Using the same Git repository, bootstrap FluxCD on the new cluster to sync with the existing GitOps repo:

bash
flux bootstrap git \
  --url=git@ssh.dev.azure.com:v3/ORG/PROJECT/REPO \
  --branch=main \
  --path=clusters/<new-cluster-folder> \
  --personal=false \
  --owner=ORG \
  --repository=REPO \
  --token-auth
Replace placeholders with actual organization, project, repo names, and path.

The --path argument should point to a unique folder for the new cluster manifests inside the Git repository.

Create Cluster-Specific Manifests in Repo

Inside the Git repository, create a directory named for the new cluster under clusters/.

Add cluster-specific manifests such as:

kustomization.yaml referencing relevant app deployment manifests.

Cluster-specific namespace, ingress, config, or secrets manifests.
Example:

text
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
metadata:
  name: new-cluster
spec:
  interval: 5m
  path: ./apps/base
  prune: true
  sourceRef:
    kind: GitRepository
    name: flux-system
    namespace: flux-system
Configure Multi-Cluster Structure (Optional)

In cases where multi-cluster management is required, organize repository folders per cluster (clusters/cluster1, clusters/cluster2).

Apply cluster selectors or specify cluster contexts in Flux manifests if needed.

Commit and Push Changes

Commit all changes (folder and manifests) related to the new cluster to the Git repository.

Flux on the new cluster will sync with the repo and deploy resources as configured.

Verify Flux Sync and Resources on New Cluster

On the new cluster, check Flux status:

bash
flux get kustomizations
flux get sources git
Ensure apps are reconciled correctly.

Important Notes
Use consistent GitOps repository organization for multi-cluster management.

Utilize namespaces and labels to isolate resources if sharing clusters.

Automate cluster additions by scripting Flux bootstrap and Git repo updates if managing many clusters.

Ensure Git access credentials and SSH keys are handled and secured properly.

This process integrates a new cluster with an existing FluxCD-based GitOps repository hosted on Azure, enabling Git-driven configuration and application delivery across clusters.