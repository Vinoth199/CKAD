
# Exercise 13A: Installing a Containerized Application Using Helm 



In this lab, you'll deploy **WordPress** using the Bitnami Helm chart, configure ingress routing, verify all created Kubernetes resources, and then uninstall the Helm release.

---

### 🎯 Why This Matters for CKAD

Helm is not directly tested in CKAD, but **understanding Helm-managed applications is essential** because:

* Helm ultimately produces Kubernetes YAML (Deployments, StatefulSets, PV/PVC, Services, Secrets, ConfigMaps).
* You must be able to inspect and debug Helm-installed workloads using standard Kubernetes commands.
* Many real-world clusters rely on Helm for app lifecycle management.

This lab teaches you how a complex application gets deployed declaratively with one command — and how to validate everything created by Helm.

---

# Step 1: Add the Bitnami WordPress Helm Repository

```bash
helm list

helm repo list

helm repo add bitnami https://charts.bitnami.com/bitnami
```

---

# Step 2: Verify the Repo

```bash
helm list
helm repo list
```

You should now see the **bitnami** repo registered.

---

# Step 3: Update Ingress Domain (Critical Step)

Because WordPress will be exposed through an **Ingress**, you must update the hostname.

1. Open `values-wordpress.yaml`:

```bash
vim values-wordpress.yaml
```

2. Go to **line ~554** and update:

```
host: wordpress.apps.stuXX.steven.asia
```

Replace `stuXX` with your assigned student number.

This ensures your Ingress routes traffic to your WordPress instance.

---

### CKAD Connection

Even though Helm is not tested, **Ingress is**.
This step ensures you understand how Helm charts rely on `values.yaml` overrides to configure real Kubernetes resources.

---

# Step 4: Install the WordPress Chart

```bash
helm install my-wordpress -f values-wordpress.yaml \
  oci://registry-1.docker.io/bitnamicharts/wordpress
```

Check release status:

```bash
helm list
helm status my-wordpress
```

---

# Step 5: Understand What Helm Installed

The chart deploys multiple Kubernetes resources:

### **WordPress Application**

* Deployment: `my-wordpress`
* Service: WordPress frontend
* Ingress: WordPress host routing
* Secret: `my-wordpress` (app credentials)

### **MariaDB Backend**

* StatefulSet: MySQL/MariaDB
* Service: internal database service
* ConfigMap: `my-wordpress-mariadb`
* Secret: `my-wordpress-mariadb`
* PV + PVC for persistent storage

This mirrors real-world full-stack applications.

---

# Step 6: Verify All Kubernetes Resources

```bash
kubectl get pod | grep wordpress

kubectl get deployments.apps | grep wordpress

kubectl get pv

kubectl get pvc

kubectl get service | grep wordpress

kubectl get ingress

kubectl get cm

kubectl get secret
```

You should see:

* WordPress Pod(s)
* MariaDB StatefulSet Pod(s)
* Persistent volumes created dynamically
* Ingress ready with your configured hostname

---

# Step 7: Access WordPress

Open your browser and navigate to:

```
http://wordpress.apps.stuXX.steven.asia
```
>> replace XX with your student number 

You should see the WordPress webpage screen.


Open another tab and access the admin page: 
```
http://wordpress.apps.stuXX.steven.asia/wp-admin
```
>> access with user *admin*

>> track password via this command :

>> *kubectl get secret --namespace default my-wordpress -o jsonpath="{.data.wordpress-password}" | base64 -d* 



---

# Step 8: Uninstall the Helm Release

```bash
helm list
helm uninstall my-wordpress
```

Helm will delete all resources automatically.

---

# 🔑 Key Takeaways for CKAD

* Helm charts deploy multiple Kubernetes objects in one declarative bundle.
* Ingress hostnames must match DNS/public LoadBalancer IP routing.
* Helm installations include Deployments, StatefulSets, Services, PV/PVC, ConfigMaps, Secrets.
* You must be able to **inspect, debug, and delete** Helm-managed Kubernetes resources using standard kubectl commands.
* Even without Helm in the exam, this lab builds real-world Kubernetes competency.

---
