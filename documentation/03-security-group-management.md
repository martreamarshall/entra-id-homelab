# Module 2: Security Group Management

## Project Overview

This module demonstrates how to create and manage department-based security groups in Microsoft Entra ID.

The lab uses a fictional organization, Northstar Technologies, with four departments: Human Resources, IT, Finance, and Sales.

## Objectives

- Create security groups for each department.
- Assign users to the appropriate groups.
- Verify group membership.
- Understand how security groups support access management.
- Practice organizing users based on business roles and departments.

## Environment

- **Platform:** Microsoft Entra ID
- **Portal:** [https://entra.microsoft.com/](https://entra.microsoft.com/)
- **Group Type:** Security
- **Membership Type:** Assigned
- **Organization:** Northstar Technologies (fictional)

## Group Configuration

The following security groups are planned for this lab:

| Group Name | Department             | Assigned Users              |
| ---------- | ---------------------- | --------------------------- |
| SG-HR      | Human Resources        | Sarah Johnson, Amanda Clark |
| SG-IT      | Information Technology | Michael Brown, James Miller |
| SG-Finance | Finance                | Jessica Davis, Robert Lewis |
| SG-Sales   | Sales                  | David Wilson, Emily Taylor  |

## Implementation Steps

1. Signed in to the Microsoft Entra admin center.
2. Navigated to **Identity > Groups > All groups**.
3. Selected **New group**.
4. Selected **Security** as the group type.
5. Entered the group name and description.
6. Set membership type to **Assigned**.
7. Added the appropriate department users.
8. Created the group.
9. Repeated the process for the remaining departments.
10. Verified group membership.

## Results

**Status:** In Progress

After implementation, document the following:

- [x] Created SG-HR.
- [x] Created SG-IT.
- [x] Created SG-Finance.
- [x] Created SG-Sales.
- [x] Verified all eight user assignments.
- [x] Captured screenshots of the completed groups.

## IAM Concepts Demonstrated

**Security Groups:** Collections of users that can be managed together for access and permission assignments.

**Role-Based Access Control (RBAC):** An approach to assigning access based on job responsibilities.

**Least Privilege:** Users should receive only the access necessary to perform their job duties.

**Group-Based Access Management:** Access can be assigned to a group instead of managing permissions for each user individually.

## Security Considerations

- Use security groups to organize access by department or job function.
- Review group membership regularly.
- Remove users from groups when their job responsibilities change.
- Avoid assigning unnecessary administrative privileges.
- Follow the principle of least privilege.

## Evidence

Screenshots will be added to the project's `screenshots/` directory.

Suggested screenshots:

- `security-groups-overview.png`
- `sg-hr-members.png`
- `sg-it-members.png`
- `sg-finance-members.png`
- `sg-sales-members.png`

## Lessons Learned

This exercise demonstrates how Microsoft Entra security groups help administrators organize users and manage access more efficiently.

Instead of assigning permissions to individual users, administrators can use groups to simplify access management and make account administration more consistent.

---

**Disclaimer:** This project uses fictional users and a personal Microsoft Entra lab environment. No real company or employee information is included.
