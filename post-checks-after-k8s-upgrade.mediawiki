# Nodes and versions
kubectl get nodes -o wide

# System pods (kube-system / ingress / CNI)
kubectl -n kube-system get pods
kubectl get pods -A | grep -E 'ingress|cni|calico|cilium'

All nodes should be Ready and key controllers/CNI/Ingress pods Running with no restart storms.​

# CIS pods status
kubectl -n f5-ingress get pods -l app=f5-cis -o wide

# Detailed status and config
kubectl -n f5-ingress describe deployment f5-cis

# Logs for errors after upgrade
kubectl -n f5-ingress logs deploy/f5-cis | tail -n 50

Check that CIS connects to BIG‑IP, no auth/AS3 errors, and watches the expected namespaces/CRDs


# Ingress, VS, TS objects present and not in error
kubectl get ingress -A
kubectl get virtualserver -A 2>/dev/null
kubectl get transportserver -A 2>/dev/null

# Check a few key resources
kubectl describe ingress <name> -n <ns>
kubectl describe transportserver <ts-name> -n <ns>

Look for status conditions (Ready/Valid) and events indicating CIS has reconciled them correctly.

# Service and endpoints
kubectl -n <app-ns> get svc <svc-name> -o wide
kubectl -n <app-ns> get endpoints <svc-name> -o wide

# Backing pods
kubectl -n <app-ns> get pods -l app=<app-label> -o wide
kubectl -n <app-ns> describe pod <one-pod>


Endpoints should be populated and point to Running/Ready pods; no mismatch between Service selector and pod labels.

From inside the cluster:

bash
# From a debug pod, check app via ClusterIP
kubectl -n <app-ns> run netshoot --rm -it \
  --image=nicolaka/netshoot -- /bin/bash
curl -v http://<svc-name>.<app-ns>.svc.cluster.local:<port>/


From outside (user path via F5):

Use curl/browser against the VIP/hostname that BIG‑IP exposes and confirm 200/expected app response.​

In parallel, tail CIS logs to confirm it updates BIG‑IP pools/virtuals as pods change.


script for k8s post check after k8s upgrade

#!/usr/bin/env bash
set -euo pipefail

echo "=== Kubernetes Post-Upgrade Validation ==="

echo
echo "--- Cluster version & nodes ---"
kubectl version --short
kubectl get nodes -o wide

echo
echo "--- Core namespaces health ---"
for ns in kube-system kube-public default; do
  echo "Namespace: $ns"
  kubectl get pods -n "$ns"
done

echo
echo "--- Check for non-Running pods in all namespaces ---"
kubectl get pods -A \
  --field-selector=status.phase!=Running,status.phase!=Succeeded

echo
echo "--- API server, controller-manager, scheduler health (if visible) ---"
kubectl get pods -n kube-system | grep -E 'api|controller|sched' || true

echo
echo "--- Ingress / CNI / DNS components ---"
kubectl get pods -A | grep -Ei 'ingress|nginx|traefik|cilium|calico|weave|coredns' || true

echo
echo "--- Services & Endpoints sanity check ---"
kubectl get svc -A | head -n 30
echo
kubectl get endpoints -A | head -n 30

echo
echo "--- Check for CrashLoopBackOff / ImagePullBackOff ---"
kubectl get pods -A | grep -E 'CrashLoopBackOff|ImagePullBackOff' || echo "No crashlooping pods found."

echo
echo "--- Cluster events (recent) ---"
kubectl get events -A --sort-by=.lastTimestamp | tail -n 30

echo
echo "--- Node conditions ---"
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .status.conditions[*]}{.type}={.status};{end}{"\n"}{end}'

echo
echo "Post-upgrade validation basic checks completed."


This script covers node health, system namespaces, core add-ons (DNS/CNI/Ingress), pod phases, and recent events, which are standard post-upgrade checks.


echo "--- F5 CIS ---"
kubectl -n f5-ingress get pods
kubectl -n f5-ingress logs deploy/f5-cis | tail -n 50

1. List pods, services, endpoints
You can embed this in your script or run ad hoc:

bash
CRITICAL_NS=("charmin-mumbai" "payments" "auth")

for ns in "${CRITICAL_NS[@]}"; do
  echo "===== Namespace: $ns ====="
  echo "--- Pods ---"
  kubectl -n "$ns" get pods -o wide

  echo "--- Services ---"
  kubectl -n "$ns" get svc -o wide

  echo "--- Endpoints (check for <none>) ---"
  kubectl -n "$ns" get endpoints -o wide
done

Endpoints with ENDPOINTS <none> usually mean Service selectors do not match any pods, which is a common post-upgrade issue.

