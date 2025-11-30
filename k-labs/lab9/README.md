# Exercise 9A: Working with Services (ClusterIP)



In this exercise, you’ll create ClusterIP Services and verify Pod-to-Service communication using a dedicated "jump" Pod.

---

### 🎯 Why This Matters for CKAD

Services are **critical** in Kubernetes. You must know how to:

* Expose Pods internally using ClusterIP
* Resolve Services using DNS (`curl kubia`)
* Understand the difference between Pod IP vs Service IP
* Test connectivity using `kubectl exec`
* Work with temporary debug Pods

If you can’t reason about Services quickly, many CKAD networking tasks will fall apart.

---

# Step 1: Create Service + Pods

1. **Create the Service and backend Pods.**

```bash
kubectl create -f kubia-svc.yaml
kubectl create -f kubia.yaml
kubectl create -f jump_tool_pod.yaml
```

2. **List Services.**

```bash
kubectl get svc
```

3. **List Pods with IPs (critical for testing).**

```bash
kubectl get pods -o wide
```

➡️ Note the Pod IPs for `kubia-xxxx`.

---

# Step 2: Test Access From Jump Pod

1. **Open a shell inside the jump Pod.**

```bash
kubectl exec -it jump1 -- sh
```

2. **Access the Pod directly (Pod IP).**

```sh
# curl <ip_kubia_pod>:8080
```

3. **Access the Service using Service ClusterIP.**

```sh
# curl <ip_kubia_service>
```

4. **Access the Service via DNS.**

```sh
# curl kubia
# exit
```

---

# Step 3: Create the API Service + Test

1. **Deploy ClusterIP Service for API.**

```bash
kubectl create -f kubia-api-svc.yaml
```

2. **Check Service IP.**

```bash
kubectl get svc -o wide
```

3. **Enter jump Pod to test DNS + IP.**

```bash
kubectl exec -it jump1 -- sh
# curl kubia-api
# curl <ip_kubia_api_service>
# exit
```

---

### CKAD Connection

This step covers **core exam networking**:

* Pod IP vs ClusterIP
* DNS-based service discovery
* Using debug Pods to test connectivity
* Service routing consistency across replicas

Master this and you’ll handle most exam networking questions cleanly.

---

# Exercise 9B: LoadBalancer Service



LoadBalancer exposes a Service externally using a cloud provider’s load balancer.

---

### 🎯 Why This Matters for CKAD

You won’t always deploy LoadBalancer Services in the exam, but you MUST understand:

* External IP provisioning
* How to test external access
* Difference between NodePort, ClusterIP, LoadBalancer

This is foundational Kubernetes networking knowledge.

---

# Step: Create and Test LoadBalancer Service

1. **Create the LoadBalancer Service.**

```bash
kubectl create -f kubia-svc-loadbalancer.yaml
```

2. **Check the external IP.**

```bash
kubectl get svc
```

➡️ On DigitalOcean, EXTERNAL-IP may show **pending**.
Re-run the command until an IP is assigned.

3. **Test using curl.**

```bash
curl http://<External_IP>
```

---

# **⚠️ Important Cleanup Before Continuing**

DigitalOcean only allows **1 public IP**.
You MUST delete the LB + workloads before continuing.

```bash
kubectl get svc
kubectl delete -f kubia-svc-loadbalancer.yaml
kubectl delete -f kubia.yaml
kubectl delete -f kubia-svc.yaml
```

---

# Exercise 9C: Ingress, Nginx Controller & Multi-Service Routing



In this exercise, you deploy two applications, install the Nginx Ingress Controller, and expose both apps under different hostnames using a single public IP.

---

### 🎯 Why This Matters for CKAD

Ingress is **heavily tested** in CKAD.
You must be comfortable with:

* Ingress rules
* Host-based routing
* Nginx Ingress Controller
* DNS hostnames → backend Services
* `kubectl apply` and verification

Ingress consolidates external traffic onto one public IP — a core real-world skill.

---

# Step 1: Deploy Two Hello-World Apps

```bash
kubectl create -f hello-kubernetes-first.yaml
kubectl create -f hello-kubernetes-second.yaml
```

Check Services:

```bash
kubectl get svc
kubectl get pods
```

Each App has its own Service and its own `MESSAGE` environment variable.

---

# Step 2: Install the Kubernetes Nginx Ingress Controller (via Helm)

1. **Install Helm:**

```bash
sudo snap install helm --classic
```

2. **Fix kubeconfig permissions:**

```bash
chmod 600 /home/${USER}/.kube/config
```

3. **Add and update the repo:**

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
```

4. **Install Nginx Ingress Controller:**

```bash
helm install nginx-ingress ingress-nginx/ingress-nginx \
  --set controller.publishService.enabled=true
```

5. **Watch the controller’s LoadBalancer IP.**

```bash
kubectl --namespace default get services -o wide -w nginx-ingress-ingress-nginx-controller
```

➡️ When the EXTERNAL-IP appears, send it to Steven.

Press **CTRL+C** to stop watching.

---

### CKAD Connection

Knowing how Ingress Controllers work forms the basis for:

* Multi-service routing
* TLS termination
* Host + path matching
* Debugging 404s, bad backend configs

This is one of the highest-value networking topics.

---

# Step 3: Edit the Ingress Definition

Modify `hello-kubernetes-ingress.yaml`:

* Update:

```
- host: kub1.stuXXX.trainocate.cloud
```

* And:

```
- host: kub2.stuXXX.trainocate.cloud
```

Replace `stuXXX` with your assigned student number.

---

# Step 4: Deploy the Ingress Resource

```bash
kubectl apply -f hello-kubernetes-ingress.yaml
kubectl get ingress
```

Ignore:

```
Warning: annotation "kubernetes.io/ingress.class" is deprecated
```

---

# Step 5: Test Access Using Domain Names

Browse to:

```
http://kub1.stuXXX.trainocate.cloud
http://kub2.stuXXX.trainocate.cloud
```

Each host should route to its respective backend service.

---

# 🔑 Key Takeaways for CKAD

* ClusterIP Services provide stable internal access to Pods.
* DNS-based service discovery (`curl <service-name>`) is essential.
* LoadBalancer Services rely on cloud provider integration.
* Ingress allows multiple apps to share one public IP using host/path rules.
* Nginx Ingress Controller is the most common exam scenario.
* Debug Pods (like `jump1`) are your main tool for verifying connectivity.
* Always clean up cloud LoadBalancers to avoid quota/IP exhaustion.

---