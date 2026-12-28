# **Learning Objectives**

## 1. Microsoft Entra ID Basics

Formerly known as Azure Active Directory (AAD) is a cloud-based identity and access management service.
It helps organizations manage users, groups and devices, ensuring secure access to applications and resources.

What is used for?
  - Configure access to applications
  - Configure Single Sign On (SSO) to cloud-based SaaS applications
  - Manage Users and Groups
  - Provision users
  - Enable federation between organizations
  - Provide an identity management solution
  - Identify irregular sign-in activity
  - Configure Multi Factor Authentication (MFA)
  - Extend existing on-premises Active Directory implementations to Microsoft Entra ID
  - Configure Application Proxy (particularly useful to enable on-premise applications)
  - Configure Conditional Access

## 2. Compare Microsoft Entra ID and Active Directory Domain Services

| Active Directory Domain Services (ADDS)       | Microsoft Entra ID |
|------------|------------|
| True directory service, with hierarchical x.500 based structure | Primarily an identity solution designed for internet based applications  |
| Uses Organizational Units (OUs) and Group Policy Objects (GPO) | There are no OUs or GPOs |
| Uses Lightweight Directory access protocol (LDAP) to be queried | Uses the REST API over HTTP and HTTPS |
| Primarily uses Kerberos for authentication. NTLM as alternative option | Uses HTTP and HTTPS protocols such as SAML, WS-Federation, OpenID connect (OIDC) and OAuth as their federation and sign-in protocols: <br><br> 1. <ins>SAML</ins>: Entra ID acts as the identity provider and send a signed SAML assertion to the application after sign-in. <br>**Common use case**: Enterprise web apps and older SaaS apps. <br> 2. <ins>WS-Federation</ins>: A legacy federation protocol that can let an app redirect users to Entra ID for authentication. <br>**Common use case**: Some older Microsoft or enterprise apps.<br>3. <ins>OIDC</ins>: An identity layer built on OAuth 2.0. The app gets an ID token describing the signed-in user, and may also get an access token for an API.<br>**Common use case**: Modern web, mobile and single-page apps.<br>4. <ins>OAuth</ins>: An authorization framework. The app gets an access token to call a protected resource. OAuth 2.0 aloine is not a sign-in protocol, OIDC adds user authentication.<br>**Common use case**: Apps accessing APIs |
| Includes computer objects, which are computers joined to an ctive Directory domain | Includes federation services, and many third-party services are federated with and trust Microsoft Entra ID |
| - Use DNS to locate resources such as domain controllers<br> - AD DS uses trusts between domains for delegated management | We setup federation acrross  businessess|

## 3. Microsoft Entra ID as a directory service for cloud apps

1. Cloud services such as Microsoft 365, Intune and Dynamics 365 require a directory
2. Each cloud service can have its own directory. We can have multiple directories within a tenant.
3. Entra ID can serve a single directory for multiple cloud services
4. Entra ID can enable SSO
5. Entra ID can also be used for custom apps
   
## 4. Compare MIcrosoft Entra ID Premium Plan 1 and Plan 2

| Feature | Entra ID Free | Entra ID P1 | Entra ID P2 |
|---|---|---|---|
| Self-service group management | Partially — basic group management | Yes | Yes |
| Advanced security reports and alerts | Partially — basic reports | Partially — advanced reports, limited risk details | Yes — full risk reports and alerts |
| Multi-factor authentication (MFA) | Partially — security defaults or basic per-user MFA | Yes — includes Conditional Access policies | Yes |
| Microsoft Identity Manager (MIM) | No | Yes — MIM 2016 licensing included | Yes — MIM 2016 licensing included |
| 99.9% enterprise SLA | Partially — check the SLA terms for your service | Partially — check the SLA terms for your service | Partially — check the SLA terms for your service |
| Self-service password reset with writeback | No | Yes — for hybrid users, with setup | Yes — for hybrid users, with setup |
| Cloud App Discovery | No | Yes | Yes |
| Microsoft Entra Connect Health | No | Yes | Yes |
| Identity Protection | Partially — limited report visibility | Partially — limited risk details; no risk-based policies | Yes — full risk features and policies |
| Privileged Identity Management (PIM) | No | No | Yes |

Who should use Entra ID Free License?
Small teams or basic cloud access that need user and group management, SSO, and baseline MFA through Security Defaults.
A small design agency with 12 employees using Microsoft 365

Who should use Entra ID Premium P1 License?
Organizations that need tailored access rules, such as requiring MFA for specific apps or users, plus hybrid features like password writeback and Connect Health.
A 400-person manufacturing company with office and remote staff

Who should use Entra ID Premium P2 License?
Organizations that need to respond to identity risk and tightly control admin access, using risk-based policies, Identity Protection, and PIM.
A large bank, healthcare provider, or global company

## 5. Microsoft Entra Domain Services

Managed service used to deploy Kerberos based directory service.
A common use case is Legacy app migration to Azure, but this app only support legacy authentication such Kerberos/NTLM.
In Entra Directory Services you can create users
There is only one way outbound trust
Underlying domain controllers are managed by Microsoft.

