# Module 6: Access Reviews and IAM Auditing

## Overview

This module demonstrates how an IAM Analyst performs manual access reviews and audits user permissions in Microsoft Entra ID.

The fictional Northstar Technologies environment was used to review departmental security groups and administrative role assignments.

## 1. Departmental Security Group Reviews

Reviewed four departmental security groups.

| Security Group | Expected Members                             | Review Result |
| -------------- | -------------------------------------------- | ------------- |
| SG-HR          | Sarah Johnson, Amanda Clark, Olivia Martinez | Verified      |
| SG-IT          | Michael Brown, James Miller                  | Verified      |
| SG-Finance     | Jessica Davis, Robert Lewis, David Wilson    | Verified      |
| SG-Sales       | No members                                   | Verified      |

### Review Findings

- Confirmed HR group membership.
- Confirmed IT group membership.
- Confirmed Finance group membership.
- Verified Sales group was empty following employee transfers and offboarding.
- No unexpected group memberships were identified during these checks.

## 2. Administrative Role Audit

Reviewed the Helpdesk Administrator role.

### Audit Finding

| Field                 | Result                 |
| --------------------- | ---------------------- |
| Administrative Role   | Helpdesk Administrator |
| Assigned User         | Michael Brown          |
| Assignment Verified   | Yes                    |
| User Profile Verified | Yes                    |

The role assignment was reviewed from both the administrative role page and Michael Brown's individual user profile.

### Security Observation

Helpdesk Administrator is a privileged role. Its assignment should be periodically reviewed to confirm business justification and continued need.

## 3. IAM Concepts Demonstrated

**Access Reviews:** Checking whether users have appropriate access to organizational resources.

**Group Membership Auditing:** Reviewing security group memberships for unexpected or outdated access.

**Privileged Access Review:** Examining administrative role assignments to identify elevated permissions.

**Least Privilege:** Ensuring users receive only the permissions necessary for their responsibilities.

**Audit Documentation:** Recording review activities and findings for accountability.

## 4. Audit Results

| Audit Area                        | Result        |
| --------------------------------- | ------------- |
| HR group membership               | Verified      |
| IT group membership               | Verified      |
| Finance group membership          | Verified      |
| Sales group membership            | Verified      |
| Helpdesk Administrator assignment | Verified      |
| Unexpected memberships identified | None observed |

Note: This was a manual review of selected group memberships and one administrative role. It was not a complete organization-wide access certification.

## 5. Evidence and Screenshots

- [x] SG-HR membership review
- [x] SG-IT membership review
- [x] SG-Finance membership review
- [x] SG-Sales membership review
- [x] Helpdesk Administrator role assignment
- [x] Michael Brown assigned roles

## 6. Skills Demonstrated

- Microsoft Entra ID administration
- Security group membership reviews
- Administrative role auditing
- Privileged access awareness
- Least-privilege principles
- IAM audit documentation
- Access verification

## Lessons Learned

This exercise demonstrated how IAM Analysts review user access and administrative permissions to identify unnecessary or outdated access.

Regular access reviews help organizations maintain appropriate permissions, reduce security risks, and support compliance requirements.
