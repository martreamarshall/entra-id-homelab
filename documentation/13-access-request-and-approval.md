# Scenario 6: Access Request and Approval Workflow

## Project Overview
This exercise demonstrates access request evaluation, approval requirements, employee eligibility verification, and temporary access management using Microsoft Entra ID.

## Business Scenario
A manager submitted an access request for Amanda Clark, an HR employee, requesting membership in the Finance security group (`SG-Finance`) for a temporary 30-day project.

## Investigation Findings

| Review Area | Finding |
|---|---|
| Employee | Amanda Clark |
| Department | Human Resources |
| Requested Group | SG-Finance |
| Request Duration | 30 days |
| Account Status | Disabled |
| Current Group Membership | None |

## Access Decision

**Decision: Denied pending employment verification.**

Amanda's account was previously disabled as part of the employee offboarding process. A manager's request alone does not establish that she is eligible to receive access.

Before reconsidering the request:
1. HR must confirm that Amanda has been rehired.
2. The employee must complete the appropriate onboarding process.
3. The manager must provide a valid business justification.
4. The appropriate resource owner or authorized approver must approve the request.

## Temporary Access Management

If Amanda is rehired and the request is approved:
- Grant only the access required for the project.
- Use the appropriate approved access group.
- Set the access period to 30 days.
- Establish an expiration or scheduled removal process.
- Verify that access is removed when the project ends.

## Security Principles Demonstrated

- Least privilege
- Employment status verification
- Access approval and authorization
- Temporary access management
- Joiner-Mover-Leaver (JML) processes
- Access lifecycle management

## Tools Used
- Microsoft Entra ID
- Microsoft Azure portal
- GitHub for documentation

## Conclusion
The request was denied because Amanda's account remains disabled following offboarding. Access should not be restored until HR confirms rehire and the required onboarding and approval processes are completed.

No changes were made to the user's account or group memberships during this investigation.
