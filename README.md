# Kubernetes WebApp Deployment with MongoDB

This repository contains Kubernetes manifests to deploy a Node.js web application with MongoDB database using Minikube.

## Architecture Overview

```mermaid
graph TD
    A[User] --> B[NodePort Service: 30100]
    B --> C[WebApp Pod]
    C --> D[MongoDB Pod]
    D --> E[MongoDB Service: 27017]
```

## Prerequisites

Before deploying the application, ensure you have the following installed:

1. **Minikube**: Local Kubernetes cluster
   - Download from: https://minikube.sigs.k8s.io/docs/start/
   - For Windows: `choco install minikube` or download installer

2. **kubectl**: Kubernetes command-line tool
   - Download from: https://kubernetes.io/docs/tasks/tools/
   - For Windows: `choco install kubernetes-cli`

3. **Docker**: Container runtime (required for Minikube)
   - Download from: https://www.docker.com/products/docker-desktop
   - Ensure Docker Desktop is running

4. **Git**: Version control (optional, for cloning this repo)
   - Download from: https://git-scm.com/downloads

## Installation and Setup

### 1. Start Minikube

```bash
# Start Minikube with Docker driver
minikube start --driver=docker

# Verify Minikube is running
minikube status
```

### 2. Enable Ingress (Optional)

If you plan to use Ingress for external access:

```bash
minikube addons enable ingress
```

### 3. Clone the Repository (if not already done)

```bash
git clone <repository-url>
cd k8s-demo
```

## Deployment Steps

### 1. Apply MongoDB Secret

```bash
kubectl apply -f mongo-secret.yaml
```

### 2. Apply MongoDB ConfigMap

```bash
kubectl apply -f mongo-config.yaml
```

### 3. Deploy MongoDB

```bash
kubectl apply -f mongo.yaml
```

### 4. Deploy WebApp

```bash
kubectl apply -f webapp.yaml
```

### 5. Verify Deployment

```bash
# Check all resources
kubectl get all

# Check pod status
kubectl get pods

# Check services
kubectl get services
```

## Accessing the Application

### Using NodePort Service

1. Get the Minikube IP:
   ```bash
   minikube ip
   ```

2. Access the application at:
   ```
   http://<minikube-ip>:30100
   ```

### Using Port Forwarding (Alternative)

```bash
# Forward webapp service
kubectl port-forward svc/webapp-service 3000:3000

# Access at: http://localhost:3000
```

### Using Minikube Service Command

```bash
minikube service webapp-service
```

This will automatically open the application in your default browser.

## Monitoring and Logs

### View Pod Logs

```bash
# WebApp logs
kubectl logs -l app=webapp

# MongoDB logs
kubectl logs -l app=mongo
```

### Describe Resources

```bash
# Describe webapp pod
kubectl describe pod -l app=webapp

# Describe deployment
kubectl describe deployment webapp-deployment
```

## Scaling the Application

### Scale WebApp Deployment

```bash
# Scale to 3 replicas
kubectl scale deployment webapp-deployment --replicas=3

# Check status
kubectl get pods
```

## Troubleshooting

### Common Issues

1. **CreateContainerConfigError**
   - **Cause**: Incorrect secret key references
   - **Solution**: Ensure secret keys match exactly (e.g., `mongo-user`, not `mongo.user`)

2. **ImagePullBackOff**
   - **Cause**: Image not found or registry authentication issues
   - **Solution**: Verify image exists and is accessible

3. **Pending Pods**
   - **Cause**: Insufficient resources or scheduling issues
   - **Solution**: Check node resources with `kubectl describe node`

4. **Service Not Accessible**
   - **Cause**: Label mismatch between service selector and pod labels
   - **Solution**: Ensure labels match exactly

### Useful Commands

```bash
# Get detailed pod information
kubectl describe pod <pod-name>

# Check events
kubectl get events --sort-by=.metadata.creationTimestamp

# Delete and redeploy
kubectl delete -f webapp.yaml
kubectl apply -f webapp.yaml

# Force rollout restart
kubectl rollout restart deployment webapp-deployment

# Check rollout status
kubectl rollout status deployment webapp-deployment
```

### Minikube Specific

```bash
# Stop Minikube
minikube stop

# Delete Minikube cluster
minikube delete

# Start with more resources
minikube start --memory=4096 --cpus=2
```

## Cleanup

To remove all deployed resources:

```bash
kubectl delete -f webapp.yaml
kubectl delete -f mongo.yaml
kubectl delete -f mongo-config.yaml
kubectl delete -f mongo-secret.yaml
```

## Configuration Files

- `mongo-secret.yaml`: Contains MongoDB credentials (base64 encoded)
- `mongo-config.yaml`: MongoDB connection configuration
- `mongo.yaml`: MongoDB deployment and service
- `webapp.yaml`: WebApp deployment and service

## Environment Variables

The webapp uses the following environment variables:

- `USER_NAME`: MongoDB username (from secret)
- `USER_PWD`: MongoDB password (from secret)
- `DB_URL`: MongoDB service URL (from configmap)

## Security Notes

- Secrets are base64 encoded but not encrypted
- For production, use proper secret management (e.g., Sealed Secrets)
- Consider using TLS/SSL for database connections
- Implement proper RBAC for Kubernetes resources

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test the deployment
5. Submit a pull request

## License

This project is licensed under the MIT License.