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
| Primarily uses Kerberos for authentication. NTLM as alternative option | Uses HTTP and HTTPS protocols such as SAML, WS-Federation, OpenID connect (OIDC) and OAuth as their federation and sign-in protocols: <br><br> 1. <ins>SAML</ins>: Entra ID acts as the identity provider and send a signed SAML assertion to the application after sign-in. <br>**Common use case**: Enterprise web apps and older SaaS apps. <br> 2. <ins>WS-Federation</ins>: A legacy federation protocol that can let an app redirect users to Entra ID for authentication. <br>**Common use case**: Some older Microsoft or enterprise apps.<br>3. <ins>OIDC</ins>: An identity layer built on OAuth 2.0. The app gets an ID token describing the signed-in user, and may also get an access token for an API.<br>**Common use case**: Modern web, mobile and single-page apps.<br>4. <ins>OAuth</ins>: An authorization framework. The app gets an access token to call a protected resource. OAuth 2.0 aloine is not a sign-in protocol, OIDC adds user authentication.<br>**Common use case**: Apps accessing APIs

## 3. Microsoft Entra ID as a directory service for cloud apps
## 4. Compare MIcrosoft Entra ID Premium Plan 1 and Plan 2
## 5. Microsoft Entra Domain Services
