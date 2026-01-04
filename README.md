# Age of Containers/Kubernetes LAB REPO ( AoCK)

Welcome to the hands-on lab repository for the **AoCK** Training. This training is structured over 3 days and contains a series of practical labs to help you master Kubernetes cluster operations to meet CKAD/CKA Objective.

---

### 🚀 How to Access Your Lab Environment

Each participant will be provided access to their own Kubernetes cluster, hosted on cloud.

---
### 🚀 Software

The following software/cloud service may be useful in the labs and will make your life easier

#### Cloud Service

* QuayIO - https://quay.io/   
  - or  DockerHub - https://hub.docker.com/
* GitLab - https://gitlab.com
  - or GitHub - https://github.com
* Lens Desktop - https://k8slens.dev/

#### Desktop Service

* WSL Linux - https://learn.microsoft.com/en-us/windows/wsl/install
* VS Code - https://code.visualstudio.com/
* Podman Desktop: https://podman-desktop.io/downloads  
  - or DockerDesktop https://www.docker.com/products/docker-desktop/
* git - https://git-scm.com/downloads

>> WSL Linux is only for Windows Desktop/Laptop, if you are using Mac or Linux, You're GOOD to GO! 😎

>> Lens Desktop requires Sign Up and Download 😎

---

### 🔐 SSH Access (Default Method)

Use the following SSH command to connect to your assigned k8s cluster via jumphost:

```bash
ssh droot@ssh.stuXX.steven.asia
```

>> You must have Linux (WSL) or Windows PowerShell / Terminal to access jumphost.

>> Replace `XX` with your assigned student number.

>> ⚠️ The temporary password will be given to you during the training session.

>> ⚠️ You will be forced to change the password to protect your Lab Env.

---

### 🔁 Alternative Access Method (If SSH Is Blocked)

Some corporate laptops or VPN configurations may **block direct SSH access**.

If you **cannot connect via direct SSH**, please use the **WebSSH jump access** instead.

**WebSSH URL:**
```
https://webssh.cognitoz.com
```

Steps:
1. Open the WebSSH URL in your browser
2. Enter your assigned SSH host (same as below), username, and password
3. Connect — you will be logged directly into your Docker jumphost

> ✅ If direct SSH works for you, **continue using SSH as normal**. WebSSH is only a fallback option.

---

### 👥 Student-to-Cluster Mapping

| Student No | SSH Host                         | Assigned Student |
|-----------|----------------------------------|------------------|
| stu01     | `droot@ssh.stu01.steven.asia`    | Steven (Instructor) |
| stu02     | `droot@ssh.stu02.steven.asia`    | Ahmad Asyraf Bin Aminuddin |
| stu03     | `droot@ssh.stu03.steven.asia`    | Bala Sri Bindu Yarra |
| stu04     | `droot@ssh.stu04.steven.asia`    | Gouru Ramesh Gouru |
| stu05     | `droot@ssh.stu05.steven.asia`    | Mohd Arif Bin Omar |
| stu06     | `droot@ssh.stu06.steven.asia`    | Narsing Rao Vakiti |
| stu07     | `droot@ssh.stu07.steven.asia`    | Pramod Patil |
| stu08     | `droot@ssh.stu08.steven.asia`    | Ravichandran Aadithyan |
| stu09     | `droot@ssh.stu09.steven.asia`    | Sate Planillo Patenia |
| stu10     | `droot@ssh.stu10.steven.asia`    | Sreenivas Neelakandan |
| stu11     | `droot@ssh.stu11.steven.asia`    | Syazwani Binti Mustafa |
| stu12     | `droot@ssh.stu12.steven.asia`    | Vigneshwaran Natarajan |
| stu13     | `droot@ssh.stu13.steven.asia`    | Vishal Kathuria |

---

Each jumphost is isolated, and you’ll have full `sudo` access via the `droot` account to complete the labs in this repository.

---

### 🚀 Git Clone

You need to clone this repo to your assigned SSH jump machine, so you can access the Kubernetes manifest files.

Once you are logged in to your jumphost, run:

```bash
git clone https://github.com/stv707/age_of_containers.git
```

---

## 🚀 Lab Setup Overview

![alt text](image-1.png)

---

# ⚠️ Warning !

* ⚠️ Lab Usage Policy – READ THIS OR REGRET LATER ⚠️
* 🚫 Do NOT abuse the machine provided to you
  >> this environment is monitored and any misuse is unacceptable.

* 🔒 Any form of abuse will result in immediate revocation of access!
  >> No exceptions, No appeals.

---

* 🧪 Do NOT attempt any lab exercise unless explicitly instructed by Steven.
  >> Some labs have interdependencies, and jumping ahead without supervision will break things
  
  >> **if you break things, then you own the mess you create**

---

* 👊 This is your only warning.
  >> If you act like a cowboy, don’t expect support when it blows up in your face.

---
>> Happy hacking! Happy Learning! 🚧

>> www.steven.com.my

---

### ✅ Container Labs

1. [Lab1 - Running and managing Docker containers and images](./c-labs/1-running_containers/README.md)
2. [Lab2 - Changing images](./c-labs/2-changing_images/README.md)
3. [Lab3 - Building your own images](./c-labs/3-building_images/README.md)
4. [Lab4 - Sharing images](./c-labs/4-sharing_images/README.md)
5. [Lab5 - Volumes](./c-labs/5-volumes/README.md)
6. [Lab6 - Networking](./c-labs/6-networking/README.md)
7. [LabExtra - Docker-Compose](./c-labs/7-docker-compose/README.md)

---
### ✅ Kubernetes Labs
1. [Lab 7 – Pods](./k-labs/lab7/README.md)
2. [Lab 8 – Liveness Probes, ReplicationController, ReplicaSet](./k-labs/lab8/README.md)
3. [Lab 9 – Services, LoadBalancer, Ingress](./k-labs/lab9/README.md)
4. [Lab 10 – ConfigMaps & Secrets](./k-labs/lab10/README.md)
5. [Lab 11 – Volumes (emptyDir, hostPath, PVC/PV)](./k-labs/lab11/README.md)
6. [Lab 12 – Deployments, Rollouts & Rollbacks](./k-labs/lab12/README.md)
7. [Lab 13 – Installing Apps Using Helm](./k-labs/lab13/readme.md)
8. [Lab 14 – Troubleshooting Kubernetes Applications](./k-labs/lab14/readme.md)

---
### Build a Kubernetes Cluster in Digital Ocean

* Get $200 Free credit!
* Sign up with the link below

[![DigitalOcean Referral Badge](https://web-platforms.sfo2.cdn.digitaloceanspaces.com/WWW/Badge%201.svg)](https://www.digitalocean.com/?refcode=365040451555&utm_campaign=Referral_Invite&utm_medium=Referral_Program&utm_source=badge)

