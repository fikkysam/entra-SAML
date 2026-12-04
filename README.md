# Enterprise Hybrid Identity and Access Management — SAML SSO Lab

## Overview

This repository documents a hands-on hybrid identity lab connecting on-premises Active Directory Domain Services (AD DS), Microsoft Entra ID, and a SAML 2.0 service provider built with SimpleSAMLphp.

The practical objective was to create an on-premises test identity, use Microsoft Entra Connect to bring that identity into Microsoft Entra ID, assign access through a security group, and validate federated authentication to a SAML service provider.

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

The selected screenshot archive is prepared separately as `entra-SAML-selected-evidence.zip`. Extract it into the repository's `evidence/screenshots/` directory to add the individual image files.

## Repository layout

After adding the evidence archive, the recommended layout is:

```text
entra-SAML/
├── README.md
└── evidence/
    └── screenshots/
        ├── 01-active-directory-ou-structure.jpg
        ├── 02-create-daniel-anderson-ad-user.jpg
        ├── ...
        └── 15-daniel-successful-saml-login.jpg
```

## Technologies and tools

- Windows Server / Active Directory Domain Services
- Active Directory Users and Computers
- PowerShell ActiveDirectory module
- Microsoft Entra ID
- Microsoft Entra Connect
- Enterprise applications and SAML 2.0
- SimpleSAMLphp
- PHP and Composer
- XAMPP / Apache
- Cloudflare Quick Tunnel

## Important lab notes

- The Cloudflare **Quick Tunnel** hostname is temporary. If it changes, update the SimpleSAMLphp `baseurlpath`, the SP Entity ID and ACS / logout URLs in Entra, and any other URL values that depend on that hostname.
- Keep the Quick Tunnel process running while testing the externally accessible SP.
- Do not commit private keys, passwords, SimpleSAMLphp admin credentials, secrets, or unredacted production identity data.
- Before publishing screenshots, review them for tenant identifiers, object identifiers, user email addresses, and other information you do not want publicly exposed.
- This is a lab demonstration. It validates the SAML sign-in flow and synchronized test identity; it does not by itself demonstrate SCIM provisioning or a production-ready deployment.

## Outcome

The lab successfully demonstrated a hybrid identity path in which an account created in on-premises Active Directory was brought into Microsoft Entra ID using Microsoft Entra Connect, included in an assigned security group, and authenticated through Microsoft Entra ID to a SimpleSAMLphp SAML 2.0 service provider. The successful Daniel Anderson sign-in is the end-to-end validation evidence for this implementation.
