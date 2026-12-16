# Scenario 3: Employee Offboarding

## Project Overview
This exercise demonstrates the employee offboarding process using Microsoft Entra ID at Northstar Technologies.

## Business Scenario
Amanda Clark, an HR Coordinator, is leaving the organization.

The objective was to disable her account and remove her department-based security group membership.

## Tasks Completed

1. Disabled Amanda Clark's Entra ID account.
2. Removed Amanda from the `SG-HR` security group.
3. Verified that her account status changed to Disabled.
4. Verified that she was no longer a member of any security groups.
5. Reviewed the `SG-HR` membership list to confirm her removal.

## Security Considerations

**Account Disablement:** Disabling the account prevents the former employee from signing in.

**Access Removal:** Removing Amanda from `SG-HR` ensures she no longer retains group-based access associated with her former department.

**Least Privilege:** Access should be removed when it is no longer required.

**Additional Offboarding Considerations:** In a production environment, offboarding should also include reviewing application assignments, administrative roles, active sessions, refresh tokens, and assigned licenses.

## Verification

- [x] Account disabled.
- [x] Removed from SG-HR.
- [x] Account status verified.
- [x] User group memberships checked.
- [x] SG-HR membership list reviewed.

## Skills Demonstrated

- Microsoft Entra ID user administration
- Employee offboarding
- Account disablement
- Security group management
- Access removal
- Identity lifecycle management
- Access verification

## Tools Used
- Microsoft Entra ID
- Microsoft Azure portal

## Project Type
Hands-on IAM homelab exercise using fictional employee data.
