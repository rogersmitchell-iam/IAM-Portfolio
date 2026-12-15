# Project 1 - Zero Trust & Conditional Access Using Microsoft Entra ID

## Overview

This project demonstrates the implementation of Zero Trust identity security controls using Microsoft Entra ID. The solution focuses on protecting user identities through Multi-Factor Authentication (MFA), Authentication Methods Management, Security Groups, and Conditional Access Policies.

The project simulates a real-world enterprise environment and showcases practical Identity and Access Management (IAM) skills commonly required for IAM Administrator, IAM Analyst, Identity Engineer, and Cybersecurity roles.

---

## Business Scenario

Contoso Corporation required a modern identity security solution to protect employee access to cloud resources while supporting remote work.

The organization wanted to:

- Strengthen user authentication
- Reduce the risk of account compromise
- Protect privileged administrator accounts
- Implement Zero Trust security principles
- Standardize identity security across all users

---

## Project Objectives

- Create and manage enterprise identities
- Implement Group-Based Access Control (GBAC)
- Review and manage authentication methods
- Configure Multi-Factor Authentication (MFA)
- Create Conditional Access policies
- Protect administrators with enhanced security controls
- Demonstrate Zero Trust identity security principles

---

## Technologies Used

- Microsoft Entra ID
- Conditional Access
- Microsoft Authenticator
- Multi-Factor Authentication (MFA)
- Security Groups
- Zero Trust Security Framework

---

## Architecture Diagram

![Zero Trust Architecture](./Architecture/Zero-Trust-Architecture.png)

### Architecture Components

- Users
- Microsoft Entra ID
- Authentication Methods
- MFA & Microsoft Authenticator
- Conditional Access
- Cloud Admins Protection
- Cloud Applications

---

## User Management

Created enterprise user identities representing multiple business departments:

| User | Department |
|--------|----------|
| John Doe | Human Resources |
| Mary Smith | Finance |
| Alice Lee | Operations |
| HR Manager | Human Resources |
| Finance User | Finance |
| IT Admin | Information Technology |

This user structure was designed to simulate a realistic enterprise environment and support future access management scenarios.

---

## Group-Based Access Control

The following security groups were created:

- All-Employees
- HR-Team
- Finance-Team
- IT-Team
- Cloud-Admins

Security groups were used to organize users based on business responsibilities and support scalable authorization management.

---

## Authentication Methods

Authentication methods were reviewed and managed through Microsoft Entra ID.

Configured and reviewed methods included:

- Microsoft Authenticator
- Passkeys (FIDO2)
- Email One-Time Passcode (OTP)
- SMS Authentication
- Temporary Access Pass
- Software OATH Tokens

Microsoft Authenticator was selected as the preferred authentication method for Multi-Factor Authentication.

---

## Multi-Factor Authentication (MFA)

MFA was incorporated as a foundational Zero Trust security control to strengthen user authentication and reduce the likelihood of unauthorized access.

Benefits include:

- Enhanced identity verification
- Protection against password-based attacks
- Reduced account takeover risk
- Improved security posture

---

## Conditional Access Policies

### CA-Require-MFA-AllUsers

Configured to require Multi-Factor Authentication for all users accessing cloud resources.

Policy settings:

- Users: All Users
- Applications: All Resources
- Grant Control: Require MFA
- Policy State: Report-Only

---

### CA-Protect-Cloud-Admins

Configured to provide additional protection for privileged administrative users.

Policy settings:

- Users: Cloud-Admins Group
- Applications: All Resources
- Grant Control: Require MFA
- Policy State: Report-Only

---

## Security Benefits

The implementation provides:

- Centralized identity security controls
- Stronger user authentication
- Enhanced administrative account protection
- Reduced attack surface
- Alignment with Zero Trust principles
- Improved access governance

---

## Project Outcomes

Successfully implemented Zero Trust identity security controls using Microsoft Entra ID.

Key outcomes include:

- Created and managed enterprise identities
- Established Group-Based Access Control (GBAC)
- Implemented modern authentication methods
- Strengthened authentication using MFA
- Configured Conditional Access policies
- Protected privileged administrator accounts
- Improved overall identity security posture

---

## Screenshots

### User Management

![Users](./Screenshots/01-Users-List.png)

### Security Groups

![Groups](./Screenshots/02-Groups-List.png)

### Authentication Methods

![Authentication Methods](./Screenshots/03-Authentication-Methods.png)

### Microsoft Authenticator

![Authenticator](./Screenshots/04-Microsoft-Authenticator.png)

### MFA Overview

![MFA](./Screenshots/05-MFA-Overview.png)

### Conditional Access - Require MFA for All Users

![CA All Users](./Screenshots/06-CA-Require-MFA-AllUsers.png)

### Conditional Access - Cloud Admins Protection

![CA Admin Protection](./Screenshots/07-CA-Protect-Cloud-Admins.png)

### Conditional Access Policies

![CA Policies](./Screenshots/08-Conditional-Access-Policies.png)

---

## Skills Demonstrated

- Microsoft Entra ID Administration
- Identity and Access Management (IAM)
- Zero Trust Security
- Conditional Access
- Multi-Factor Authentication (MFA)
- Authentication Methods Management
- Group-Based Access Control (GBAC)
- Security Group Administration
- Administrative Account Protection
- Identity Governance Fundamentals

---

## Key IAM Concepts Demonstrated

- Authentication
- Authorization
- Least Privilege
- Defense in Depth
- Zero Trust
- Role-Based Administration
- Identity Security
- Cloud Security

---

## Interview Talking Points

### Challenge

Contoso Corporation required stronger identity protection controls for employees and privileged administrators.

### Solution

Implemented Microsoft Entra ID security controls including:

- Enterprise user management
- Security groups
- Authentication methods
- Microsoft Authenticator
- Multi-Factor Authentication
- Conditional Access policies

### Result

Established a Zero Trust identity security model that strengthened access controls, improved identity protection, and reduced the risk of unauthorized access.

---

## Future Enhancements

- Identity Protection
- Privileged Identity Management (PIM)
- Access Reviews
- Identity Governance
- Lifecycle Management
- Risk-Based Conditional Access

---

## Project Focus

Microsoft Entra ID | Identity and Access Management (IAM) | Zero Trust | Conditional Access | Multi-Factor Authentication | Cloud Security