# Microsoft Entra ID IAM Homelab

![Microsoft Entra ID](https://img.shields.io/badge/Microsoft-Entra_ID-0078D4?logo=microsoft&logoColor=white)
![Azure](https://img.shields.io/badge/Platform-Microsoft_Azure-0078D4?logo=microsoftazure&logoColor=white)
![IAM](https://img.shields.io/badge/Focus-Identity_%26_Access_Management-purple)
![Status](https://img.shields.io/badge/Project-In_Progress-orange)

A hands-on Identity and Access Management (IAM) homelab built using Microsoft Azure and Microsoft Entra ID. This project simulates enterprise identity administration and demonstrates practical IAM concepts through real-world scenarios.

## Project Overview

This project simulates an enterprise identity environment for a fictional organization called **Northstar Technologies**.

The objective is to build and manage an identity infrastructure that supports employee provisioning, access management, authentication, and identity security.

Through this homelab, I am developing practical experience with Microsoft Entra ID and strengthening my understanding of enterprise IAM operations.

## Business Scenario

Northstar Technologies is a fictional organization with four departments:

- Human Resources
- Information Technology
- Finance
- Sales

The organization needs a centralized identity management solution to manage employee accounts, control access to resources, enforce authentication requirements, and monitor identity-related activities.

As the IAM Administrator, I am responsible for implementing and maintaining these identity controls.

## Project Architecture

The lab follows a simplified enterprise identity management structure:

```text
       Northstar Technologies
                 |
          Microsoft Entra ID
                 |
       Employee Identities
                 |
       Department Security Groups
                 |
       Access Management (RBAC)
                 |
       Authentication & Security
                 |
       Identity Monitoring
```

## Technologies & Tools

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud environment |
| Microsoft Entra ID | Identity management |
| Microsoft Authenticator | Multifactor authentication |
| GitHub | Project documentation and version control |
| CSV | Bulk user provisioning |

## Hands-On Lab Modules

| Module | Description | Status |
|---|---|---|
       | 01 | Azure and Entra ID environment setup | Completed |
| 02 | Bulk user provisioning using CSV | Completed |
| 03 | Security group management | Planned |
| 04 | Role-Based Access Control (RBAC) | Planned |
| 05 | Multifactor Authentication (MFA) | Planned |
| 06 | Conditional Access policy design | Planned |
| 07 | Joiner-Mover-Leaver (JML) lifecycle | Planned |
| 08 | Access reviews | Planned |
| 09 | Sign-in and audit log investigations | Planned |

## Skills Demonstrated

- Identity provisioning
- User account administration
- User Principal Name (UPN) management
- CSV-based bulk provisioning
- Security group management
- Role-Based Access Control (RBAC)
- Multifactor Authentication (MFA)
- Least privilege
- Identity lifecycle management
- Identity security monitoring

*Skills are added to the completed list as the corresponding exercises are performed.*

## Completed Lab: Bulk User Provisioning

**Objective:** Provision multiple employee identities using Microsoft Entra ID bulk operations.

**Implementation:**

1. Accessed the Microsoft Entra admin center.
2. Navigated to Users > Bulk operations.
3. Prepared a CSV containing employee display names, UPNs, and initial passwords.
4. Uploaded the CSV using the Bulk Create feature.
5. Submitted the bulk provisioning operation.
6. Verified successful account creation.

**Results:**
- Successfully created 8 fictional employee accounts.
- Assigned unique User Principal Names.
- Generated individual temporary passwords.
- Verified successful bulk operation results.

## Project Documentation

Detailed lab instructions, implementation steps, and findings will be maintained in the `documentation/` directory.

## Security Considerations

- Only fictional employee identities are used.
- Temporary passwords and credentials are never published.
- Least privilege is a core design principle.
- Administrative permissions are assigned based on job responsibilities.
- Screenshots are reviewed before public sharing.

## Learning Objectives

This project is helping me develop practical IAM administration skills and understand how organizations manage identities throughout the employee lifecycle.

My focus is on building hands-on experience that I can apply in an enterprise IAM Analyst or Identity Administrator role.

## Disclaimer

This is an independent educational homelab using fictional employee identities. It is not affiliated with or representative of a production enterprise environment.

All configurations are performed in a personal lab environment. Feature availability depends on Microsoft Entra licensing.

---

**Author:** Martrea

**Project:** Microsoft Entra ID IAM Homelab

**Repository:** https://github.com/martreamarshall/entra-id-homelab
