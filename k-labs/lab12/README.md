

# Exercise 12A: Declarative App Updates with Deployments



Deployments allow you to perform controlled, declarative updates to your applications. In this lab, you will deploy version 1 of an application, view rollout history, and update the image to version 2 — all while observing live traffic via a jump Pod.

---

### 🎯 Why This Matters for CKAD

You must be comfortable with:

* Deployment rollout strategy
* `kubectl set image`
* Rollout history & revision tracking
* Observing ReplicaSets created per revision
* Traffic shifting during updates

Deployment rollouts are **high-frequency exam topics**.

---

# Step 1: Create the Deployment and Service (Terminal 1)

1. **Review the manifest.**

```bash
cat kubia-deployment-and-service-v1.yaml
```

2. **Create the Deployment + Service with revision recording.**

```bash
kubectl create -f kubia-deployment-and-service-v1.yaml --record
```

> `--record` adds the command to Deployment history (used later).

3. **Check Service and Deployment.**

```bash
kubectl get svc kubia
kubectl get deployment kubia
kubectl describe deployment kubia
```

4. **Verify rollout status.**

```bash
kubectl rollout status deployment kubia
```

5. **Check rollout history and ReplicaSets.**

```bash
kubectl rollout history deployment kubia
kubectl get pod
kubectl get replicasets
```

---

# Step 2: Start Continuous Traffic Checks (Terminal 2)

Traffic will hit the Service, making Deployment updates visible.

```bash
kubectl exec -it jump1 -- sh
# while true; do curl http://kubia; echo ; sleep 5; done
```

You should see the app repeatedly printing its version (v1).

---

# Step 3: Update the App from v1 → v2 (Terminal 1)

1. **Trigger the update.**

```bash
kubectl set image deployment kubia nodejs=stv707/kubia:v2 --record
```

2. **Check new revision.**

```bash
kubectl rollout history deployment kubia
kubectl get rs
```

3. **Observe Terminal 2.**
   It will gradually show **v2 responses**, proving rolling update behavior.

---

# Exercise 12B: Rolling Back a Deployment

Now you will intentionally deploy a **broken version** (v3), observe errors, and roll back to healthy versions.

---

### 🎯 Why This Matters for CKAD

Rollback workflow is *mandatory* CKAD knowledge:

* Failed rollout detection
* Rollback to previous revision
* Rollback to specific revision (`--to-revision`)
* Watching ReplicaSet behavior during rollback

---

# Step 1: Deploy Broken Version (v3)

Make sure Terminal 2’s while-loop is still running.

```bash
kubectl get pods
kubectl set image deployment kubia nodejs=stv707/kubia:v3 --record
kubectl rollout history deployment kubia
kubectl get rs
```

### Expected Behavior

* Service traffic (Terminal 2) starts returning:
  **"Some internal error has occurred!"**
  (after a few curl cycles)

Wait until **all Pods** return the error before continuing.

---

# Step 2: Roll Back to Previous Revision (v2)

```bash
kubectl rollout undo deployment kubia
```

Terminal 2 should now show **v2** responses again.

Validate:

```bash
kubectl get rs
kubectl rollout history deployment kubia
```

---

# Step 3: Roll Back to Revision 1 (v1)

```bash
kubectl rollout undo deployment kubia --to-revision=1
```

Terminal 2 should now show **v1** responses.

---

# Exercise 12C: Controlling Rollouts with maxSurge & maxUnavailable

---

### 🎯 Why This Matters for CKAD

These settings define how aggressively a Deployment updates Pods:

| Field              | Meaning                                                      |
| ------------------ | ------------------------------------------------------------ |
| **maxSurge**       | How many *extra* Pods may be created beyond desired replicas |
| **maxUnavailable** | How many Pods can be taken offline during update             |

You must understand these for rollout tuning and troubleshooting.

---

# Step 1: Reset Everything

Stop the Terminal 2 loop and restart it with faster curl:

Terminal 2:

```bash
while true; do curl http://kubia; echo; sleep 1; done
```

Terminal 1:

```bash
kubectl delete deployments.apps kubia
kubectl delete service kubia
```

Recreate version 1:

```bash
kubectl apply -f kubia-deployment-and-service-v1.yaml --record
```

Terminal 2 should show **v1** output.

---

# Step 2: Apply Deployment with Custom Rollout Settings (v4)

```bash
sleep 10 && kubectl apply -f kubia-deployment-maxset-v4.yaml
```

Watch Terminal 2 carefully:

* **Only 1 extra Pod** will come up at a time (maxSurge=1)
* **Only 1 old Pod** becomes unavailable at a time (maxUnavailable=1)

This demonstrates controlled rolling updates.

---

# Exercise 12D: Blocking Rollouts with readinessProbe

A failing readinessProbe prevents Deployment rollout from completing.

---

### 🎯 Why This Matters for CKAD

Kubernetes **never sends traffic** to Pods that fail readiness probes.
A Deployment will **stall** the rollout if Pods are unready.
This is a core troubleshooting scenario in CKAD.

---

# Step 1: Reset and Deploy v1 Again

```bash
kubectl delete deployments.apps kubia
kubectl delete service kubia
kubectl apply -f kubia-deployment-and-service-v1.yaml
```

Restart Terminal 2 loop and confirm v1 output.

---

# Step 2: Deploy Buggy v3 with Failing Readiness Probe

Review the manifest:

```bash
cat kubia-deployment-v3-with-readinesscheck.yaml
```

Apply:

```bash
kubectl apply -f kubia-deployment-v3-with-readinesscheck.yaml
kubectl rollout status deployment kubia
# (control+c after observing stuck rollout)
```

Check Pods:

```bash
kubectl get pods
```

You should see:

* 3 Pods total
* Only **2 READY** — the 3rd failing readinessProbe
* Deployment stuck in progressing state

Describe:

```bash
kubectl describe deployments.apps kubia
```

You will see readiness failures due to the deliberate v3 bug.

---

# Step 3: Undo the Bad Rollout

```bash
kubectl rollout undo deployment kubia
kubectl rollout status deployment kubia
kubectl get pods
```

One faulty Pod should be terminated, restoring the Deployment.

---

# Cleanup

```bash
kubectl delete -f kubia-deployment-and-service-v1.yaml
```

Then you may stop Terminal 2 loop.

---

# 🔑 Key Takeaways for CKAD

* Deployments provide declarative app updates with rollback support.
* `kubectl set image` + `--record` is fundamental for rollout tracking.
* ReplicaSets store Deployment revision history.
* `kubectl rollout undo` is essential for reverting bad releases.
* maxSurge & maxUnavailable control rollout behavior.
* readinessProbe failures **block rollouts** and prevent traffic routing.
* Terminal-based continuous curl testing is the best way to visualize updates.

---