

# Exercise 9: Kubernetes Services & Ingress 

This lab covers the full spectrum of Kubernetes service exposure mechanisms:

* ClusterIP
* NodePort
* LoadBalancer
* Ingress (host-based & path-based)
* Multi-tier frontend/backend app deployment

This is one of the most important labs in CKAD.

---

### 🎯 Why This Matters for CKAD

Understanding Service types & Ingress is **mandatory** in the exam:

* ClusterIP → internal service routing
* NodePort → node-level exposure
* LoadBalancer → cloud exposure
* Ingress → HTTP routing, host rules, path-based routing
* Testing with temporary debug Pods

You’ll use these skills across almost all real-world clusters.

---

# **Lab 9A — ClusterIP Service + API Service**

### Step 1: Create Service + Pods

```sh
kubectl create -f kubia-svc.yaml
kubectl create -f kubia.yaml
kubectl create -f jump_tool_pod.yaml
```

Check resources:

```sh
kubectl get svc
kubectl get pods -o wide
# note the Pod IPs
```

### Step 2: Test Access from jump Pod

```sh
kubectl exec -it jump1 -- sh

# curl <ip_of_kubia_pod>:8080
# curl <kubia_service_clusterip>
# curl kubia

# exit
```

### Step 3: Create API Service

```sh
kubectl create -f kubia-api-svc.yaml
kubectl get svc -o wide
# note ClusterIP of kubia-api
```

Test API Service:

```sh
kubectl exec -it jump1 -- sh

# curl kubia-api
# curl <kubia_api_clusterip>

# exit
```

---

# **Lab 9B — LoadBalancer Service**

### Step 1: Create LB Service

```sh
kubectl create -f kubia-svc-loadbalancer.yaml
kubectl get svc
```

If EXTERNAL-IP is pending, wait a few minutes.

### Step 2: Test

```sh
curl http://<external_ip>
```

---

# **Lab 9CA — Frontend + Backend Application Deployment (Services)**

This creates a two-tier voting application.

### Step 1: Deploy Backend

```sh
kubectl apply -f backend-vote.yaml
kubectl get pod

kubectl apply -f backend-service.yaml
kubectl get svc
```

### Step 2: Deploy Frontend

```sh
kubectl apply -f frontend-vote.yaml
kubectl get pod

kubectl apply -f frontend-service.yaml
kubectl get svc
```

Browse the **frontend-vote** External IP.

> ⚠️ Before doing Ingress labs, delete the LoadBalancer service to free the external IP.

---

# **Lab 9CB — Ingress (Host-based Routing)**

Make sure your Nginx Ingress Controller is running.

### Step 1: Verify Ingress Controller

```sh
kubectl get all -n ingress-nginx
kubectl get svc ingress-nginx-controller -n ingress-nginx
# note the Public IPv4
```

### Step 2: Verify DNS Mapping

```sh
dig rb.apps.stuXX.steven.asia
dig app1.apps.stuXX.steven.asia
dig app2.apps.stuXX.steven.asia
```

Proceed only when dig returns **NOERROR**.

---

## **Deploy Ingress for app1**

```sh
cd ./ingress/app1/

kubectl apply -f app1-namespace.yaml
kubectl get ns

kubectl apply -f app1-backend-service.yaml
kubectl apply -f app1-backend-vote.yaml
kubectl apply -f app1-frontend-service.yaml
kubectl apply -f app1-frontend-vote.yaml

kubectl get pod -n app1
kubectl get svc -n app1
```

### Edit `app1-ingress.yaml`

Change:

```
- host: app1.apps.stuXX.steven.asia
```

Apply:

```sh
kubectl apply -f app1-ingress.yaml
kubectl get ingress -n app1
```

---

## **Deploy Ingress for app2**

```sh
cd ./ingress/app2/

kubectl apply -f app2-namespace.yaml
kubectl get ns

kubectl apply -f app2-backend-service.yaml
kubectl apply -f app2-backend-vote.yaml
kubectl apply -f app2-frontend-service.yaml
kubectl apply -f app2-frontend-vote.yaml

kubectl get pod -n app2
kubectl get svc -n app2
```

### Edit `app2-ingress.yaml`

```
- host: app2.apps.stuXX.steven.asia
```

Apply:

```sh
kubectl apply -f app2-ingress.yaml
kubectl get ingress -n app2
```

---

## **Verify Both Ingresses**

```sh
kubectl get ingress -n app1
kubectl get ingress -n app2
```

Both must have the **same External IP**.

Browse:

```
http://app1.apps.stuXX.steven.asia
http://app2.apps.stuXX.steven.asia
```

---

# **Lab 9CC — Ingress (Path-based Routing)**

Deploy a single Ingress routing traffic to `/red` and `/blue`.

### Step 1: Deploy Red/Blue Apps

```sh
cd ../../path-based-ingress

kubectl apply -f redblue-namespace.yaml

kubectl apply -f kubia-red-svc.yaml
kubectl apply -f kubia-red-rc.yaml

kubectl apply -f kubia-blue-svc.yaml
kubectl apply -f kubia-blue-rc.yaml
```

### Step 1A: Edit Ingress Host
* Edit the file *kubia-rb-ingress.yaml*
* Change the XX to your student number

Edit:

```
- host: rb.apps.stuXX.steven.asia
```

Apply:

```sh
kubectl apply -f kubia-rb-ingress-updated.yaml
```

### Step 2: Validate

```sh
kubectl get all -n redblue
kubectl get ingress -n redblue
kubectl describe ingress kubiaredblue -n redblue
```

Browse:

```
http://rb.apps.stuXX.steven.asia/red
http://rb.apps.stuXX.steven.asia/blue
```

---

# 🔑 Key Takeaways for CKAD

* ClusterIP is default and internal-only.
* LoadBalancer integrates with cloud providers.
* Ingress enables HTTP routing using DNS, host rules, and paths.
* Jump Pods are essential for networking tests.
* Multi-tier apps demonstrate real-world service chaining.
* Path-based ingress is heavily used in microservice architectures.

---
