# Scenario 2: Employee Department Transfer

## Project Overview
This exercise demonstrates the identity lifecycle management process for an employee transferring between departments at Northstar Technologies.

## Business Scenario
David Wilson transferred from the Finance department to the IT department.

His previous role was Financial Analyst. His new role is IT Support Specialist.

The objective was to update his identity information and ensure that his access reflected his new responsibilities.

## Tasks Completed

1. Updated David Wilson's department from Finance to IT.
2. Updated his job title to IT Support Specialist.
3. Removed David from the `SG-Finance` security group.
4. Added David to the `SG-IT` security group.
5. Verified that his account remained enabled.
6. Verified his updated group membership.

## Access Management Considerations

**Access Removal:** Removing David from `SG-Finance` was important because he no longer required access associated with his former department.

**Access Assignment:** Adding him to `SG-IT` aligned his group membership with his new job responsibilities.

**Least Privilege:** Employees should receive access appropriate to their current roles, not retain unnecessary access from previous positions.

## Verification

- [x] Department updated.
- [x] Job title updated.
- [x] Removed from previous department group.
- [x] Added to new department group.
- [x] Account remains enabled.
- [x] New group membership verified.

## Skills Demonstrated

- Identity lifecycle management
- Employee attribute updates
- Security group administration
- Access removal and reassignment
- Least privilege
- Access verification

## Tools Used
- Microsoft Entra ID
- Microsoft Azure portal

## Project Type
Hands-on IAM homelab exercise using fictional employee data.
