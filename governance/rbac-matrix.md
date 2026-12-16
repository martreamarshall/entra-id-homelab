# Northstar Technologies - Role-Based Access Control (RBAC) Matrix

## 1. Overview

This document defines the role-based access structure for the fictional Northstar Technologies organization.

The purpose of RBAC is to ensure employees receive access based on their job responsibilities and department.

## 2. Department Access Matrix

| Department | Security Group | Business Role | Access Purpose |
|---|---|---|---|
| Human Resources | SG-HR | HR Coordinator | HR-related resources |
| Information Technology | SG-IT | IT Support | IT systems and support resources |
| Finance | SG-Finance | Financial Analyst | Financial resources |
| Sales | SG-Sales | Sales Representative | Sales-related resources |

## 3. Administrative Access

| User | Administrative Role | Business Justification |
|---|---|---|
| Michael Brown | Helpdesk Administrator | IT support and account troubleshooting |

Administrative permissions should only be assigned when required for job responsibilities.

## 4. Access Control Principles

- Least Privilege: Employees receive only the access necessary for their jobs.
- Role-Based Access: Access is assigned based on organizational responsibilities.
- Separation of Duties: Sensitive responsibilities should be divided where appropriate.
- Access Reviews: Group memberships and privileged assignments should be reviewed periodically.
- Timely Revocation: Outdated access should be removed when employees change roles or leave the organization.

## 5. Access Management Responsibilities

| Activity | Responsibility |
|---|---|
| Requesting access | Employee or manager |
| Approving access | Authorized manager or resource owner |
| Provisioning access | IAM Administrator |
| Reviewing access | Manager or designated access reviewer |
| Removing access | IAM Administrator |

## 6. Review Schedule

Recommended review frequency:

- Standard employee access: Quarterly
- Privileged administrative access: Monthly
- Employee transfers: When the transfer occurs
- Employee departures: Promptly upon notification

## 7. Important Notes

This matrix is a proposed governance design for the Northstar Technologies lab. It documents intended access by department and role. It does not represent actual application permissions or prove that each security group has been connected to protected resources.

## 8. Skills Demonstrated

- Role-Based Access Control (RBAC)
- Least-privilege principles
- Access governance
- Privileged access management awareness
- Access review planning
- IAM documentation
