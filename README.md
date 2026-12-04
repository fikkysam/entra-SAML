# Enterprise Hybrid Identity and Access Management — SAML SSO Lab

## Overview

This repository documents a hands-on hybrid identity lab connecting on-premises Active Directory Domain Services (AD DS), Microsoft Entra ID, and a SAML 2.0 service provider built with SimpleSAMLphp.

The practical objective was to create an on-premises test identity, use Microsoft Entra Connect to bring that identity into Microsoft Entra ID, assign access through a security group, validate federated authentication to a SAML service provider, and demonstrate Conditional Access controls over the application.

## Architecture

```text
Active Directory Domain Services (lab.local)
        |
        | Microsoft Entra Connect
        | (directory synchronization)
        v
Microsoft Entra ID (fikayo.onmicrosoft.com)
        |
        | SAML 2.0 Identity Provider
        | Enterprise application: IAM-Lab-SAML-Application
        v
Cloudflare Quick Tunnel (temporary HTTPS endpoint)
        |
        v
SimpleSAMLphp (SAML Service Provider) on XAMPP / Windows
```

**Roles in the SAML exchange**
- Microsoft Entra ID: Identity Provider (IdP); authenticates the user and issues the SAML response.
- SimpleSAMLphp: Service Provider (SP); receives and processes the SAML response.
- Cloudflare Quick Tunnel: exposes the local XAMPP-hosted SP through a temporary HTTPS hostname for remote SAML testing.

## What I implemented

### 1. Active Directory foundation
- Used the `lab.local` AD DS domain.
- Created an `IAM-Lab` OU structure with separate containers for Admins, Disabled Accounts, Groups, Service Accounts, Users, and Workstations.
- Created the test user **Daniel Anderson** in the IAM-Lab Users OU.
- Created security groups for the lab, including `GG-M365-Users`, `GG-Salesforce-Users`, and `GG-ServiceNow-Users`.

### 2. Microsoft Entra Connect and directory synchronization
- Configured **Microsoft Entra Connect** to connect the on-premises Active Directory environment to Microsoft Entra ID and synchronize the selected identity.
- Verified Daniel Anderson in Active Directory using PowerShell.
- Added Daniel to `GG-M365-Users` and verified the group membership.
- Confirmed the corresponding user and group membership in the Entra admin center.
- Confirmed the Entra user record reports **On-premises sync enabled**.

### 3. Entra enterprise application and SAML configuration
- Created the enterprise application `IAM-Lab-SAML-Application`.
- Assigned the `GG-M365-Users` security group to the enterprise application.
- Selected SAML as the single sign-on method.
- Configured the SP Entity ID, Reply URL (ACS), and Logout URL using the public HTTPS tunnel hostname.
- Downloaded the Entra federation metadata XML and converted it to SimpleSAMLphp remote IdP metadata.
- Configured the SimpleSAMLphp `default-sp` authentication source to use the Entra tenant IdP entity ID.

### 4. SimpleSAMLphp and SSO validation
- Installed SimpleSAMLphp with Composer and hosted its public endpoint through XAMPP / Apache.
- Configured the SP base URL and authentication source for the Cloudflare HTTPS hostname.
- Used the SimpleSAMLphp authentication-source test page to initiate SP-initiated SAML sign-in.
- Successfully authenticated both the Entra administrator account and the synchronized **Daniel Anderson** test account.
- Verified the returned SAML subject and identity attributes on the SimpleSAMLphp session status page, including Daniel's email-format NameID.

### 5. Conditional Access — MFA requirement
- Created a Conditional Access policy named `mfa policy`.
- Scoped the policy to the Daniel Anderson test account and the `IAM-Lab-SAML-Application` enterprise application.
- Configured the grant control to **Grant access** with **Require multifactor authentication**.
- Tested the sign-in flow and observed a Microsoft Authenticator number-matching approval challenge.
- Completed authentication and verified that Daniel reached the SimpleSAMLphp session status page.

### 6. Conditional Access — location-based blocking
- Created a named location called `block-canada-lab` and configured it as a country-based location for **Canada**.
- Created a Conditional Access policy named `BLOCK CANADA`.
- Scoped the policy to the Daniel Anderson test account and the `IAM-Lab-SAML-Application` enterprise application.
- Configured the Network condition to include the `block-canada-lab` named location.
- Configured the grant control to **Block access** and enabled the policy.
- Tested Daniel's access from Canada. Microsoft Entra displayed: **“You cannot access this right now”** and explained that the sign-in succeeded but did not meet the access criteria.
- This demonstrates the distinction between authentication and authorization: Daniel's identity was authenticated, but Conditional Access denied access to the protected application based on the sign-in location.

**Policy scope note:** The location-blocking policy targets the Daniel Anderson lab account and the specified SAML enterprise application. It is not a tenant-wide location restriction.

## Evidence screenshots

The selected evidence set is intended to show distinct implementation milestones rather than every intermediate or duplicate screen capture.

| # | Screenshot | What it demonstrates |
|---|---|---|
| 01 | `01-active-directory-ou-structure.jpg` | The IAM-Lab OU layout in Active Directory Users and Computers. |
| 02 | `02-create-daniel-anderson-ad-user.jpg` | Creation of the Daniel Anderson AD DS test account in the IAM-Lab Users OU. |
| 03 | `03-daniel-anderson-ad-user-properties.jpg` | Daniel's AD user properties and lab description. |
| 04 | `04-daniel-anderson-account-settings.jpg` | Daniel's account logon name and account settings. |
| 05 | `05-active-directory-security-groups.jpg` | Security groups created in the IAM-Lab Groups OU. |
| 06 | `06-powershell-verify-group-membership.jpg` | PowerShell verification that Daniel is a member of `GG-M365-Users`. |
| 07 | `07-entra-group-member-daniel.jpg` | Daniel displayed as a member of the Entra `GG-M365-Users` group. |
| 08 | `08-create-enterprise-application.jpg` | Creation of the custom enterprise application in the Entra app gallery. |
| 09 | `09-enterprise-application-overview.jpg` | The `IAM-Lab-SAML-Application` enterprise application overview. |
| 10 | `10-assign-security-group-to-app.jpg` | Assignment of `GG-M365-Users` to the enterprise application. |
| 11 | `11-entra-basic-saml-configuration.jpg` | The SAML SP Entity ID, ACS Reply URL, and related endpoint configuration. |
| 12 | `12-entra-daniel-hybrid-sync-status.jpg` | Daniel's Entra user profile showing on-premises synchronization enabled. |
| 13 | `13-powershell-verify-daniel-ad-account.jpg` | PowerShell verification of Daniel's AD account attributes and distinguished name. |
| 14 | `14-create-m365-security-group.jpg` | Creation of the `GG-M365-Users` global security group. |
| 15 | `15-daniel-successful-saml-login.jpg` | Successful SAML sign-in as Daniel, with the returned identity attributes and email-format NameID displayed by SimpleSAMLphp. |
| 16 | `16-create-canada-named-location.jpg` | The named-location configuration for `block-canada-lab` in Microsoft Entra Conditional Access. |
| 17 | `17-block-canada-policy-user-and-app-scope.jpg` | The `BLOCK CANADA` policy scoped to Daniel Anderson and the SAML enterprise application. |
| 18 | `18-block-canada-policy-network-condition.jpg` | Selection of the `block-canada-lab` named location in the policy's network condition. |
| 19 | `19-block-canada-policy-configuration.jpg` | The policy configuration page showing the selected target resource and location condition. |
| 20 | `20-daniel-canada-location-access-blocked.jpg` | Daniel's sign-in being denied because the sign-in did not meet the Conditional Access requirements. |

Place the corresponding image files in `evidence/screenshots/` using the filenames above. Review screenshots before publishing; redact tenant identifiers, object identifiers, email addresses, and other details you do not want publicly exposed.

## Repository layout

```text
entra-SAML/
├── README.md
└── evidence/
    └── screenshots/
        ├── 01-active-directory-ou-structure.jpg
        ├── ...
        ├── 15-daniel-successful-saml-login.jpg
        ├── 16-create-canada-named-location.jpg
        ├── 17-block-canada-policy-user-and-app-scope.jpg
        ├── 18-block-canada-policy-network-condition.jpg
        ├── 19-block-canada-policy-configuration.jpg
        └── 20-daniel-canada-location-access-blocked.jpg
```

## Technologies and tools

- Windows Server / Active Directory Domain Services
- Active Directory Users and Computers
- PowerShell ActiveDirectory module
- Microsoft Entra ID
- Microsoft Entra Connect
- Conditional Access and named locations
- Enterprise applications and SAML 2.0
- Microsoft Authenticator
- SimpleSAMLphp
- PHP and Composer
- XAMPP / Apache
- Cloudflare Quick Tunnel

## Important lab notes

- The Cloudflare **Quick Tunnel** hostname is temporary. If it changes, update the SimpleSAMLphp `baseurlpath`, the SP Entity ID and ACS / logout URLs in Entra, and any other URL values that depend on that hostname.
- Keep the Quick Tunnel process running while testing the externally accessible SP.
- Do not commit private keys, passwords, SimpleSAMLphp admin credentials, secrets, or unredacted production identity data.
- Before publishing screenshots, review them for tenant identifiers, object identifiers, user email addresses, and other information you do not want publicly exposed.
- The Canada blocking policy is a lab demonstration scoped to one test user and one enterprise application. Do not use this as a production policy without reviewing exclusions, emergency access accounts, location accuracy, and organizational requirements.
- This is a lab demonstration. It validates the SAML sign-in flow, synchronized test identity, MFA requirement, and country-based access restriction; it does not by itself demonstrate SCIM provisioning or a production-ready deployment.

## Outcome

The lab successfully demonstrated a hybrid identity path in which an account created in on-premises Active Directory was brought into Microsoft Entra ID using Microsoft Entra Connect, included in an assigned security group, and authenticated through Microsoft Entra ID to a SimpleSAMLphp SAML 2.0 service provider. It also demonstrated Conditional Access controls requiring MFA and blocking the selected test account from the SAML application when the sign-in originated from Canada.
