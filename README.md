# 🚀 Jenkins on Kubernetes with Dynamic Agents

This guide walks through deploying Jenkins on Kubernetes and configuring it to **dynamically provision build agents** (pods) for CI/CD workloads.

---

## 📋 Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Prerequisites](#prerequisites)
4. [Deployment Steps](#deployment-steps)

   * [1️⃣ Create Namespace](#1️⃣-create-namespace)
   * [2️⃣ Create Service Account and RBAC](#2️⃣-create-service-account-and-rbac)
   * [3️⃣ Deploy Jenkins Controller](#3️⃣-deploy-jenkins-controller)
   * [4️⃣ Access Jenkins UI](#4️⃣-access-jenkins-ui)
   * [5️⃣ Configure Kubernetes Cloud in Jenkins](#5️⃣-configure-kubernetes-cloud-in-jenkins)
   * [6️⃣ Create Pod Template](#6️⃣-create-pod-template)
   * [7️⃣ Test Dynamic Agent Creation](#7️⃣-test-dynamic-agent-creation)
5. [Verification](#verification)
6. [Troubleshooting](#troubleshooting)
7. [Next Steps](#next-steps)

---

## 🧭 Overview

Jenkins can integrate natively with Kubernetes to **launch build agents as ephemeral pods**.
When a job runs:

* Jenkins requests a pod from the Kubernetes API.
* The pod is automatically created, connects to Jenkins, executes the build, and self-destructs when finished.

This approach gives **infinite scalability**, **no idle agents**, and **clean isolated environments** for every job.

---

## 🏗️ Architecture

```
┌────────────────────────────┐
│ Jenkins Controller (Pod)   │
│  Namespace: devops-tools   │
│  ServiceAccount: jenkins-admin │
└─────────────┬──────────────┘
              │
        K8s API Server
              │
      ┌───────┴────────┐
      │ Dynamic Agent Pods │
      │ (jenkins/inbound-agent) │
      └─────────────────────────┘
```

---

## ⚙️ Prerequisites

* ✅ Kubernetes cluster (e.g., Minikube, EKS, AKS, GKE)
* ✅ `kubectl` CLI configured
* ✅ `helm` CLI (optional for Helm-based install)
* ✅ Basic understanding of Jenkins and K8s
* 🧠 Namespace: `devops-tools`

---

## 🚀 Deployment Steps

---

### 1️⃣ Create Namespace

```bash
kubectl create namespace devops-tools
```

---

### 2️⃣ Create Service Account and RBAC

Create a file named `jenkins-admin-rbac.yaml`:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: jenkins-admin
  namespace: devops-tools
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: jenkins-admin-role
  namespace: devops-tools
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/exec", "pods/log", "secrets", "configmaps"]
    verbs: ["get", "list", "watch", "create", "delete"]
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["batch"]
    resources: ["jobs"]
    verbs: ["get", "list", "watch", "create", "delete"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: jenkins-admin-binding
  namespace: devops-tools
subjects:
  - kind: ServiceAccount
    name: jenkins-admin
    namespace: devops-tools
roleRef:
  kind: Role
  name: jenkins-admin-role
  apiGroup: rbac.authorization.k8s.io
```

Apply it:

```bash
kubectl apply -f jenkins-admin-rbac.yaml
```

---

### 3️⃣ Deploy Jenkins Controller

Here’s a minimal deployment for testing:

**jenkins-deployment.yaml**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jenkins-deployment
  namespace: devops-tools
spec:
  replicas: 1
  selector:
    matchLabels:
      app: jenkins
  template:
    metadata:
      labels:
        app: jenkins
    spec:
      serviceAccountName: jenkins-admin
      containers:
        - name: jenkins
          image: jenkins/jenkins:lts-jdk17
          ports:
            - containerPort: 8080
            - containerPort: 50000
          volumeMounts:
            - name: jenkins-data
              mountPath: /var/jenkins_home
      volumes:
        - name: jenkins-data
          emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: jenkins-service
  namespace: devops-tools
spec:
  type: NodePort
  ports:
    - port: 8080
      targetPort: 8080
      nodePort: 32000
    - port: 50000
      targetPort: 50000
      nodePort: 32001
  selector:
    app: jenkins
```

Deploy Jenkins:

```bash
kubectl apply -f jenkins-deployment.yaml
```

---

### 4️⃣ Access Jenkins UI

Find your Minikube IP:

```bash
minikube ip
```

Access Jenkins at:

```
http://<minikube-ip>:32000
```

Retrieve the initial admin password:

```bash
kubectl exec -it -n devops-tools deploy/jenkins-deployment -- cat /var/jenkins_home/secrets/initialAdminPassword
```

Complete the setup wizard → install suggested plugins.

---

### 5️⃣ Configure Kubernetes Cloud in Jenkins

In Jenkins UI:

> **Manage Jenkins → Configure Clouds → Add a new cloud → Kubernetes**

Fill in:

| Field                    | Value                                                        |
| ------------------------ | ------------------------------------------------------------ |
| **Kubernetes URL**       | `https://kubernetes.default:443`                             |
| **Kubernetes Namespace** | `devops-tools`                                               |
| **Credentials**          | Select “Service Account” (auto-detected)                     |
| **Jenkins URL**          | `http://jenkins-service.devops-tools.svc.cluster.local:8080` |
| **Jenkins tunnel**       | `jenkins-service.devops-tools.svc.cluster.local:50000`       |
| **Pod Retention**        | `Never`                                                      |

Click **Test Connection** → ✅ should say **Connected to Kubernetes v1.xx.x**

---

### 6️⃣ Create Pod Template

Add a new **Pod Template** under your Kubernetes cloud:

| Field               | Value                |
| ------------------- | -------------------- |
| **Name**            | `jenkins-agent-test` |
| **Namespace**       | `devops-tools`       |
| **Labels**          | `k8s-agent`          |
| **Service Account** | `jenkins-admin`      |
| **Pod Retention**   | `Never`              |

**Container Configuration:**

| Field                 | Value                          |
| --------------------- | ------------------------------ |
| **Name**              | `jnlp`                         |
| **Image**             | `jenkins/inbound-agent:latest` |
| **TTY Enabled**       | ✅                              |
| **Working Directory** | `/home/jenkins/agent`          |
| **Request CPU**       | `200m`                         |
| **Request Memory**    | `256Mi`                        |

Click **Save**.

---

### 7️⃣ Test Dynamic Agent Creation

Create a **new Pipeline Job** → paste the following script:

```groovy
pipeline {
  agent { label 'k8s-agent' }

  stages {
    stage('Test Pod Provisioning') {
      steps {
        sh '''
          echo "✅ Jenkins agent is running inside Kubernetes!"
          hostname
          sleep 5
        '''
      }
    }
  }
}
```

Run the pipeline.

---

## 🔍 Verification

Check pods in the namespace:

```bash
kubectl get pods -n devops-tools -w
```

Expected flow:

```
jenkins-agent-xyz123   Pending → Running → Completed → Terminating
```

In Jenkins logs:

```
Running on jenkins-agent-xyz123 in /home/jenkins/agent/workspace/test
✅ Jenkins agent is running inside Kubernetes!
Finished: SUCCESS
```

🎉 Success! Jenkins dynamically created and destroyed a Kubernetes pod for your job.

---

## 🧰 Troubleshooting

| Issue                          | Cause                                | Fix                                |
| ------------------------------ | ------------------------------------ | ---------------------------------- |
| `Cannot connect to Kubernetes` | Missing RBAC or wrong ServiceAccount | Verify `jenkins-admin` RoleBinding |
| Agent pod stuck in `Pending`   | Node resource shortage               | Increase Minikube CPU/memory       |
| Jenkins can’t reach pod        | Wrong `Jenkins URL` or `tunnel`      | Use full service DNS names         |
| Pod never terminates           | Pod Retention set to “Always”        | Change to “Never”                  |

---

## 🪄 Next Steps

* Add multiple pod templates for different languages:

  * Maven: `maven:3.9.4-eclipse-temurin-17`
  * Node.js: `node:20-alpine`
  * Terraform: `hashicorp/terraform:1.8`
* Use Jenkins Shared Libraries for reusable pipelines
* Store pipelines in Git for versioning
* Secure Jenkins with Ingress + HTTPS
* Migrate to Helm for production

---

## 📦 Cleanup

To delete everything:

```bash
kubectl delete ns devops-tools
```

---

## 🧩 Author Notes

This setup is ideal for:

* Testing Jenkins agent provisioning on Kubernetes
* Lightweight CI pipelines in Minikube or dev clusters
* Base template for scaling Jenkins in enterprises

---

