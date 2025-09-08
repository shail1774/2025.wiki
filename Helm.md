# Helm

Helm: The APT for Kubernetes
Think of Helm as the "APT" or "YUM" for Kubernetes. Just like APT helps you manage software packages on a Linux system, Helm helps you manage applications on a Kubernetes cluster.

Why Use Helm?
Package Management
APT manages DEB packages (like .deb files) on Linux.

Helm manages Helm Charts (YAML files bundled together) in Kubernetes.

Version Control
APT can install specific versions of a package using:

sudo apt install nginx=1.18.0
Helm can do the same:

helm install my-nginx bitnami/nginx --version 13.0.0
This means you can easily roll back or upgrade applications.

Configuration Management
With APT, you can configure software via config files (like /etc/nginx/nginx.conf).

With Helm, you can override configuration values using a YAML file:

helm install my-nginx bitnami/nginx --values custom-values.yaml
This allows you to customize how the application is deployed.

Managing Dependencies
APT automatically resolves dependencies between packages.

Helm handles dependencies between Kubernetes components, like ensuring a database is ready before deploying a web app.

Why Helm Matters in Kubernetes
Kubernetes is a complex system with many moving parts (pods, deployments, services, etc.). Helm simplifies the process by packaging everything into reusable charts. It’s like having a one-click install for your entire application stack instead of manually creating each component.

Understanding Helm Components
1. Helm Charts
A Helm chart is a collection of files that describe a set of Kubernetes resources. It acts as a package for your Kubernetes application, similar to a DEB or RPM file in Linux.

Components of a Chart:
Chart.yaml: Metadata about the chart (name, version, etc.).
values.yaml: Default configuration values.
templates/: Directory containing Kubernetes manifests as templates.
charts/: Directory for chart dependencies.
README.md: Optional documentation.
Creating a Chart:
helm create myapp
This generates a new chart structure under the myapp directory.

Installing a Chart:
helm install my-nginx bitnami/nginx
Charts enable you to define complex applications, including deployments, services, config maps, and more, all bundled together for easy management.

2. Helm Repositories
A Helm repository is a place where Helm charts are stored and shared. It’s similar to a package repository in Linux (like APT or YUM repos).

Adding a Repository:
helm repo add bitnami https://charts.bitnami.com/bitnami
Listing Repositories:
helm repo list
Updating Repositories:
helm repo update
Repositories make it easy to organize, store, and distribute Helm charts, and they support versioning, so you can choose specific versions of a chart to install.

3. Helm Releases
A Helm release is a specific instance of a chart that has been deployed to your Kubernetes cluster. You can think of it as a deployed version of your application.

Creating a Release:
helm install myapp ./myapp

Listing Releases:
helm list

Upgrading a Release:
helm upgrade myapp ./myapp

Rolling Back a Release:
helm rollback myapp 1

Deleting a Release:
helm uninstall myapp

Releases are useful for tracking deployed versions, performing rollbacks in case of failures, and managing multiple instances of the same chart.

1. Installing NGINX using Helm
To deploy NGINX, we will use the Bitnami Helm chart.

Add the Bitnami repository:

helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
Install the NGINX Helm chart:

helm install my-nginx bitnami/nginx
Verify the installation:

helm list
kubectl get pods
Customize during Installation
To see available values for customization, run:

helm show values bitnami/nginx
To preview the manifest without deploying:

helm template my-nginx bitnami/nginx
2. Upgrading NGINX using Helm
To upgrade the NGINX release, we can change parameters or update the chart version.

Upgrade the release:

helm upgrade my-nginx bitnami/nginx --set service.type=NodePort
Check the upgrade status:

helm status my-nginx
3. Uninstalling NGINX using Helm
To remove the NGINX release from the cluster:

Uninstall the release:

helm uninstall my-nginx
Verify the uninstallation:

helm list
kubectl get pods

Step 1: Create the Helm Charts
Create the directory structure:

mkdir -p helm-repo/{payments,shipping}
cd helm-repo
Generate Helm charts for both services:

helm create payments
helm create shipping
Step 2: Customize the Helm Charts
BusyBox Deployment Template:
Here is the complete deployment template file for the BusyBox service:

apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-{{ .Chart.Name }}
  labels:
    app: {{ .Chart.Name }}
spec:
  replicas: 1
  selector:
    matchLabels:
      app: {{ .Chart.Name }}
  template:
    metadata:
      labels:
        app: {{ .Chart.Name }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
          command: ['sh', '-c', 'echo {{ .Values.appMessage }}; sleep 3600']
          imagePullPolicy: {{ .Values.image.pullPolicy }}
Payments Chart:
Update the values.yaml file in the payments chart:

image:
  repository: busybox
  tag: latest
  pullPolicy: IfNotPresent
appMessage: "Payments Service"
Update the deployment template (templates/deployment.yaml):

spec:
  containers:
    - name: payments
      image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
      command: ['sh', '-c', 'echo {{ .Values.appMessage }}; sleep 3600']
Shipping Chart:
Update the values.yaml file in the shipping chart:

image:
  repository: busybox
  tag: latest
  pullPolicy: IfNotPresent
appMessage: "Shipping Service"
Update the deployment template (templates/deployment.yaml):

spec:
  containers:
    - name: shipping
      image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
      command: ['sh', '-c', 'echo {{ .Values.appMessage }}; sleep 3600']
Step 3: Package the Charts
Package the payments chart:

helm package payments
Package the shipping chart:

helm package shipping
Create an index file:

helm repo index .
Step 4: Host the Helm Repo on GitHub
Create a new GitHub repository:

Name: helm-repo
Initialize a Git repo:

git init
git remote add origin https://github.com/username/helm-repo.git
Push the Helm charts to GitHub:

git add .
git commit -m "Add payments and shipping charts"
git push -u origin main
Configure GitHub Pages:

Go to the repo settings.
Enable GitHub Pages from the main branch.
Step 5: Using the Helm Repo
Add the Helm repo:

helm repo add myrepo https://username.github.io/helm-repo
helm repo update
Search for charts:

helm search repo myrepo
Install a service (e.g., payments):

helm install payments-service myrepo/payments
