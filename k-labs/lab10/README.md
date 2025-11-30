# Exercise 10A: Working with ConfigMaps (CKAD Edition)

ConfigMaps allow you to inject configuration values into your Pods without rebuilding images. In this lab, you’ll create ConfigMaps and mount them into Pods using environment variables.

---

### 🎯 Why This Matters for CKAD

You **must** understand ConfigMaps because they appear in nearly every exam scenario:

* Storing configuration files
* Injecting environment variables
* Mounting config as volumes
* Debugging Pods that fail due to missing config

This lab covers core exam-ready ConfigMap operations.

---

# Step 1: Create and Inspect a ConfigMap

1. **Create ConfigMap from YAML.**

```bash
kubectl create -f fortune-config.yaml
```

2. **Verify the ConfigMap.**

```bash
kubectl get configmaps
kubectl get configmaps fortune-config -o yaml
```

3. **Deploy a Pod that consumes the ConfigMap as environment variables.**

```bash
cat fortune-pod-env-configmap.yaml
kubectl create -f fortune-pod-env-configmap.yaml
```

4. **Check Pod details.**

```bash
kubectl get pods -o wide
```

---

# Step 2: Test the Application

1. **Create a jump/debug Pod.**

```bash
kubectl create -f jump_tool_pod.yaml
```

2. **Exec into the jump Pod and test connectivity.**

```bash
kubectl exec -it jump1 -- sh
# curl <ip_address_pod>
# watch -n1 curl <ip_address_pod>
# exit
```

---

### CKAD Connection

Environment variable injection from ConfigMaps is required knowledge.
Expect tasks like:

* Fixing Pods missing env variables
* Updating ConfigMaps and rolling Pods
* Debugging wrong key names

This lab prepares you for exactly that.

---

# Exercise 10B: ConfigMap Volumes (CKAD Edition)

Now you’ll mount an entire ConfigMap as a volume—ideal when your app needs full config files (like nginx configs).

---

# Step 1: Reset and Build ConfigMap from Files

1. **Delete previous workload.**

```bash
kubectl delete -f fortune-pod-env-configmap.yaml
kubectl delete configmap fortune-config
```

2. **Review the config files that will become the ConfigMap.**

```bash
ls -l ./configmap-files
cat configmap-files/my-nginx-config.conf
cat configmap-files/sleep-interval
```

3. **Create the ConfigMap from directory contents.**

```bash
kubectl create configmap fortune-config --from-file=configmap-files
kubectl get configmap fortune-config -o yaml
```

---

# Step 2: Deploy a Pod That Mounts the ConfigMap as a Volume

1. **Review and create the Pod.**

```bash
cat fortune-pod-configmap-volume.yaml
kubectl create -f fortune-pod-configmap-volume.yaml
```

2. **Check Pod.**

```bash
kubectl get pods -o wide
```

3. **Test via jump Pod.**

```bash
kubectl exec -it jump1 -- sh
# curl -H "Accept-Encoding: gzip" -I <POD_IP_Address>
# exit
```

4. **Inspect volume mounts inside container.**

```bash
kubectl exec fortune-configmap-volume -c web-server -- ls /etc/nginx/conf.d
kubectl exec fortune-configmap-volume -c web-server -- ls /tmp/whole-fortune-config-volume
```

---

### CKAD Connection

Mounting ConfigMaps as files/volumes is extremely common:

* nginx, httpd config
* custom scripts
* multi-file config bundles

You must also recognize that ConfigMaps are **not encrypted**, unlike Secrets.

---

# Step 3: Cleanup

```bash
kubectl delete configmap fortune-config
kubectl delete -f fortune-pod-configmap-volume.yaml
```

---

# Exercise 10C: Working with Secrets + HTTPS Configuration (CKAD Edition)

Secrets store sensitive data such as TLS certificates, keys, and passwords. In this lab, you’ll create your own certificates and mount them into an NGINX Pod.

---

### 🎯 Why This Matters for CKAD

Secrets appear frequently in exam tasks involving:

* TLS termination
* Pull secrets
* Sensitive environment variables
* File-based secrets mounted into Pods

If you misuse Secrets, Pods fail silently — a common CKAD pitfall.

---

# Step 1: Create TLS Certificates & Secret

1. **Move into HTTPS folder.**

```bash
cd fortune-https/
```

2. **Generate private key.**

```bash
openssl genrsa -out https.key 2048
```

3. **Generate certificate.**

```bash
openssl req -new -x509 -key https.key -out https.cert -days 3650 \
  -subj /CN=www.kubia-example.com
```

4. **Create Secret containing cert + key.**

```bash
kubectl create secret generic fortune-https \
  --from-file=https.key \
  --from-file=https.cert \
  --from-file=foo
```

5. **Inspect Secret.**

```bash
kubectl get secret fortune-https -o yaml
```

6. **Return to previous directory.**

```bash
cd ..
```

---

# Step 2: Create ConfigMap for HTTPS NGINX Pod

1. **Review HTTPS config files.**

```bash
ls -l ./configmap-files-https
cat configmap-files-https/my-nginx-config.conf
cat configmap-files/sleep-interval
```

2. **Create ConfigMap.**

```bash
kubectl create configmap fortune-config --from-file=configmap-files-https
```

3. **Verify.**

```bash
kubectl get cm fortune-config -o yaml
```

---

# Step 3: Deploy HTTPS-enabled Fortune Pod

1. **Create the Pod.**

```bash
kubectl create -f fortune-pod-https.yaml
```

2. **Check Pod state.**

```bash
kubectl get pods -o wide
```

3. **Test HTTPS endpoint.**

```bash
kubectl exec -it jump1 -- sh
# curl https://<fortune-https_pod_ip> -k
# curl https://<fortune-https_pod_ip> -k -v
# exit
```

---

# Step 4: Inspect Mounted Files

1. **Check cert mounts.**

```bash
kubectl exec fortune-https -c web-server -- mount | grep certs
```

2. **Describe Pod to verify volumes.**

```bash
kubectl describe pod fortune-https
```

3. **Check environment variables from ConfigMap.**

```bash
kubectl exec -it fortune-https -- sh
# env | grep INTERVAL
# exit
```

4. **Inspect mounted cert files inside web-server container.**

```bash
kubectl exec -it -c web-server fortune-https -- sh
# cd /etc/nginx/certs/
# ls
exit
```

---

# Step 5: Cleanup

```bash
kubectl delete --force pod fortune-https
kubectl delete cm fortune-config
kubectl delete secrets fortune-https
```

---

# 🔑 Key Takeaways for CKAD

* ConfigMaps are ideal for non-sensitive configuration (env vars & volume files).
* Secrets are base64-encoded, not encrypted — but meant for sensitive content.
* Pods can mount ConfigMaps and Secrets as files or expose them as environment variables.
* Using debug Pods (jump Pods) is essential for testing endpoints and configs.
* TLS configuration via Secrets is a real-world Kubernetes skill and exam-relevant.
* Always clean up after labs to avoid conflicts with future ConfigMap/Secret names.

---