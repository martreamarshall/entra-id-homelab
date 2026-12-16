# Scenario 1: New Employee Onboarding

## Project Overview
This exercise demonstrates the onboarding process for a new employee at Northstar Technologies using Microsoft Entra ID.

## Business Scenario
Northstar Technologies hired Christopher Adams as an Accounts Payable Specialist in the Finance department.

The objective was to create his identity, configure his employee information, and assign the appropriate department-based security group.

## Tasks Completed

1. Created a new user account for Christopher Adams.
2. Configured the following profile attributes:
   - Department: Finance
   - Job Title: Accounts Payable Specialist
   - Username: christopher.adams
3. Assigned Christopher to the `SG-Finance` security group.
4. Verified that his account was enabled.
5. Verified his membership in `SG-Finance`.
6. Confirmed that no administrative roles were assigned.

## Security Considerations

**Least Privilege:** Christopher was assigned to the Finance security group based on his job responsibilities.

Department-based group assignments help organize access and reduce the risk of granting unnecessary permissions.

## Verification

- [x] User account created.
- [x] Employee attributes configured.
- [x] Correct security group assigned.
- [x] Account enabled.
- [x] Group membership verified.
- [x] Administrative role assignment checked.

## Skills Demonstrated

- Microsoft Entra ID user provisioning
- User attribute management
- Security group management
- Role-based access control concepts
- Least privilege
- Identity verification and documentation

## Tools Used
- Microsoft Entra ID
- Microsoft Azure portal

## Project Type
Hands-on IAM homelab exercise using fictional employee data.
