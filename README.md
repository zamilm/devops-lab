# devops-lab


Hands-on DevOps practice project: a web application running on a
self-managed Kubernetes cluster (kubeadm on AlmaLinux).

## Architecture

Browser -> Ingress (nginx) -> Service (ClusterIP) -> Pods (nginx x2)

## What's inside

- `k8s/deployment.yaml` - 2 replicas, resource requests/limits
- `k8s/service.yaml` - ClusterIP service
- `k8s/ingress.yaml` - host-based routing for test.example.com
- `docker/` - container experiments

## Deploy

```bash
kubectl apply -f k8s/
kubectl get pods,svc,ingress



**Commit and push:**

```bash
git add .
git commit -m "Add ingress and project README"
git push
