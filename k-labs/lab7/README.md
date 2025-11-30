# Exercise 7: Working with Pods (CKAD Edition)

Pods are the smallest deployable objects in Kubernetes. In this lab, you'll create single-container Pods, multi-container Pods (init + sidecar), and test basic inter-Pod communication.

---

### 🎯 Why This Matters for CKAD

Pods are at the core of CKAD. You **must** be comfortable with:

* Creating Pods from YAML
* Inspecting Pods (`yaml`, `json`, `wide` views)
* Understanding **init containers**
* Understanding **sidecar containers**
* Executing commands inside Pods
* Testing Pod-to-Pod networking

If you can't handle Pods confidently, Deployments, Services, and Jobs will all fall apart. This lab builds the foundation for all future CKAD tasks.

---

# Step 1: Create and Verify a Single-Container Pod

1. **Create the Pod.**

```bash
kubectl create -f kubia-pod.yaml
```

2. **Inspect the full YAML definition.**
   Useful for understanding what Kubernetes generated automatically.

```bash
kubectl get po kubia-pod -o yaml
```

3. **View the Pod as JSON (handy for jq queries later).**

```bash
kubectl get po kubia-pod -o json
```

4. **List Pods in the namespace.**

```bash
kubectl get pods
```

5. **List Pods with node placement & Pod IP.**

```bash
kubectl get pods -o wide
```

6. **Create two additional Pods (used later for networking tests).**

```bash
kubectl create -f box1.yaml
kubectl create -f box2.yaml
```

7. **Verify placement and IPs again.**

```bash
kubectl get pods -o wide
```

---

### CKAD Connection

* `kubectl create -f` is the exam-friendly way to deploy raw YAML.
* `kubectl get pod -o wide` gives Pod IPs — **critical** for inter-Pod networking tests.
* Understanding YAML/JSON output helps debug misconfigurations fast.

---

# Step 2: Create and Verify a Multi-Container Pod (Init Container)

1. **Create the Pod.**

```bash
kubectl create -f kubia-pod-init-multi.yaml
```

2. **Watch Pod initialization.**

```bash
kubectl get pod kubia-pod-init -w
```

➡️ **According to the manifest**, the init container sleeps for **90 seconds**.
Only after it completes does Kubernetes start the main container.

---

### CKAD Connection

Init containers:

* Run **sequentially**, never in parallel.
* Must **complete successfully** before the main container starts.
* Are used for setup tasks (download config, wait for service, etc.)

Understanding this behavior is **mandatory** for CKAD troubleshooting.

---

# Step 3: Create and Verify a Multi-Container Pod (Sidecar Pattern)

1. **Create the sidecar Pod.**

```bash
kubectl create -f kubia-pod-sidecar-multi.yaml
```

2. **List Pods and verify READY column.**

```bash
kubectl get pod
```

You should see output like:

```
sidecar-container-demo   2/2   Running
```

→ **2/2** means both containers inside the Pod are running.

3. **View details including Pod IP.**

```bash
kubectl get pod -o wide
```

4. **Access box1 and test connectivity to the sidecar Pod.**

```bash
kubectl exec -it box1 -- sh
# curl IP_of_sidecar-container-demo
# exit
```

5. **Remove the Pod when done.**

```bash
kubectl delete -f kubia-pod-sidecar-multi.yaml
```

---

### CKAD Connection

Sidecars are commonly used in:

* Log shipping
* Envoy/istio proxies
* Auxiliary tasks
* File syncing
* Monitoring agents

Understanding sidecar patterns is foundational for multi-container Pod design.

---

# Step 4: Inter-Pod Networking

1. **List Pods and note the IP of `kubia-pod`.**

```bash
kubectl get pod -o wide
```

2. **Open a shell into box1 and curl kubia-pod.**

```bash
kubectl exec -it box1 -- sh
# curl http://IP_kubia_pod:8080
# exit
```

3. **Repeat from box2.**

```bash
kubectl exec -it box2 -- sh
# curl http://IP_kubia_pod:8080
# exit
```

➡️ This validates that Pods in the same cluster can communicate freely using Pod IPs (before involving Services).

---

### CKAD Connection

* Pod networking is **flat** — every Pod can talk to every Pod.
* No NAT between Pods.
* Understanding this is required for debugging services, DNS issues, and readiness probes.

---

# Step 5: Cleanup

```bash
# Delete all Pods from this lab
kubectl delete pod --all
```

(or delete individually if you prefer)

---

# 🔑 Key Takeaways for CKAD

* A Pod is the **basic execution unit** in Kubernetes.
* Init containers run **before** the main container and must complete successfully.
* Sidecar containers run **alongside** the main container and provide supporting functionality.
* `kubectl get pods -o wide` is essential for checking Pod IPs and node assignments.
* Inter-Pod networking requires **no service**, no NAT, no special config.
* Pod inspection (`-o yaml` / `-o json`) is critical for fast debugging during the exam.

---