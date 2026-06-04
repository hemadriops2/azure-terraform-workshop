# azure-terraform-workshop
Terraform-based Azure infrastructure project designed to deploy and manage a multi-tier web application architecture. The solution includes networking, security, compute, storage, and application hosting components required to support frontend UI and backend API services following Infrastructure as Code (IaC) best practices.


Azure architeture :

                                        INTERNET
                                            |
                                            |
                                +----------------------+
                                | Azure Front Door     |
                                | Premium + WAF        |
                                +----------+-----------+
                                           |
                            --------------------------------
                            |                              |
                            | Health Probes               |
                            | Failover Routing            |
                            |                              |
                   PRIMARY REGION                    DR REGION
                   (Central India)                  (South India)
                            |                              |
                            |                              |
                  ====================         ====================
                  HUB & SPOKE MODEL            HUB & SPOKE MODEL
                  ====================         ====================


PRIMARY REGION (CENTRAL INDIA)
==============================

┌───────────────────────────────────────────────────────────────────────┐
│                            HUB VNET                                  │
│                          10.0.0.0/16                                 │
├───────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  Azure Firewall Premium                                               │
│  Azure Bastion                                                        │
│  VPN Gateway                                                          │
│  ExpressRoute Gateway (Optional)                                      │
│  DDoS Protection Plan                                                 │
│  Private DNS Zones                                                    │
│  Azure Monitor Agent                                                  │
│                                                                       │
└───────────────────────────────────────────────────────────────────────┘
                 |                  |                  |
                 |                  |                  |
      ------------        ----------         ----------
      |                  |                    |
      |                  |                    |
      ▼                  ▼                    ▼

┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
│ APP SPOKE        │ │ DATA SPOKE       │ │ MGMT SPOKE       │
│ 10.1.0.0/16      │ │ 10.2.0.0/16      │ │ 10.3.0.0/16      │
└──────────────────┘ └──────────────────┘ └──────────────────┘


APP SPOKE
==========

Application Gateway WAF
          |
          ▼

Azure Kubernetes Service (AKS)

Node Pools

System Pool
   |
   ├── CoreDNS
   ├── Metrics Server
   └── Ingress Controller

User Pool
   |
   ├── Frontend Pods
   ├── Product Service
   ├── User Service
   ├── Cart Service
   ├── Order Service
   ├── Inventory Service
   ├── Payment Service
   ├── Notification Service
   └── Search Service

Spot Pool (Optional)
   |
   ├── Batch Jobs
   ├── Reports
   └── Analytics

Container Registry
   |
   └── Azure Container Registry (ACR)

Autoscaling
   |
   ├── Cluster Autoscaler
   └── Horizontal Pod Autoscaler


DATA SPOKE
===========

Azure SQL Database
   |
   ├── Product Data
   ├── Orders
   ├── Transactions
   └── Customer Data

Azure Cosmos DB
   |
   ├── Product Catalog
   ├── Reviews
   └── User Activity

Azure Cache for Redis
   |
   ├── Sessions
   ├── Cart Data
   └── Frequently Accessed Products

Storage Account (GRS)
   |
   ├── Product Images
   ├── Invoices
   ├── Reports
   ├── Backups
   └── Logs

Private Endpoints
   |
   ├── SQL
   ├── Cosmos DB
   ├── Redis
   ├── Storage
   └── Key Vault


MANAGEMENT SPOKE
=================

Azure Key Vault
   |
   ├── Secrets
   ├── Certificates
   └── Connection Strings

Log Analytics Workspace

Azure Monitor

Application Insights

Recovery Services Vault

Microsoft Sentinel

Automation Account

Jump VM (Optional)



INTEGRATION / EVENTING
======================

Azure Service Bus
   |
   ├── Order Events
   ├── Payment Events
   └── Inventory Updates

Azure Event Grid
   |
   ├── Notifications
   ├── Blob Upload Events
   └── Audit Events



====================================================================
DISASTER RECOVERY REGION (SOUTH INDIA)
====================================================================

┌──────────────────────────────────────────────────────────────────┐
│                         DR HUB VNET                             │
│                       10.100.0.0/16                             │
├──────────────────────────────────────────────────────────────────┤
│ Azure Firewall Premium                                           │
│ Azure Bastion                                                    │
│ VPN Gateway                                                      │
│ Private DNS Zones                                                │
└──────────────────────────────────────────────────────────────────┘
                  |
        ---------------------
        |                   |
        ▼                   ▼

┌──────────────────┐   ┌──────────────────┐
│ DR APP SPOKE     │   │ DR DATA SPOKE    │
│ 10.101.0.0/16    │   │ 10.102.0.0/16    │
└──────────────────┘   └──────────────────┘


DR APP SPOKE
=============

Secondary AKS Cluster

Frontend Pods

Backend Pods

Ingress Controller

ACR Replication


DR DATA SPOKE
==============

Azure SQL Secondary
   |
   └── Active Geo Replication

Cosmos DB Multi-Region

Redis Geo Replication

Storage Account GRS

Private Endpoints



REPLICATION FLOW
=================

Primary SQL
      |
      | Geo Replication
      ▼
Secondary SQL

Primary Storage
      |
      | GRS Replication
      ▼
Secondary Storage

Primary Cosmos DB
      |
      | Multi Region Replication
      ▼
Secondary Cosmos DB

Primary ACR
      |
      | Image Replication
      ▼
Secondary ACR

GitHub / Azure DevOps
      |
      | CI/CD
      ▼
Primary AKS

      |
      | Deployment Replication
      ▼
Secondary AKS



TRAFFIC FLOW
============

User
  |
Azure Front Door
  |
  ├── Central India Healthy
  |        |
  |        ▼
  |     Primary AKS
  |
  └── Central India Down
           |
           ▼
      South India AKS