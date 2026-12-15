# Module 1: Bulk User Provisioning

## Project
Northstar Technologies - Microsoft Entra ID IAM Homelab

## Objective
Demonstrate the ability to provision multiple employee identities in Microsoft Entra ID using CSV bulk upload.

## Scenario
Northstar Technologies needed to create employee accounts for its Human Resources, IT, Finance, and Sales departments.

Instead of manually creating each account, I used Microsoft Entra ID's bulk user creation functionality.

## Tools Used
- Microsoft Azure Portal
- Microsoft Entra Admin Center
- Microsoft Entra ID
- CSV file

## Implementation Steps

1. Accessed the Microsoft Entra admin center.
2. Navigated to Identity > Users > All users.
3. Selected Bulk operations > Bulk create.
4. Prepared a CSV file containing employee display names, User Principal Names (UPNs), and initial passwords.
5. Uploaded the CSV file.
6. Submitted the bulk creation request.
7. Reviewed the bulk operation results.
8. Verified that all eight employee accounts were successfully created.

## Results

Status: Successful

Users provisioned: 8

Departments represented:
- Human Resources
- Information Technology
- Finance
- Sales

## IAM Concepts Demonstrated

- Identity provisioning
- User Principal Names (UPNs)
- Bulk account creation
- CSV-based identity management
- User account administration

## Security Considerations

- Temporary passwords were generated for each account.
- Password information was not included in the public GitHub repository.
- Only fictional employee identities were used.
- Account creation results were verified after submission.

## Lessons Learned

I learned how to provision multiple identities efficiently using Microsoft Entra ID's bulk creation feature.

Bulk provisioning reduces repetitive administrative work and provides a consistent approach to creating employee accounts.

## Evidence

Screenshots to be added:
- [x] Successful bulk creation results
- [x] All eight users visible in Microsoft Entra ID

## Project Status

Completed
