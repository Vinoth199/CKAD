
# Exercise 11A: emptyDir Volume 

An `emptyDir` volume provides scratch space shared across multiple containers within the same Pod. In this lab, two containers exchange data via a shared emptyDir.

---

### 🎯 Why This Matters for CKAD

Many real workloads rely on:

* Log-sharing sidecars
* Init → main container handoff
* Temporary storage shared between containers
* Caching, file generation, IPC-style patterns

CKAD regularly tests volumes, and **emptyDir is the simplest but most essential** volume type.

---

# Step 1: Deploy Pod with Two Containers Sharing emptyDir

The Pod contains:

* **html-generator** — generates `index.html` into `/var/htdocs`
* **web-server** — serves that file from `/usr/share/nginx/html`
* Both paths mount the same **emptyDir** volume (`html`)

1. **View the Pod manifest.**

```bash
cat fortune-pod.yaml
```

2. **Create the Pod.**

```bash
kubectl create -f fortune-pod.yaml
```

3. **Verify containers.**

```bash
kubectl get po fortune \
  -o=custom-columns=NAME:.metadata.name,CONTAINERS:.spec.containers[*].name
```

4. **Inspect the Pod.**

```bash
kubectl describe pod fortune
```

---

# Step 2: Validate emptyDir Sharing

### Check html-generator container output

```bash
kubectl exec -it fortune --container html-generator -- /bin/sh
# cat /var/htdocs/index.html
# mount | grep /var/htdocs
# exit
```

### Check web-server container sees same data

```bash
kubectl exec -it fortune --container web-server -- /bin/sh
# cat /usr/share/nginx/html/index.html
# mount | grep /usr/share/nginx/html
# exit
```

Both containers should display **the same file**, proving emptyDir sharing works.

---

# Cleanup

```bash
kubectl delete --force pod fortune
```

---

# Exercise 11B: hostPath Volume 

A `hostPath` volume mounts a directory **from the worker node's filesystem** into a Pod. Each node’s local data is independent — this is not shared storage.

---

### 🎯 Why This Matters for CKAD

`hostPath` is rarely recommended in production but heavily tested in:

* Debugging volume mounts
* Recognizing anti-patterns (Pods tied to nodes)
* Understanding node-level persistence
* Demonstrating why StatefulSets/PVs are superior

This lab clearly illustrates **node-local storage behavior**.

---

# Step 1: Deploy MongoDB ReplicationController with hostPath

1. **Review manifest.**

```bash
cat mongodb-rc-pod-hostpath.yaml
```

2. **Create RC + Pods.**

```bash
kubectl create -f mongodb-rc-pod-hostpath.yaml
```

3. **Observe where Pods landed.**

```bash
kubectl get pods -o wide | grep mongo
kubectl get nodes
```

Each `mongo-xxx` Pod will mount a unique hostPath on its respective node.

---

# Step 2: Inspect Data Stored on the Worker Nodes

You’ll use `kubectl debug node/NAME` to check node-level directories.

### Node 1

```bash
kubectl debug node/<node_name_1> -it --image=mcr.microsoft.com/aks/fundamental/base-ubuntu:v0.0.11
# chroot /host
# ls /tmp/mongodb
# exit
# exit
```

### Node 2

```bash
kubectl debug node/<node_name_2> -it --image=mcr.microsoft.com/aks/fundamental/base-ubuntu:v0.0.11
# chroot /host
# ls /tmp/mongodb
# exit
# exit
```

Each node should have independent MongoDB data.

---

# Step 3: Insert Data into Each Mongo Pod

```bash
kubectl get pod | grep mongo
```

### Insert into Pod1

```bash
kubectl exec -it mongo-<pod1> -- mongosh
> use mystore
> db.foo.insert({name:'foo Pan Pan'})
> db.foo.find()
> exit
```

### Insert into Pod2

```bash
kubectl exec -it mongo-<pod2> -- mongosh
> use mystore
> db.bar.insert({name:'bar Pan Pan'})
> db.bar.find()
> exit
```

---

# Step 4: Delete the Pods and Observe Node Persistence

```bash
kubectl get pods | grep mongo
kubectl delete pods mongo-<pod1>
kubectl delete pods mongo-<pod2>
```

RC will recreate them on the **same nodes**, because hostPath is node-local.

### Check new Pods read old data

```bash
kubectl get pods | grep mongo
```

```bash
kubectl exec -it mongo-<new_pod1> -- mongosh
> use mystore
> db.foo.find()
> exit
```

```bash
kubectl exec -it mongo-<new_pod2> -- mongosh
> use mystore
> db.bar.find()
> exit
```

The data persists because hostPath stored it on the nodes themselves.

---

# Step 5: Cleanup

```bash
kubectl get pods
kubectl get rc
kubectl delete rc mongo
kubectl get pods
kubectl get rc
```

---

### CKAD Connection

This lab teaches:

* Local node storage basics
* Why hostPath ties Pods to specific nodes
* Difference between ephemeral volumes vs PV-backed volumes
* Real-world stateful behavior
* How RC recreates Pods but cannot move node-bound workloads

This prepares you for StatefulSet + PV/PVC exam tasks.

---

# Exercise 11C: Dynamic Provisioning of PersistentVolumes 

Dynamic provisioning allows PVCs to automatically create PVs using a **StorageClass**. This is the default method for cloud Kubernetes clusters.

---

### 🎯 Why This Matters for CKAD

You must be proficient with:

* StorageClass
* PVC lifecycle
* PV creation via binding
* Pods mounting PVCs
* Reusing released PVs

These are extremely exam-relevant.

---

# Step 1: Inspect Storage and PVC/PV Status

```bash
kubectl get storageclass
kubectl get pv
kubectl get pvc
```

---

# Step 2: Create a PVC and Observe Dynamic Provisioning

1. **Create the PVC.**

```bash
kubectl apply -f cloud-pvc.yaml
```

2. **Check new PV + PVC.**

```bash
kubectl get pv
kubectl get pvc
```

---

# Step 3: Create Pod That Uses the PVC

```bash
kubectl apply -f cloud-pod-pvc.yaml
kubectl get pv
kubectl get pvc
```

### Test inside Pod

```bash
kubectl exec -it cloud-app -- sh
# df -h /var/cdata
# ls -l /var/cdata
# cat /var/cdata/cloud-app.txt
# exit
```

---

# Step 4: Delete and Recreate the Pod Using the Same PVC

1. **Delete the Pod.**

```bash
kubectl delete -f cloud-pod-pvc.yaml
kubectl get pvc
kubectl get pod | grep cloud-app
```

2. **Create new Pod using same PVC.**

```bash
kubectl apply -f cloud-pod-pvc.yaml
kubectl get pod | grep cloud
kubectl describe pod cloud-app
```

---

# Step 5: Create Additional PV & Validate Binding

```bash
kubectl apply -f cloud-pv2.yaml
kubectl get pod | grep cloud
kubectl get pv
kubectl get pvc
```

# Create additional POD to bind pvc2 ( 4GB )
```bash
kubectl apply -f cloud-pod-pvc-2.yaml
kubectl get pv
kubectl get pvc
```


### Test inside new Pod

```bash
kubectl exec -it cloud-app2 -- sh
# df -h /var/cdata
# ls -l /var/cdata
# exit
```

---

# Step 6: Cleanup

```bash
kubectl delete -f cloud-pod-pvc.yaml
kubectl delete -f cloud-pod-pvc-2.yaml
kubectl get pvc

kubectl delete -f cloud-pvc.yaml
kubectl delete -f cloud-pv2.yaml

kubectl get pvc
kubectl get pv
```

---

# 🔑 Key Takeaways for CKAD

* **emptyDir** enables fast ephemeral storage shared between containers.
* **hostPath** stores data on *node local* filesystem — not portable, not scalable.
* **Dynamic provisioning** automatically creates PVs via StorageClass.
* PVC lifecycle: Pending → Bound → Released → (ReclaimPolicy applies).
* Pods using PVCs maintain storage even after Pod deletion.
* Debugging node storage with `kubectl debug node/<node>` is critical.
* Stateful workloads require PV/PVC + StorageClass, not hostPath.

---
