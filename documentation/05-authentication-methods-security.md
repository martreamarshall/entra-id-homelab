# Module 4: Authentication Methods & Security

## Overview

This module explored authentication methods and security configurations in Microsoft Entra ID for the fictional Northstar Technologies environment.

The goal was to understand how organizations configure authentication options and manage temporary access credentials.

## 1. Authentication Methods Policy

Reviewed the following authentication methods:

| Authentication Method   | Status   |
| ----------------------- | -------- |
| Microsoft Authenticator | Enabled  |
| SMS                     | Disabled |
| Voice Call              | Disabled |
| Email OTP               | Enabled  |
| FIDO2                   | Enabled  |
| Temporary Access Pass   | Enabled  |

**Microsoft Authenticator authentication mode:** Microsoft-managed.

## 2. FIDO2 Passkey Profile

Created a FIDO2 passkey profile with the following settings:

- Profile name: `Northstar-Standard-Passkeys`
- Enforce attestation: No
- Passkey type: Synced

This exercise demonstrated how authentication methods can be configured to support passwordless authentication.

Note: The profile was created. User registration and authentication using this profile were not tested.

## 3. Temporary Access Pass (TAP)

Reviewed and configured the Temporary Access Pass policy.

| Setting          | Configuration |
| ---------------- | ------------- |
| Policy status    | Enabled       |
| Minimum lifetime | 1 hour        |
| Maximum lifetime | 8 hours       |
| Default lifetime | 1 hour        |
| One-time use     | Disabled      |
| Passcode length  | 8 characters  |

A Temporary Access Pass provides users with temporary access to help them register authentication methods or recover access to their accounts.

## 4. Conditional Access Limitation

Conditional Access policy creation was unavailable in this tenant. The lab scope was adjusted to focus on authentication methods and their configurations.

## 5. Security Considerations

- Strong authentication methods help reduce reliance on passwords.
- FIDO2 passkeys can provide phishing-resistant authentication.
- Temporary Access Passes should be short-lived and issued only after verifying the user's identity.
- One-time-use TAPs are preferable when the intended workflow supports them.
- Authentication method policies and Conditional Access serve different purposes.

## 6. Evidence and Screenshots

Add screenshots showing:

- [x] Authentication methods overview
- [x] Microsoft Authenticator settings
- [x] FIDO2 passkey profile
- [x] Temporary Access Pass settings

## 7. Skills Demonstrated

- Navigating Microsoft Entra authentication settings
- Reviewing authentication method policies
- Configuring a FIDO2 passkey profile
- Configuring Temporary Access Pass settings
- Understanding passwordless authentication
- Identifying authentication security considerations

## Lessons Learned

This module provided hands-on experience with Microsoft Entra authentication methods and temporary access credentials. It also demonstrated how tenant licensing and feature availability can affect IAM implementation.
