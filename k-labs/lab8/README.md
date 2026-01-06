

# Exercise 8A: Liveness Probes 



Kubernetes uses **liveness probes** to detect when a container is dead or stuck, so it can automatically restart it. In this lab, you'll create Pods with HTTP GET liveness probes, including a scenario with `initialDelaySeconds`.

---

### 🎯 Why This Matters for CKAD

Liveness probes are **core CKAD exam topics**. You must know:

* How liveness probes work
* How to diagnose failing probes
* Difference between liveness, readiness, and startup probes
* How `initialDelaySeconds` affects probe behavior
* Using `kubectl describe` to interpret restart events

If your Pod keeps restarting in an exam scenario, **it’s almost always a probe issue**.

---

# Step 1: Create a Pod with HTTP GET Liveness Probe

1. **Create the Pod.**

```bash
kubectl create -f kubia-liveness-probe.yaml
```

2. **Verify Pod creation.**

```bash
kubectl get po kubia-liveness
```

3. **Inspect liveness status, probe config, and restart counts.**

```bash
kubectl describe po kubia-liveness
```

4. **Delete the Pod.**

```bash
kubectl delete -f kubia-liveness-probe.yaml
```

---

# Step 2: Create a Pod with Liveness Probe + Initial Delay

1. **Deploy the Pod.**

```bash
kubectl create -f kubia-liveness-probe-initial-delay.yaml
```

2. **Check current status.**

```bash
kubectl get po kubia-liveness
```

3. **Inspect probe behavior and timing.**

```bash
kubectl describe po kubia-liveness
```

4. **Delete the Pod.**

```bash
kubectl delete -f kubia-liveness-probe-initial-delay.yaml
```

---

### CKAD Connection

* `kubectl describe` is the fastest way to diagnose failing Pods.
* Probe misconfigurations lead to **CrashLoopBackOff** — a common exam trap.
* `initialDelaySeconds` ensures the container gets startup time before being probed.

---

# Exercise 8B: Managing ReplicationControllers 

ReplicationControllers (RCs) are legacy but still appear in exam-style questions. Their job: ensure a fixed number of Pod replicas are running.

---

### 🎯 Why This Matters for CKAD

While Deployments and ReplicaSets replaced RCs, you still need to understand:

* How controllers maintain desired state
* What happens when you delete a Pod
* Labels/selectors → controller behavior

Controllers form the basis for Deployments, Jobs, DaemonSets, and StatefulSets.

---

# Step 1: Create and Inspect ReplicationController

1. **Create RC.**

```bash
kubectl create -f kubia-rc.yaml
```

2. **List managed Pods.**

```bash
kubectl get pods
```

3. **Delete one Pod to observe auto-healing.**

```bash
kubectl delete pod kubiarc-xxxx
```

4. **Confirm a replacement Pod is created.**

```bash
kubectl get pods
```

5. **Inspect the RC.**

```bash
kubectl get rc
kubectl describe rc kubiarc
```

---

### CKAD Connection

Controllers always reconcile state.
If a Pod disappears → the controller creates a new one.
This concept is the backbone of Deployments.

---

# Exercise 8C: Labels & Updating Images 

Labels determine which Pods a controller manages. You’ll modify Pod labels and update the RC’s Pod template.

---

# Step 1: Work with Pod Labels

1. **View labels for all RC Pods.**

```bash
kubectl get pods -L app
```

2. **Add or overwrite a label on one Pod.**

```bash
kubectl label pod kubiarc-xxxx app=foo --overwrite
```

3. **Verify label changes.**

```bash
kubectl get pods -L app
```

---

# Step 2: Update RC Pod Template (Change Image)

1. **Edit the RC.**

>> you may need to set ``sh export KUBE_EDITOR="nano"``

```bash
kubectl edit rc kubiarc
```



→ Change image to:

```
stv707/kubia:latest
```

2. **Describe one of the new Pods.**

```bash
kubectl describe pod kubiarc-xxx
```

The RC Controller may not roll out new image, you need to delete the old pod to start new pod with new image

---

### CKAD Connection

* Labels control membership.
* Updating a controller template **never updates existing Pods** — only new Pods reflect the change.
* This is the precursor to Deployment rolling updates.

---

# Exercise 8D: Scaling ReplicationControllers 

Scaling is a basic but essential concept.

---

# Step 1: Scale Up & Down

1. **Scale to 5 replicas.**

```bash
kubectl scale rc kubiarc --replicas=5
```

2. **List new Pods.**

```bash
kubectl get pods
```

3. **Verify image in newly created Pods.**

```bash
kubectl describe pod kubiarc-xxx
```

4. **Scale down to 3 replicas.**

```bash
kubectl scale rc kubiarc --replicas=3
```

5. **Verify the reduction.**

```bash
kubectl get pods
```

6. **Delete the RC.**

```bash
kubectl delete rc kubiarc
```

⚠️ **Note:**
Due to label differences, **one Pod may remain**. This is expected — the RC no longer selects it.

---

### CKAD Connection

Scaling is central to:

* Deployments
* Jobs (parallelism)
* Horizontal Pod Autoscalers (HPA)

Understanding controller behavior is essential for debugging mismatched label selectors.

---

# Exercise 8E: Managing ReplicaSets 

ReplicaSets (RS) replaced ReplicationControllers and are part of Deployments.

---

### 🎯 Why This Matters for CKAD

You must understand:

* MatchLabels vs MatchExpressions
* How ReplicaSets select Pods
* Manual RS operations (create, delete)
* Selector behavior

ReplicaSets appear often in exam troubleshooting scenarios.

---

# Step 1: Create and Inspect a ReplicaSet

1. **Create the ReplicaSet.**

```bash
kubectl create -f kubia-replicaset.yaml
```

2. **Check the RS.**

```bash
kubectl get rs kubiars
```

3. **Describe the ReplicaSet.**

```bash
kubectl describe rs kubiars
```

4. **Delete the RS.**

```bash
kubectl delete rs kubiars
```

---

# Step 2: ReplicaSet with MatchExpressions

1. **Create RS using matchExpressions.**

```bash
kubectl create -f kubia-replicaset-matchexpressions.yaml
```

2. **Delete it.**

```bash
kubectl delete rs kubiamx
```

---

# Cleanup

```bash
kubectl delete pod --all
```

---

# 🔑 Key Takeaways for CKAD

* Liveness probes prevent stuck containers from running forever.
* Controllers (RC/RS) ensure Pods remain at desired replica count.
* Labels and selectors define controller → Pod relationships.
* Updating a controller template does **not** modify existing Pods — only future ones.
* Scaling is immediate and controller-driven.
* ReplicaSets use advanced selectors like `matchExpressions`.
* `kubectl describe` is your #1 tool for real-time troubleshooting.

---