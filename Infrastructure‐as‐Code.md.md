# Infrastructure as Code  

## Overview
Infrastructure as Code (IaC) has been a major part of my DevOps work, allowing environments to be provisioned and managed consistently across **Azure, AWS, and hybrid deployments**.  
I have written reusable modules and templates with **Terraform, Bicep, ARM, and CloudFormation** to standardize cloud infrastructure and reduce manual errors.  

---

## 🔹 Terraform Projects
- Developed **modular Terraform templates** to deploy:
  - Azure VNets, subnets, NSGs, UDRs, Firewalls.  
  - AKS clusters with RBAC, node pools, and ingress controllers.  
  - PostgreSQL, SQL Managed Instances, and storage accounts with encryption enabled.  
- Built AWS infrastructure using Terraform:
  - VPCs, EC2 instances, ELBs, RDS, S3, IAM roles.  
  - Provisioned AWS EKS clusters with autoscaling.  
- Used **remote state with DynamoDB and S3** for team collaboration.  
- Applied **Terraform provisioners** to trigger Ansible playbooks for post-deployment tasks.  

**Impact:** Reduced environment setup time from days to hours and ensured consistency across teams.  

---

## 🔹 Bicep & ARM Templates
- Authored **Bicep templates** for Azure App Services, Storage, VNets, and Key Vault.  
- Designed **ARM templates** for provisioning:
  - Multi-tier environments.  
  - Custom build steps integrated with PowerShell.  
- Automated deployments for Logic Apps, Service Bus, and Azure Functions using IaC.  

**Impact:** Enabled repeatable deployments in Azure environments without manual portal work.  

---

## 🔹 AWS CloudFormation
- Created **CloudFormation stacks** to deploy:
  - AWS VPC, RDS, EKS, ALB/ELB, and Route 53 DNS.  
  - Secure IAM roles, security groups, and SSL certificates.  
- Integrated with Jenkins to trigger stack updates during CI/CD workflows.  

**Impact:** Provided developers with on-demand, self-service AWS environments.  

---

## 🔹 Governance and Compliance
- Built **policy-driven templates** to enforce tagging, encryption, and RBAC.  
- Integrated IaC deployments with **Azure Policy** and **AWS Config** for compliance monitoring.  

**Impact:** Improved governance, audit readiness, and cost visibility.  

---

## 🔹 Tools & Technologies
- Terraform  
- Bicep, ARM Templates  
- AWS CloudFormation  
- Ansible Tower  

---

## 📈 Results
- Standardized infrastructure deployments across multi-cloud environments.  
- Reduced misconfigurations and manual errors.  
- Allowed faster scaling of infrastructure with IaC-driven automation.  
