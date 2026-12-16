# Module 5: Identity Lifecycle Management

## Overview

This module demonstrates the Joiner-Mover-Leaver (JML) identity lifecycle process using Microsoft Entra ID.

The project simulates how an IAM Analyst manages employee accounts and access throughout the employee lifecycle at Northstar Technologies.

## 1. Joiner Process: Employee Onboarding

Created a fictional employee account for Olivia Martinez.

### Employee Information

| Attribute      | Value                  |
| -------------- | ---------------------- |
| Name           | Olivia Martinez        |
| Username       | olivia.martinez        |
| Department     | Human Resources        |
| Job Title      | HR Coordinator         |
| Company        | Northstar Technologies |
| Employee Type  | Employee               |
| Account Status | Enabled                |
| Security Group | SG-HR                  |

### Tasks Completed

- [x] Created a new Entra ID user account.
- [x] Configured employee profile attributes.
- [x] Set department and job title.
- [x] Assigned the employee to the HR security group.
- [x] Verified account status.
- [x] Verified group membership.

## 2. Mover Process: Employee Department Transfer

Simulated an internal department transfer for David Wilson.

### Employee Transfer

| Attribute      | Before               | After             |
| -------------- | -------------------- | ----------------- |
| Name           | David Wilson         | David Wilson      |
| Department     | Sales                | Finance           |
| Job Title      | Sales Representative | Financial Analyst |
| Security Group | SG-Sales             | SG-Finance        |

### Tasks Completed

- [x] Updated employee department.
- [x] Updated employee job title.
- [x] Removed outdated SG-Sales membership.
- [x] Added SG-Finance membership.
- [x] Verified new group membership.
- [x] Confirmed account remained enabled.

## 3. IAM Concepts Demonstrated

**Identity Provisioning:** Creating a new identity in Microsoft Entra ID.

**Identity Attributes:** Maintaining employee information such as department, job title, and employee type.

**Group-Based Access Management:** Assigning users to security groups based on their organizational responsibilities.

**Joiner Process:** Providing a new employee with an account and appropriate initial access.

**Mover Process:** Updating employee attributes and adjusting access when an employee changes roles or departments.

## 4. Security Considerations

- New employees should receive only the access required for their job.
- User attributes should accurately reflect organizational records.
- Group membership should follow the organization's access policies.
- Outdated access should be removed when employees change roles.
- Temporary passwords should be handled securely.
- Account creation and access assignments should be documented.

## 5. Evidence and Screenshots

- [x] Olivia Martinez user account
- [x] Olivia's employee profile attributes
- [x] Olivia's SG-HR group membership
- [x] David Wilson updated employee profile
- [x] David's SG-Finance group membership
- [x] Verification that David is no longer in SG-Sales

## 6. Skills Demonstrated

- Microsoft Entra ID user provisioning
- Employee onboarding
- Employee department transfers
- Identity attribute management
- Security group assignment and removal
- Account status verification
- Identity lifecycle management

## Lessons Learned

These exercises demonstrated how an IAM Analyst provisions new employee accounts and adjusts access when employees change departments.

The Joiner process establishes initial access, while the Mover process ensures that existing access is updated to reflect an employee's new responsibilities.

The next phase will demonstrate the Leaver process, including account disablement and access removal.


## 3. Leaver Process: Employee Offboarding

Simulated employee offboarding for Emily Taylor.

### Employee Information

| Attribute | Value |
|---|---|
| Name | Emily Taylor |
| Department | Sales |
| Security Group | SG-Sales |
| Account Status Before | Enabled |
| Account Status After | Disabled |

### Tasks Completed

- [x] Located the departing employee's account.
- [x] Disabled the employee account.
- [x] Removed SG-Sales group membership.
- [x] Verified the account was disabled.
- [x] Confirmed the account remained in Entra ID.

### IAM Concepts Demonstrated

**Account Deprovisioning:** Disabling an employee account when employment ends.

**Access Revocation:** Removing security group memberships to clean up assigned access.

**Account Retention:** Preserving the disabled account for potential auditing and organizational recordkeeping, subject to retention policies.

### Security Considerations

- Disable departing employees' accounts promptly.
- Revoke assigned access and review other access paths.
- Review active sessions, application assignments, and privileged permissions as part of a complete offboarding process.
- Preserve account records according to organizational retention requirements.
- Document offboarding activities for auditing.

## 4. Final Identity Lifecycle Summary

Successfully demonstrated all three stages of the Joiner-Mover-Leaver process.

| Lifecycle Stage | Employee | Actions |
|---|---|---|
| Joiner | Olivia Martinez | Created account, configured attributes, assigned HR group |
| Mover | David Wilson | Updated department, removed Sales group, assigned Finance group |
| Leaver | Emily Taylor | Disabled account, removed Sales group membership |

## Lessons Learned

This project demonstrated how IAM Analysts manage user identities throughout the employee lifecycle.

The Joiner process establishes initial access, the Mover process updates access when responsibilities change, and the Leaver process removes access when employment ends.

These processes help organizations maintain appropriate access, reduce unnecessary permissions, and support security and compliance requirements.
