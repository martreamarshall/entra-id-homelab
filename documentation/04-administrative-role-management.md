# Module 3: Administrative Role Management

## Project Overview

This module demonstrates how to assign administrative roles in Microsoft Entra ID using Role-Based Access Control (RBAC).

The lab uses a fictional organization, Northstar Technologies, to demonstrate delegated administration and the principle of least privilege.

## Objectives

- Explore Microsoft Entra administrative roles.
- Understand delegated administration.
- Assign an administrative role to a user.
- Verify administrative role assignments.
- Understand the principle of least privilege.

## Environment

- **Platform:** Microsoft Entra ID
- **Portal:** https://entra.microsoft.com/
- **Role:** Helpdesk Administrator
- **Assigned User:** Michael Brown
- **Organization:** Northstar Technologies (fictional)

## Implementation Steps

1. Signed in to the Microsoft Entra admin center.
2. Navigated to Identity > Roles & admins.
3. Opened All roles.
4. Selected the Helpdesk Administrator role.
5. Reviewed the role description and existing assignments.
6. Selected Add assignments.
7. Searched for and selected Michael Brown.
8. Completed the administrative role assignment.
9. Navigated to Identity > Users > All users.
10. Opened Michael Brown's account.
11. Verified the Helpdesk Administrator role under Assigned roles.

## Results

**Status:** Completed

- [x] Located the Helpdesk Administrator role.
- [x] Reviewed role information.
- [x] Assigned the role to Michael Brown.
- [x] Verified the assignment in Microsoft Entra ID.

## IAM Concepts Demonstrated

**Role-Based Access Control (RBAC):** Assigning permissions based on a user's job responsibilities.

**Delegated Administration:** Giving designated users permission to perform specific administrative tasks without granting full administrative control.

**Least Privilege:** Providing only the permissions necessary to perform assigned responsibilities.

**Administrative Role Assignment:** Connecting a user account to a predefined administrative role.

## Security Considerations

- Avoid assigning Global Administrator privileges unless absolutely necessary.
- Review administrative role assignments regularly.
- Remove privileges when users no longer need them.
- Follow the principle of least privilege.
- Use dedicated administrative accounts and additional protections in production environments.

## Evidence

Suggested screenshots:

- `helpdesk-administrator-role.png`
- `michael-brown-role-assignment.png`

Screenshots should demonstrate the role configuration and successful assignment. Do not include passwords, authentication codes, or other sensitive information.

## Lessons Learned

This exercise demonstrated how Microsoft Entra ID supports delegated administration through built-in administrative roles.

By assigning Michael Brown the Helpdesk Administrator role instead of Global Administrator, the lab demonstrates how administrative responsibilities can be delegated while limiting unnecessary privileges.

---

**Disclaimer:** This project uses fictional users and a personal Microsoft Entra lab environment. No real company or employee information is included.
