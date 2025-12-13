**# Network policy**


update the pod newpod in charmin-mumbai namespace to use network policy allowing the pod to send and receive traffic only to and from the pods front and DB


Assume:

newpod has label: app=newpod
front pods have label: app=front
db pods have label: app=db
All are in namespace charmin-mumbai.

+++++++

apiVersion: v1
kind: Pod
metadata:
  name: newpod
  namespace: charmin-mumbai
  labels:
    app: newpod
---
apiVersion: v1
kind: Pod
metadata:
  name: front
  namespace: charmin-mumbai
  labels:
    app: front
---
apiVersion: v1
kind: Pod
metadata:
  name: db
  namespace: charmin-mumbai
  labels:
    app: db


+++++++++++++++++++

### Labels are required because NetworkPolicy uses label selectors, not pod names.

Step 2: NetworkPolicy for newpod ingress/egress
This policy isolates newpod and only allows:

Ingress from pods labeled front or db in the same namespace.
Egress to pods labeled front or db in the same namespace.


+++++++++++++

apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: newpod-front-db-only
  namespace: charmin-mumbai
spec:
  podSelector:
    matchLabels:
      app: newpod
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: front
        - podSelector:
            matchLabels:
              app: db
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: front
        - podSelector:
            matchLabels:
              app: db

++++++++++++++

kubectl -n charmin-mumbai get networkpolicy
kubectl -n charmin-mumbai describe networkpolicy newpod-front-db-only

2. Test from allowed pods (front, db)

kubectl exec -n charmin-mumbai newpod -- curl front:80
kubectl exec -n charmin-mumbai newpod -- curl db:5432
kubectl exec -n charmin-mumbai newpod -- curl other-pod:80  # should fail


Update label on running pod

# In namespace charmin-mumbai, set/overwrite app=newpod on pod newpod
kubectl -n charmin-mumbai label pod newpod app=newpod --overwrite


2. Validate the label

Show labels column for all pods in the namespace:​

kubectl -n charmin-mumbai get pods --show-labels
Check that newpod row includes app=newpod.

Filter by label to confirm selector matches:​

kubectl -n charmin-mumbai get pods -l app=newpod
You should see newpod listed. If this returns no pods, the label did not apply as expected.

Describe the specific pod for full metadata:​

kubectl -n charmin-mumbai describe pod newpod | grep -i Labels -A3