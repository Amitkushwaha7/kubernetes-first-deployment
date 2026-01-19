# Deploying My First App on Kubernetes Using Minikube (Windows)

Beginner-friendly Kubernetes project deploying an NGINX app on Minikube using kubectl and YAML on Windows.

## Project Overview:
This project demonstrates how to deploy a simple NGINX application on a local Kubernetes cluster using Minikube on Windows.

## Tools Used:
- Windows 11
- Docker Desktop
- Minikube
- kubectl
- NGINX Docker Image

## Project Structure:
```
.
├── pod.yaml # Kubernetes Pod configuration
├── assets/ # Deployment and verification screenshots
└── README.md # Project documentation
```

## Prerequisites:
Make sure you have these installed:
- Docker Desktop (running)
- Minikube
- kubectl

### Verify installations:
```
minikube version
kubectl version --client
docker --version
```

## Simple Deployment Steps

### Step 1: Start Minikube
Start your local Kubernetes cluster using Minikube with Docker driver:

```bash
minikube start --driver=docker
```

![Minikube Start](assets/01-minikube-start.png)

*Minikube initializes the Kubernetes cluster and configures kubectl to use it.*

---

### Step 2: Verify Minikube Status
Check that Minikube is running properly:

```bash
minikube status
```

![Minikube Status](assets/02-minikube-status.png)

---

### Step 3: Create Pod YAML
Create a file named `pod.yaml` with the following configuration:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    ports:
    - containerPort: 80
```

---

### Step 4: Deploy the Pod
Apply the YAML configuration to create the pod:

```bash
kubectl apply -f pod.yaml
```

![Pod Deployment](assets/03-pod-deployment.png)

---

### Step 5: Check Pod Status
Monitor the pod creation and verify it's running:

```bash
kubectl get pods
```

![Pod Status Creating](assets/04-pod-status-creating.png)

*Initially, the pod will be in "ContainerCreating" state.*

Check detailed pod information:

```bash
kubectl get pods -o wide
```

![Pod Wide Output](assets/05-pod-wide-output.png)

---

### Step 6: Describe the Pod
Get detailed information about the pod:

```bash
kubectl describe pod nginx
```

![Pod Describe](assets/06-pod-describe.png)

*This shows pod configuration, events, and status details.*

---

### Step 7: Check Pod Logs
View the NGINX pod logs:

```bash
kubectl logs nginx
```

![Pod Logs](assets/08-pod-logs.png)

---

### Step 8: Port Forwarding & Access
Access the NGINX pod locally by forwarding a local port:

```bash
kubectl port-forward pod/nginx 8080:80
```

![Port Forward](assets/07-port-forward.png)

Then open your browser and visit `http://localhost:8080`

![NGINX Welcome Page](assets/09-nginx-welcome-page.png)

*You should see the NGINX welcome page, confirming the deployment is successful!*

---

### Step 9: Clean Up
When you're done, delete the pod:

```bash
kubectl delete pod nginx
```

![Pod Cleanup](assets/10-pod-cleanup.png)

Stop Minikube to free up resources:

```bash
minikube stop
```

![Minikube Stop](assets/11-minikube-stop.png)

---

## Troubleshooting

- **Pod stuck in Pending**: Check if Minikube is running with `minikube status`
- **Image pull errors**: Ensure Docker Desktop is running and has sufficient resources
- **Connection refused errors**: Verify port forwarding is correctly set up
- **Pod not found after creation**: Check pod status with `kubectl get pods -A` to see all namespaces

## Additional Resources

- [Kubernetes Official Documentation](https://kubernetes.io/docs/)
- [Minikube Documentation](https://minikube.sigs.k8s.io/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
