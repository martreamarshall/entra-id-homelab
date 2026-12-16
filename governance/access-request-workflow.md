# Northstar Technologies - Access Request and Approval Workflow

## 1. Purpose

This document defines the process for requesting, approving, provisioning, and reviewing employee access to organizational resources.

The goal is to ensure access is authorized, documented, and appropriate for each employee's job responsibilities.

## 2. Access Request Process

The following steps describe the proposed access request workflow.

1. Employee identifies the resource or system they need.
2. Employee submits an access request to their manager.
3. Manager reviews the business justification.
4. Manager approves or rejects the request.
5. Approved requests are forwarded to the IAM Administrator.
6. IAM Administrator provisions the approved access.
7. Access assignment is documented.
8. Employee access is verified.

## 3. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| Employee | Submits access request |
| Manager | Reviews and approves business need |
| IAM Administrator | Provisions or removes access |
| Security Team | Reviews access and investigates concerns |
| Resource Owner | Confirms access requirements for their resource |

## 4. Sample Access Request

| Field | Example |
|---|---|
| Employee | Olivia Martinez |
| Department | Human Resources |
| Requested Access | HR Department Resources |
| Security Group | SG-HR |
| Business Justification | Required for HR Coordinator responsibilities |
| Request Status | Approved for lab demonstration |

## 5. Approval Requirements

- Access must have a documented business justification.
- Manager approval should occur before provisioning.
- Privileged access requires additional scrutiny.
- Access should follow the principle of least privilege.
- Rejected requests must not be provisioned.

## 6. Provisioning and Documentation

After approval, the IAM Administrator should:

- Verify the employee's identity.
- Confirm the requested access is appropriate.
- Assign the approved security group or permission.
- Verify the assignment.
- Record the date and person completing the change.

## 7. Access Removal

Access should be reviewed and removed when:

- An employee changes departments.
- An employee no longer needs a resource.
- Employment ends.
- A manager or resource owner identifies unnecessary access.

## 8. Audit Trail

Access requests should record:

- Employee name
- Requested resource
- Business justification
- Approver
- Approval date
- Provisioning date
- IAM Administrator
- Final request status

## 9. Skills Demonstrated

- Access request management
- Approval workflows
- Role-based access control
- Least-privilege principles
- Identity provisioning
- IAM documentation and auditing

## Important Note

This document represents a proposed governance workflow for the Northstar Technologies lab. It is not an automated approval workflow configured in Microsoft Entra ID.
