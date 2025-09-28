# Kubernetes + ArgoCD Deployment Guide

This guide explains how to deploy your Python Flask app to Kubernetes using ArgoCD.

## Prerequisites

1. **Docker** - To build container images
2. **Kubernetes cluster** - Running cluster with kubectl access
3. **ArgoCD** - Installed in your cluster
4. **Container Registry** - Docker Hub, GitHub Container Registry, or similar
5. **Git Repository** - Your code should be in a Git repo

## Step 1: Build and Push Docker Image

### Build the Docker image:
```bash
docker build -t py-request:latest .
```

### Tag for your registry (replace with your registry):
```bash
# For Docker Hub
docker tag py-request:latest your-username/py-request:latest

# For GitHub Container Registry
docker tag py-request:latest ghcr.io/pazflor/py-request:latest
```

### Push to registry:
```bash
# For Docker Hub
docker push your-username/py-request:latest

# For GitHub Container Registry
docker push ghcr.io/pazflor/py-request:latest
```

### Update the image reference in k8s/deployment.yaml:
```yaml
image: your-username/py-request:latest  # or ghcr.io/pazflor/py-request:latest
```

## Step 2: Commit and Push to Git

```bash
git add .
git commit -m "Add Kubernetes manifests and ArgoCD config"
git push origin main
```

## Step 3: Deploy with ArgoCD

### Option A: Using ArgoCD UI
1. Access ArgoCD UI
2. Click "New App"
3. Fill in the details:
   - Application Name: `py-request-app`
   - Project: `default`
   - Repository URL: `https://github.com/Pazflor/py-request.git`
   - Path: `k8s`
   - Destination Server: `https://kubernetes.default.svc`
   - Namespace: `default`
4. Click "Create"

### Option B: Using kubectl
```bash
kubectl apply -f argocd/application.yaml
```

## Step 4: Verify Deployment

### Check ArgoCD application status:
```bash
argocd app get py-request-app
```

### Check Kubernetes resources:
```bash
kubectl get deployments
kubectl get services
kubectl get ingress
kubectl get pods
```

### Check application logs:
```bash
kubectl logs -l app=py-request
```

## Step 5: Access Your Application

### Port Forward (for testing):
```bash
kubectl port-forward service/py-request-service 8080:80
```
Then visit: http://localhost:8080

### Via Ingress (production):
Update your `/etc/hosts` or DNS:
```
<your-cluster-ip> py-request.local
```
Then visit: http://py-request.local

## Configuration Files Structure

```
py_request/
├── app.py                    # Your Flask application
├── requirements.txt          # Python dependencies
├── Dockerfile               # Container definition
├── .dockerignore           # Docker ignore file
├── k8s/                    # Kubernetes manifests
│   ├── deployment.yaml     # App deployment
│   ├── service.yaml        # Service definition
│   ├── ingress.yaml        # Ingress rules
│   └── kustomization.yaml  # Kustomize config
└── argocd/                 # ArgoCD configuration
    └── application.yaml    # ArgoCD app definition
```

## Customization

### Change replica count:
Edit `k8s/deployment.yaml` and modify `spec.replicas`

### Update resource limits:
Edit the `resources` section in `k8s/deployment.yaml`

### Change domain:
Update `spec.rules.host` in `k8s/ingress.yaml`

### Auto-sync configuration:
The ArgoCD app is configured for automatic sync. Changes to your Git repo will be automatically deployed.

## Troubleshooting

### Check ArgoCD sync status:
```bash
argocd app sync py-request-app
```

### Force refresh:
```bash
argocd app refresh py-request-app
```

### Check pod logs:
```bash
kubectl logs -l app=py-request -f
```

### Describe resources for issues:
```bash
kubectl describe deployment py-request-app
kubectl describe service py-request-service
```