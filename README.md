# Kubernetes Microservices Deployment 🚀

## About this project

In this project, I deployed a simple microservices application on a local Kubernetes cluster using Minikube.

The application has three parts:

* Frontend (served using Nginx)
* Backend service
* MySQL database

The goal was to understand how different components communicate inside Kubernetes and how to manage them using YAML files.

---

## What I used

* Kubernetes (Minikube)
* Docker
* kubectl
* YAML configuration files

---

## How the application works

The frontend sends requests to the backend, and the backend interacts with the MySQL database.

I used:

* **Services** to enable communication between components
* **ConfigMap** to store database configuration
* **PersistentVolumeClaim** to store database data
* **Deployment** to manage application pods

---

## Steps I followed

### 1. Start Minikube

```bash
minikube start --driver=docker
```

### 2. Deploy database

```bash
kubectl apply -f mysql.yaml
```

### 3. Create ConfigMap

```bash
kubectl apply -f configmap.yaml
```

### 4. Deploy backend

```bash
kubectl apply -f backend.yaml
```

### 5. Deploy frontend

```bash
kubectl apply -f frontend.yaml
```

---

## How to access the application

```bash
minikube service frontend
```

This opens the application in the browser.

---

## Autoscaling (HPA)

To handle load, I configured Horizontal Pod Autoscaler.

```bash
minikube addons enable metrics-server
kubectl autoscale deployment backend --cpu-percent=50 --min=2 --max=5
```

---

## Rolling updates and rollback

I tested deployment updates using:

```bash
kubectl set image deployment/backend backend=nginx:latest
kubectl rollout status deployment/backend
```

If something breaks:

```bash
kubectl rollout undo deployment/backend
```

---

## What I learned

* How Kubernetes manages multi-container applications
* How services help in internal communication
* How scaling works using HPA
* How to perform zero-downtime deployment
