# Project 2 - Enterprise SSO & Application Provisioning Using Microsoft Entra ID

## Overview

This project demonstrates enterprise application integration and group-based access management using Microsoft Entra ID while exploring Single Sign-On (SSO), SAML federation, and automated provisioning concepts.

The project simulates a real-world enterprise identity environment and showcases practical Identity and Access Management (IAM) skills commonly required for IAM Administrator, IAM Analyst, Identity Engineer, and Cybersecurity roles.

---

## Business Scenario

Contoso Corporation required a centralized authentication solution for enterprise applications. The goal was to simplify user access while maintaining security and governance standards.

The organization wanted to:

- Centralize application authentication
- Reduce password sprawl
- Implement Single Sign-On (SSO)
- Manage application access through security groups
- Prepare for automated user provisioning
- Improve user lifecycle management

---

## Project Objectives

- Integrate an enterprise application with Microsoft Entra ID
- Implement group-based application access management
- Review and manage Single Sign-On (SSO)
- Explore SAML federation concepts
- Demonstrate enterprise application governance
- Review provisioning workflows
- Strengthen identity lifecycle management practices

---

## Technologies Used

- Microsoft Entra ID
- Enterprise Applications
- GitHub Enterprise Cloud
- Single Sign-On (SSO)
- Security Assertion Markup Language (SAML)
- Security Groups
- Provisioning
- Identity Federation

---

## Architecture Diagram

![Enterprise SSO Architecture](./Architecture/Enterprise-SSO-Architecture.png)

### Architecture Components

- Users
- Microsoft Entra ID
- Security Groups
- GitHub Enterprise Cloud
- SAML SSO
- Provisioning

---

## Enterprise Application Integration

GitHub Enterprise Cloud - Organization was added as an Enterprise Application within Microsoft Entra ID to demonstrate centralized identity and application access management.

Key capabilities reviewed:

- Enterprise Application Management
- Single Sign-On (SSO)
- User and Group Assignment
- SAML Federation
- Provisioning

---

## Group-Based Application Access

Application access was managed through Microsoft Entra security groups.

Assigned Group:

- IT-Team

Security group assignments were used instead of direct user assignments to simplify administration and support scalable authorization management.

Benefits include:

- Centralized access management
- Simplified user onboarding and offboarding
- Consistent authorization practices
- Reduced administrative effort

---

## Single Sign-On (SSO)

Single Sign-On capabilities were reviewed through Microsoft Entra ID, including available authentication methods and SAML federation configuration requirements.

Available sign-on methods included:

- SAML
- Linked Sign-On

SAML was selected as the preferred federation option because it is a widely adopted industry standard for enterprise application authentication.

---

## SAML Federation

The SAML configuration settings were reviewed to demonstrate key federation concepts, including:

- Entity ID
- Reply URL (ACS)
- Sign-On URL
- Claims Mapping
- Token Signing Certificates
- Federation Metadata

When properly configured and validated, these SAML components establish trust between Microsoft Entra ID and enterprise applications to support centralized authentication.

---

## Application Provisioning

Application provisioning capabilities were reviewed to demonstrate identity lifecycle management concepts.

Provisioning workflows included:

- Application Connectivity
- Attribute Mapping
- Scoping Filters
- Property Configuration
- Provisioning Testing

These features support automated account creation, updates, and deprovisioning across integrated applications.

---

## Security Benefits

A fully configured and validated enterprise SSO and provisioning solution could provide the following benefits:

- Centralized authentication
- Improved application access governance
- Reduced password fatigue
- Stronger security controls
- Simplified user experience
- Enhanced identity lifecycle management

---

## Project Outcomes

Successfully configured an enterprise application and group-based access assignments in Microsoft Entra ID while reviewing SAML Single Sign-On and provisioning capabilities.

Key outcomes include:

- Integrated an enterprise application into Microsoft Entra ID
- Implemented group-based application assignments
- Explored SAML federation architecture
- Reviewed provisioning workflows
- Reviewed identity lifecycle management concepts through application provisioning capabilities
- Demonstrated centralized application access administration using security group assignments

---

## Screenshots

### Enterprise Application

![Enterprise Application](./Screenshots/01-Enterprise-Application.png)

### Group Assignments

![Group Assignments](./Screenshots/02-Group-Assignments.png)

### SSO Configuration

![SSO Configuration](./Screenshots/03-SAML-Configuration.png)

### SAML Settings

![SAML Settings](./Screenshots/04-SAML-Settings.png)

### Provisioning Overview

![Provisioning Overview](./Screenshots/05-Provisioning-Overview.png)

---

## Skills Demonstrated

- Microsoft Entra ID Administration
- Identity and Access Management (IAM)
- Enterprise Application Management
- Single Sign-On (SSO)
- SAML Federation
- Identity Federation
- Group-Based Access Control (GBAC)
- Access Governance
- User Lifecycle Management
- Application Provisioning

---

## Key IAM Concepts Demonstrated

- Authentication
- Authorization
- Identity Federation
- Single Sign-On
- Lifecycle Management
- Access Governance
- Least Privilege
- Group-Based Access Control
- Enterprise Application Integration

---

## Key Project Highlights

### Challenge

Contoso Corporation required centralized access management for enterprise applications while maintaining security and governance controls.

### Solution

Added GitHub Enterprise Cloud - Organization as an enterprise application in Microsoft Entra ID, assigned the IT-Team security group, reviewed SAML-based SSO capabilities, and explored application provisioning workflows.

### Result

Demonstrated centralized enterprise application management through Microsoft Entra ID, including security group assignments, SAML federation concepts, and provisioning capabilities. The lab established a foundation for understanding enterprise SSO and identity lifecycle management without implementing a complete production integration.

---

## Production Considerations

While this project demonstrates enterprise application management and explores Single Sign-On (SSO) and provisioning capabilities using Microsoft Entra ID, a production implementation would require additional configuration, testing, and operational planning.

### 1. Application Integration Assessment

Before integrating an enterprise application, I would verify its compatibility with Microsoft Entra ID and identify the supported authentication methods.

I would also review application licensing, security requirements, and business access needs before selecting the appropriate SSO integration method.

### 2. SAML SSO Configuration and Testing

In a production environment, I would validate the SAML configuration, including the Entity ID, Assertion Consumer Service (ACS) URL, claims mapping, and token-signing certificates.

I would test authentication using a pilot group to confirm that authorized users can successfully access the application.

I would also test unsuccessful authentication scenarios to verify that unauthorized access is appropriately restricted.

### 3. Group-Based Application Access

I would assign application access through approved Microsoft Entra security groups rather than relying on individual user assignments wherever appropriate.

Group membership would be managed according to business responsibilities and least-privilege principles.

Application assignments would also be reviewed periodically to identify unnecessary access.

### 4. Certificate Lifecycle Management

For applications using SAML federation, I would monitor token-signing certificate expiration dates and establish certificate renewal procedures.

Certificate changes would be tested before production deployment to reduce the risk of authentication interruptions.

### 5. Automated User Provisioning

Where supported by the target application, I would configure and validate automated provisioning using SCIM or another supported provisioning method.

Testing would include user account creation, attribute updates, access changes, and deprovisioning.

This would help ensure that application access remains aligned with employee onboarding, role changes, and offboarding.

### 6. Monitoring and Troubleshooting

I would monitor application sign-in activity, provisioning logs, and synchronization errors to identify authentication or account management issues.

Documented troubleshooting procedures would support faster resolution and ongoing service reliability.

### Lab Implementation vs. Production Deployment

In this lab, GitHub Enterprise Cloud - Organization was added as an enterprise application in Microsoft Entra ID, and the IT-Team security group was assigned.

SAML federation settings and application provisioning capabilities were reviewed and explored.

Successful end-to-end SAML authentication and automated user provisioning were not demonstrated.

The additional testing, certificate management, provisioning validation, and operational monitoring described above represent recommended production practices.

---

## Future Enhancements

- SCIM Provisioning
- Automated User Lifecycle Management
- Just-In-Time Provisioning
- Identity Governance Workflows
- Access Reviews
- Application Access Certifications

---

## Project Focus

Microsoft Entra ID | Enterprise Applications | Single Sign-On (SSO) | SAML Federation | Provisioning | Identity Governance | IAM
