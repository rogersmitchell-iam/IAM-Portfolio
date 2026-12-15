# Project 2 - Enterprise SSO & Application Provisioning Using Microsoft Entra ID

## Overview

This project demonstrates the implementation of Enterprise Single Sign-On (SSO) and application access management using Microsoft Entra ID. The solution focuses on integrating an enterprise application, managing access through security groups, reviewing SAML-based authentication, and exploring automated user provisioning concepts.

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

Single Sign-On was reviewed and configured through Microsoft Entra ID.

Available sign-on methods included:

- SAML
- Linked Sign-On

SAML was selected as the preferred federation option because it is a widely adopted industry standard for enterprise application authentication.

---

## SAML Federation

The SAML configuration demonstrated key federation concepts including:

- Entity ID
- Reply URL (ACS)
- Sign-On URL
- Claims Mapping
- Token Signing Certificates
- Federation Metadata

These components establish trust between Microsoft Entra ID and enterprise applications while supporting centralized authentication.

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

The implementation provides:

- Centralized authentication
- Improved application access governance
- Reduced password fatigue
- Stronger security controls
- Simplified user experience
- Enhanced identity lifecycle management

---

## Project Outcomes

Successfully implemented Enterprise Application Management and reviewed Single Sign-On capabilities using Microsoft Entra ID.

Key outcomes include:

- Integrated an enterprise application into Microsoft Entra ID
- Implemented group-based application assignments
- Explored SAML federation architecture
- Reviewed provisioning workflows
- Demonstrated identity lifecycle management concepts
- Improved access governance through centralized identity controls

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

## Interview Talking Points

### Challenge

Contoso Corporation required centralized access management for enterprise applications while maintaining security and governance controls.

### Solution

Implemented an Enterprise Application within Microsoft Entra ID, assigned access through security groups, reviewed SAML-based Single Sign-On capabilities, and explored provisioning workflows.

### Result

Established a centralized identity solution that simplified application access management, improved user experience, and strengthened governance controls.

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