
# Azure ARM Template – Linux VM Deployment

## Project Overview

This project demonstrates how to deploy a Linux Virtual Machine in Microsoft Azure using an Azure Resource Manager (ARM) template. 
ARM templates allow Infrastructure-as-Code (IaC) deployment where cloud resources are defined in JSON and automatically provisioned by Azure.

Instead of manually creating infrastructure components through the Azure portal, the ARM template defines the entire environment and Azure builds it automatically.

The deployment provisions the following resources:

• Virtual Machine (Linux Ubuntu 20.04)  
• Virtual Network  
• Subnet  
• Network Security Group  
• Public IP Address  
• Network Interface  

This demonstrates reproducible and automated infrastructure deployment using Azure ARM templates.

---

## Template Source

The base template used for this project came from the official Microsoft Azure Quickstart Templates repository:

https://github.com/Azure/azure-quickstart-templates

Template used:

vm-simple-linux

The template was customized to meet the project requirements.

---

## Template Modifications

Several modifications were made to the original template:

### VM Size Change

The VM size was changed to a smaller instance:

Standard_B1s

This instance provides:

• 1 vCPU  
• 1 GB RAM  

This satisfies the project requirement to customize the ARM template.

---

### Resource Tagging

A tag was added to all deployed resources:

{
 "tags": {
  "project": "ARM-Template-Demo"
 }
}

Tags help identify and organize Azure resources.

---

### Public IP Configuration Fix

During deployment the following error occurred:

Cannot create more than 0 IPv4 Basic SKU public IP addresses for this subscription in this region.

This was resolved by modifying the template:

Basic Public IP → Standard Public IP  
Dynamic allocation → Static allocation

These changes allowed the deployment to succeed.

---

## Deployment Steps

1. Open Azure Portal
2. Search for:

Template Deployment

3. Select:

Build your own template in the editor

4. Upload the ARM template:

templates/simple-linux-vm-template.json

5. Configure parameters:

VM name  
Admin username  
Authentication type  
VM size  
Region  

6. Click:

Review + Create

7. Click:

Create

Azure automatically provisions all infrastructure resources.

---

## Deployment Result

The ARM template successfully created the infrastructure.

Operating System:
Ubuntu 20.04

VM Size:
Standard_B1s

Example Public IP:
172.174.44.106

---

## Project Structure

azure-arm-linux-vm-iac
│
├── templates
│   └── simple-linux-vm-template.json
│
├── screenshots
│   └── (deployment screenshots)
│
├── docs
│   └── deployment-notes.md
│
├── README.md
└── .gitignore

---

## Key Skills Demonstrated

Azure Infrastructure as Code  
ARM Template Deployment  
Azure Networking Configuration  
Cloud Troubleshooting  
Resource Tagging and Governance  

---
