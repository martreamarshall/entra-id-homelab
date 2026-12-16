# Scenario 7: Privileged Access Management

## Project Overview
This exercise demonstrates privileged access evaluation and least privilege using Microsoft Entra ID.

## Business Scenario
A manager requested Global Administrator privileges for Sarah Johnson, an HR employee, to help troubleshoot employee login issues.

## Investigation and Access Decision

**Decision: Reject Global Administrator access.**

Global Administrator provides broad administrative permissions across Microsoft Entra ID and is excessive for the stated business requirement.

A less privileged role, such as Helpdesk Administrator, should be evaluated to determine whether it provides the required capabilities.

## Recommended Controls

- Require appropriate MFA protections.
- Obtain approval from the appropriate IT or security role owner.
- Limit privileged access to the approved duration.
- Review privileged role assignments regularly.
- Monitor administrative activity.
- Consider just-in-time access through Privileged Identity Management (PIM), where available.

## Security Principles Demonstrated

- Least privilege
- Privileged access management
- Role-based access control
- Separation of duties
- Temporary privileged access
- Administrative access reviews

## Conclusion
Global Administrator access was determined to be excessive for the requested troubleshooting responsibilities. A narrower administrative role should be evaluated and approved before any assignment.

No administrative role changes were made during this exercise.

## Tools Used
- Microsoft Entra ID
- Microsoft Azure portal
- GitHub
