# Containerization and Orchestration  

## Overview
I have containerized applications and deployed them into managed Kubernetes clusters (AKS, EKS, OpenShift).  
This includes building Docker images, writing Helm charts, and automating Kubernetes operations with Ansible.  

---

## 🔹 Dockerization
- Wrote Dockerfiles to containerize **Java, .NET, and Python** applications.  
- Stored and versioned images in **JFrog Artifactory** and **Azure Container Registry (ACR)**.  
- Optimized images with multi-stage builds and minimized layers for performance.  

**Impact:** Simplified deployment workflows and ensured consistency across environments.  

---

## 🔹 Kubernetes (AKS & EKS)
- Provisioned and managed **Azure Kubernetes Service (AKS)** clusters using Terraform.  
- Deployed workloads to **AWS EKS** clusters migrated from on-prem OpenShift.  
- Configured:
  - Role-Based Access Control (RBAC).  
  - ConfigMaps, Secrets, and Pod security policies.  
  - Horizontal Pod Autoscalers for scaling workloads.  
- Integrated AKS/EKS clusters with Prometheus and Grafana for monitoring.  

**Impact:** Achieved high availability, scalability, and faster workload deployments.  

---

## 🔹 Helm Charts
- Authored and maintained **Helm charts** for microservices applications.  
- Automated Helm deployments using GitHub Actions and Jenkins.  
- Integrated Helm with **AWS Secrets Manager** and Key Vault for secure config.  

**Impact:** Simplified deployment process for multi-service apps and improved repeatability.  

---

## 🔹 OpenShift
- Managed on-prem **OpenShift clusters** using `oc CLI`.  
- Migrated workloads from **OpenShift → AWS EKS** with Helm and Jenkins integration.  
- Tuned OpenShift clusters for performance and implemented zero-downtime upgrades.  

**Impact:** Reduced infrastructure overhead and modernized workloads into managed Kubernetes.  

---

## 🔹 Ansible for Cluster Ops
- Automated cluster upgrades, patching, and RBAC role assignments with Ansible.  
- Built playbooks to install monitoring agents and manage namespaces.  

**Impact:** Reduced manual operational effort and ensured standardized cluster configurations.  

---

## 🔹 Tools & Technologies
- Docker  
- Kubernetes (AKS, EKS, OpenShift)  
- Helm  
- Ansible  

---

## 📈 Results
- Enabled consistent deployments of containerized applications.  
- Improved developer velocity by abstracting complex Kubernetes operations.  
- Reduced downtime through automated scaling and failover strategies.  
