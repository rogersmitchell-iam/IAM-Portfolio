# Enterprise SSO Interview Guide

## Tell me about a project where you implemented Single Sign-On (SSO).

### Situation

A fictional enterprise, Contoso Corporation, required a centralized authentication solution for enterprise applications. Users needed secure access to applications while reducing password fatigue and improving access governance.

### Task

The objective was to integrate an enterprise application with Microsoft Entra ID, implement group-based access management, review SAML-based Single Sign-On (SSO), and explore provisioning capabilities.

### Actions

- Added GitHub Enterprise Cloud as an Enterprise Application in Microsoft Entra ID
- Assigned application access through security groups
- Configured and reviewed SAML-based Single Sign-On settings
- Reviewed SAML claims and certificate configuration
- Explored provisioning workflows and identity lifecycle management concepts
- Implemented centralized application access management

### Result

Successfully demonstrated Enterprise Application Management, Single Sign-On concepts, SAML federation, and provisioning workflows using Microsoft Entra ID. The solution improved centralized authentication and strengthened access governance practices.

---

## What is Single Sign-On (SSO)?

Single Sign-On (SSO) allows users to authenticate once and gain access to multiple applications without needing to sign in separately to each application.

Benefits include:

- Improved user experience
- Reduced password fatigue
- Centralized authentication
- Better security controls
- Simplified user management

---

## What is SAML?

Security Assertion Markup Language (SAML) is an industry-standard protocol used to exchange authentication and authorization information between an Identity Provider (IdP) and a Service Provider (SP).

In this project:

- Microsoft Entra ID acted as the Identity Provider (IdP)
- GitHub Enterprise Cloud acted as the Service Provider (SP)

---

## What is the difference between Authentication and Authorization?

### Authentication

Authentication verifies a user’s identity.

Example:

- Username and password
- Multi-Factor Authentication (MFA)

### Authorization

Authorization determines what a user can access after authentication.

Example:

- Security Group membership
- Application assignments
- Role assignments

---

## Why did you use Security Groups for application assignments?

Security groups provide centralized access management.

Instead of assigning access directly to individual users:

- Users are added to groups
- Groups are assigned to applications

Benefits:

- Simplifies administration
- Improves scalability
- Supports least-privilege access
- Streamlines onboarding and offboarding

---

## What is Federation?

Federation is the establishment of trust between systems that allows authentication information to be shared securely.

In this project:

- Microsoft Entra ID generated authentication assertions
- GitHub trusted those assertions
- Users could authenticate centrally through Microsoft Entra ID

---

## What are Claims in SAML?

Claims are pieces of information sent from the Identity Provider to the Service Provider.

Examples include:

- First Name
- Last Name
- Email Address
- User Principal Name (UPN)

Claims allow applications to identify users and determine appropriate access.

---

## Why are SAML Certificates Important?

Certificates are used to establish trust between Microsoft Entra ID and the application.

They help:

- Verify authenticity
- Protect assertion integrity
- Prevent tampering

Certificates are a critical component of SAML federation.

---

## What is Provisioning?

Provisioning is the process of creating, updating, and removing user accounts in connected applications.

Provisioning supports:

- User onboarding
- User updates
- User offboarding
- Identity lifecycle management

---

## What is SCIM?

System for Cross-domain Identity Management (SCIM) is an industry-standard protocol used to automate user provisioning between identity providers and applications.

SCIM helps automate:

- Account creation
- Account updates
- Account deactivation

This reduces manual administrative effort and improves consistency.

---

## Why is Provisioning Important?

Provisioning helps organizations:

- Reduce manual account management
- Improve security
- Support compliance requirements
- Enable efficient user lifecycle management

---

## How does this project relate to IAM?

This project demonstrates several key IAM domains:

- Enterprise Application Management
- Authentication
- Authorization
- Single Sign-On
- Identity Federation
- User Lifecycle Management
- Access Governance

These are common responsibilities for IAM Administrators, IAM Analysts, and Identity Engineers.

---

## Interview Summary Answer

"I integrated GitHub Enterprise Cloud as an Enterprise Application in Microsoft Entra ID, assigned access through security groups, reviewed SAML-based Single Sign-On configuration, explored federation concepts, and examined provisioning workflows. The project demonstrated enterprise application management, centralized authentication, and identity lifecycle management practices commonly used in IAM environments."