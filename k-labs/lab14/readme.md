# Exercise 14: Troubleshooting Kubernetes Applications (CKAD Edition)


Troubleshooting is an essential Kubernetes skill. In CKAD and real-world clusters, you must quickly diagnose why a Pod isn’t running, why workloads fail, or why resources behave incorrectly. This lab teaches you how to troubleshoot using only **kubectl**.

---

### 🎯 Why This Matters for CKAD

CKAD frequently tests your ability to:

* Inspect events
* Read logs
* Enter Pods to debug
* Retrieve Pod IPs
* Diagnose startup failures
* Understand Pod lifecycle

These are **high-pressure exam tasks** — knowing these commands saves enormous time.

---

# Section 1: Checking Events on a Pod

Events provide a chronological list of what Kubernetes did to the Pod — scheduling, image pulls, container starts, failures, restarts.

### Step 1: Describe the Pod to See Events

```bash
kubectl describe troubleshooting-deployment-66cb5b7547-b9wgk
```

Scroll to the bottom to view **Events**:

```
Events:
  Type    Reason     Age   From                                Message
  Normal  Scheduled  12m   default-scheduler                   Successfully assigned...
  Normal  Pulling    11m   kubelet...                          Pulling image
  Normal  Pulled     11m   kubelet...                          Successfully pulled
  Normal  Created    11m   kubelet...                          Created container
  Normal  Started    11m   kubelet...                          Started container
```

Events instantly reveal:

* Image pull issues
* Scheduling failures
* Permission problems
* Readiness/liveness probe failures
* Pod restarts

---

### Step 2: View the Latest Events Across the Entire Cluster

```bash
kubectl get events
```

Example:

```
LAST SEEN   TYPE     REASON      OBJECT                              MESSAGE
15m         Normal   Pulled      pod/...                             Successfully pulled image
15m         Normal   Created     pod/...                             Created container
16m         Normal   Killing     pod/...                             Stopping container
```

Use events first — they often tell you exactly what's wrong.

---

# Section 2: Checking the Logs of a Pod

Logs allow you to see application-level issues such as:

* CrashLoopBackOff
* Misconfigured environment variables
* Database connection failures
* Application code errors

### Step 1: List System Pods Example (kube-system)

```bash
kubectl get po -n kube-system
```

### Step 2: Pull Logs From kube-apiserver Pod

```bash
kubectl logs kube-apiserver-k8s-master-11223344-0 -n kube-system
```

This prints **all** logs — overwhelming on busy clusters.

### Step 3: Show Only Last 10 Lines

```bash
kubectl logs kube-apiserver-k8s-master-11223344-0 --tail=10 -n kube-system
```

### Step 4: Live-Follow Logs (Stream)

```bash
kubectl logs kube-apiserver-k8s-master-11223344-0 --tail=10 -n kube-system -f
```

Press **CTRL+C** to stop streaming.

---

### CKAD Connection

You must master:

* `kubectl logs <pod>`
* `--container` (when multiple containers exist)
* `-f` (live troubleshooting)
* Using logs + events together to pinpoint failures

This is one of the **most common CKAD troubleshooting tasks**.

---

# Section 3: Retrieving Pod IP Addresses

Pod IPs are needed for:

* Debugging inter-Pod networking
* Testing Service routing
* Diagnosing network policy issues
* Understanding Pod placement

### Step 1: Get IP of a Specific Pod

```bash
kubectl get po troubleshooting-deployment-66cb5b7547-b9wgk -o wide
```

Example:

```
NAME        READY  STATUS  ...  IP            NODE
troubleshooting...         10.167.42.16  k8s-linuxpool1...
```

### Step 2: View IPs for All Pods Across All Namespaces

```bash
kubectl get pods --all-namespaces -o wide
```

This is extremely useful when checking network reachability.

---

# Section 4: Connecting to a Pod (Exec Into It)

Sometimes you must go inside the Pod to debug:

* Confirm env variables
* Inspect filesystem contents
* Run commands or curl
* Check config files
* Test network tools

### Step 1: Connect Using bash (Preferred)

```bash
kubectl exec -ti troubleshooting-deployment-7f5c7fb775-6xmjz -- /bin/bash
```

If bash is unavailable:

```bash
kubectl exec -ti troubleshooting-deployment-7f5c7fb775-6xmjz -- /bin/sh
```

### Step 2: Exit the Pod

```bash
exit
```

---

# Section 5: Things to Consider (Troubleshooting Mindset)

When debugging any workload, consider:

### ✔️ Is the image correct?

(check events for pull failures)

### ✔️ Is the container starting or crashing?

(look for CrashLoopBackOff)

### ✔️ Are environment variables correct?

(exec into Pod and inspect)

### ✔️ Are Services or DNS misconfigured?

(test via curl inside Pod)

### ✔️ Is network routing OK?

(test Pod → Pod using Pod IPs)

### ✔️ Are volume mounts available?

(check describe → “Mount failed”)

### ✔️ Do readiness or liveness probes fail?

(describe Pod shows probe failures)

---

# Conclusion

Troubleshooting is the most important operational skill you can master in Kubernetes.
Using **kubectl describe**, **kubectl logs**, **kubectl exec**, and **kubectl get** effectively allows you to resolve nearly any cluster-level or application-level issue.

This lab builds real confidence for both CKAD and real-world production debugging.

---
