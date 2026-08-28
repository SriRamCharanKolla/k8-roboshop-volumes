# RoboShop Microservices on Kubernetes with Persistent Storage (`k8-roboshop-volumes`)

This repository contains the production-grade Kubernetes architecture for the **RoboShop E-Commerce Application** deployed with **Dynamic Persistent Storage** (AWS EBS CSI Driver & AWS EFS CSI Driver), StatefulSets, Headless Services, and Decoupled ConfigMaps.

---

## 🏗️ Storage & Workload Architecture Overview

```mermaid
graph TD
    subgraph "Kubernetes Cluster (roboshop namespace)"
        SC["StorageClass: roboshop-ebs<br/>(WaitForFirstConsumer)"]
        
        subgraph "Stateful Databases (StatefulSet)"
            MDB_SS["StatefulSet: mongodb<br/>(Pod: mongodb-0)"]
            MDB_HL["Service: mongodb-headless<br/>(clusterIP: None)"]
            MDB_SVC["Service: mongodb<br/>(ClusterIP: 27017)"]
            MDB_PVC["volumeClaimTemplates:<br/>mongodb-mongodb-0 (1Gi)"]
        end

        subgraph "Stateless Microservices (Deployment)"
            CAT_DEP["Deployment: catalogue<br/>(image: ramcharankola2/catalogue:1.0.1)"]
            CAT_CM["ConfigMap: catalogue<br/>(MONGO_URL: mongodb://mongodb:27017/catalogue)"]
            CAT_SVC["Service: catalogue<br/>(ClusterIP: 8080)"]
        end

        SC -.->|"Dynamic AWS EBS Provisioning"| MDB_PVC
        MDB_PVC ==>|Mounted to /data/db| MDB_SS
        MDB_SS --- MDB_HL
        MDB_SS --- MDB_SVC

        CAT_CM -->|Injected via envFrom| CAT_DEP
        CAT_DEP ==>|Query Product Data on Port 27017| MDB_SVC
        CAT_DEP --- CAT_SVC
    end
```

---

## 📁 Repository Structure & Components Matrix

| Directory / File | Kind | Tier | Storage & Purpose |
| :--- | :--- | :--- | :--- |
| [`namespace.yaml`](file:///Users/sriramcharankolla/Desktop/DevOps/k8-roboshop-volumes/namespace.yaml) | `Namespace` | Cluster Scope | Logical isolation for all `roboshop` resources and PVCs |
| [`ebs-sc.yaml`](file:///Users/sriramcharankolla/Desktop/DevOps/k8-roboshop-volumes/ebs-sc.yaml) | `StorageClass` | Storage Tier | Dynamic AWS EBS Provisioner with `WaitForFirstConsumer` AZ matching |
| [`mongodb/manifest.yaml`](file:///Users/sriramcharankolla/Desktop/DevOps/k8-roboshop-volumes/mongodb/manifest.yaml) | `StatefulSet`, `Headless Service`, `ClusterIP` | Database Tier | MongoDB stateful database with dynamic EBS volume mounted to `/data/db` |
| [`catalogue/manifest.yaml`](file:///Users/sriramcharankolla/Desktop/DevOps/k8-roboshop-volumes/catalogue/manifest.yaml) | `ConfigMap`, `Deployment`, `Service` | Backend Tier | Node.js Catalogue service connecting to `mongodb:27017` |

---

## 🔑 Key Engineering Concepts

### 1. StatefulSet vs Deployment for Databases
* **Deployments** are designed for *stateless* applications (like Catalogue, Cart, User). Pods have random hashes (`catalogue-574f9644d6-8x7tw`) and can be destroyed/re-created freely.
* **StatefulSets** are designed for *stateful* workloads (MongoDB, MySQL). They guarantee:
  1. **Deterministic Pod Names:** `mongodb-0`, `mongodb-1`, etc.
  2. **Dedicated Storage:** `volumeClaimTemplates` automatically provisions and attaches an independent AWS EBS disk (`mongodb-mongodb-0`) to each respective Pod replica.
  3. **Ordered Scaling & Termination:** Starts in order (0 $\rightarrow$ 1 $\rightarrow$ 2) and terminates in reverse order (2 $\rightarrow$ 1 $\rightarrow$ 0) to prevent data corruption.

### 2. Headless Service (`clusterIP: None`)
* Required by StatefulSets (`spec.serviceName: "mongodb-headless"`).
* Unlike a standard Service (which assigns a single virtual ClusterIP), a Headless Service does not assign an IP. Instead, CoreDNS returns direct **A-records** pointing directly to individual pod IPs:
  ```text
  mongodb-0.mongodb-headless.roboshop.svc.cluster.local
  ```
* Essential for clustering, master-slave replication, and peer discovery.

### 3. Dynamic AWS EBS Volume Allocation (`ebs-sc.yaml`)
* Uses `volumeBindingMode: WaitForFirstConsumer`.
* **Why this is critical for AWS EKS:** AWS EBS volumes are locked to a single Availability Zone (e.g., `us-east-1d`). `WaitForFirstConsumer` delays creating the EBS volume until the Kubernetes scheduler assigns the Pod to a node, ensuring the EBS disk is created in the **exact same AZ** as the worker node!

---

## 🚀 Deployment & Verification Guide

### 1. Prerequisites (EKS Cluster & EBS CSI Driver)
Before deploying, ensure your EKS cluster has the AWS EBS CSI driver addon installed:
```bash
# Verify AWS caller identity
aws sts get-caller-identity

# Connect kubectl to your EKS cluster
aws eks update-kubeconfig --region us-east-1 --name roboshop-cluster

# Verify EBS CSI Driver Addon
eksctl get addon --cluster roboshop-cluster --region us-east-1
```

---

### 2. Step-by-Step Deployment Flow

```bash
# Step 1: Create Namespace
kubectl apply -f namespace.yaml

# Step 2: Switch default context to roboshop namespace (fast workflow)
kubens roboshop

# Step 3: Create the AWS EBS StorageClass
kubectl apply -f ebs-sc.yaml

# Step 4: Deploy MongoDB StatefulSet, Headless Service, and ClusterIP
kubectl apply -f mongodb/manifest.yaml

# Verify MongoDB Pod and dynamically created PVC/PV:
kubectl get statefulset,pods,pvc,pv -n roboshop

# Step 5: Deploy Catalogue Microservice (ConfigMap, Deployment, Service)
kubectl apply -f catalogue/manifest.yaml

# Verify Catalogue Deployment rollout:
kubectl rollout status deployment/catalogue -n roboshop
kubectl get pods,svc -n roboshop
```

---

### 3. End-to-End Verification & Database Testing

```bash
# Test 1: Check MongoDB log initialization
kubectl logs -f mongodb-0 -n roboshop

# Test 2: Check Catalogue connection to MongoDB
kubectl logs -f deployment/catalogue -n roboshop

# Test 3: Test internal Catalogue HTTP API endpoint
kubectl run debug --rm -i --tty --image=curlimages/curl --restart=Never -n roboshop -- curl -s http://catalogue:8080/health
```

---

## 🛠️ Troubleshooting & Debugging

### 1. PVC Stuck in `Pending` State
* **Symptom:** `kubectl get pvc -n roboshop` shows `mongodb-mongodb-0` in `Pending`.
* **Cause:** `WaitForFirstConsumer` is waiting for the Pod to be scheduled. If the Pod cannot be scheduled (e.g. no nodes with sufficient CPU/memory or missing EBS CSI controller), the PVC will stay pending.
* **Fix:**
  ```bash
  kubectl describe pod mongodb-0 -n roboshop
  kubectl describe pvc mongodb-mongodb-0 -n roboshop
  ```

### 2. Multi-AZ Attachment Error (`VolumeZoneMismatch`)
* **Symptom:** `AttachVolume.Attach failed for volume ... volume is in zone us-east-1a, node is in zone us-east-1b`.
* **Fix:** Using `ebs-sc.yaml` with `volumeBindingMode: WaitForFirstConsumer` eliminates this problem automatically.

---

## 🧹 Teardown & Resource Cleanup

```bash
# Delete microservice workloads:
kubectl delete -f catalogue/manifest.yaml
kubectl delete -f mongodb/manifest.yaml

# Delete PVCs (ReclaimPolicy: Retain keeps EBS disks in AWS; delete manually if needed):
kubectl delete pvc --all -n roboshop

# Delete StorageClass & Namespace:
kubectl delete -f ebs-sc.yaml
kubectl delete -f namespace.yaml
```
