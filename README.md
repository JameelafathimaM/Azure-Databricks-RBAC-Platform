# Secure Role-Based Data Analytics Platform

## Project Overview

This project focuses on designing and implementing a secure role-based data analytics platform using Microsoft Azure services. It uses Azure Databricks and Microsoft Entra ID to manage user identities and control access to data based on assigned roles.

The platform aims to ensure that users can access only the data and resources permitted by their roles. It uses Azure Role-Based Access Control (RBAC) for resource-level permissions and Unity Catalog for data-level access management.

## Objectives

- Implement role-based access control for a cloud-based analytics platform.
- Integrate Microsoft Entra ID for identity and group management.
- Configure Azure RBAC to manage access to Azure resources.
- Use Unity Catalog to manage permissions for catalogs, schemas, tables, and views.
- Securely manage credentials using Azure Key Vault.
- Monitor platform activities and resource health.

## Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud platform |
| Azure Databricks | Data processing and analytics |
| Microsoft Entra ID | Identity and group management |
| Unity Catalog | Data access governance |
| Azure RBAC | Resource-level access control |
| Azure Data Factory | Data pipeline orchestration |
| Azure Data Lake Storage Gen2 | Data storage |
| Azure Key Vault | Secure credential management |
| Azure Monitor | Monitoring and diagnostics |
| GitHub | Source code and project version control |

## Proposed Architecture

The platform follows a layered approach:

1. **Identity Layer:** Microsoft Entra ID manages users and security groups.
2. **Access Control Layer:** Azure RBAC controls access to Azure resources.
3. **Data Storage Layer:** Azure Data Lake Storage Gen2 stores the datasets.
4. **Data Processing Layer:** Azure Databricks processes and analyses data.
5. **Data Governance Layer:** Unity Catalog manages permissions at the data level.
6. **Security and Monitoring Layer:** Azure Key Vault and Azure Monitor support credential management and monitoring.

## User Roles

The platform considers three main user roles:

| Role | Access |
|---|---|
| Administrator | Manages users, groups, resources, and permissions |
| Data Engineer | Accesses approved datasets and performs data processing |
| Data Analyst | Accesses permitted datasets for analysis |

## Implementation Scope

The implementation focuses on:

- Creating and configuring the required Azure resources.
- Setting up Microsoft Entra ID security groups.
- Assigning appropriate Azure RBAC permissions.
- Configuring Unity Catalog permissions.
- Connecting Azure storage with Databricks.
- Testing permitted and restricted data access.
- Monitoring resource activities and platform health.

## Expected Outcome

The expected outcome is a functional cloud-based analytics platform where access to resources and datasets is controlled based on user roles. The implementation demonstrates how identity management, resource-level permissions, and data-level governance can work together to improve security in cloud analytics environments.

## Project Information

**Project Type:** M.Tech Dissertation  
**Domain:** Cloud Computing and Data Security  
**Platform:** Microsoft Azure  
**Primary Technologies:** Azure Databricks and Microsoft Entra ID

## Author
Jameela Fathima M
M.Tech Software Systems  
BITS Pilani – Work Integrated Learning Programme (WILP)
