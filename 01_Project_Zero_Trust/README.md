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

Configured in Report-Only mode to evaluate a proposed Multi-Factor Authentication requirement for users accessing cloud resources.

Policy settings:

- Users: All Users
- Applications: All Resources
- Grant Control: Require MFA
- Policy State: Report-Only

---

### CA-Protect-Cloud-Admins

Configured in Report-Only mode to evaluate an additional MFA requirement for members of the Cloud-Admins security group.

Policy settings:

- Users: Cloud-Admins Group
- Applications: All Resources
- Grant Control: Require MFA
- Policy State: Report-Only

---

## Security Benefits

The proposed Zero Trust security controls are designed to provide the following benefits when appropriately validated and enforced:

- Centralized identity security controls
- Stronger user authentication
- Enhanced administrative account protection
- Reduced attack surface
- Alignment with Zero Trust principles
- Improved access governance

---

## Project Outcomes

Successfully configured and documented Zero Trust identity security controls in a simulated Microsoft Entra ID environment, including Conditional Access policies maintained in Report-Only mode.

Key outcomes include:

- Created and managed enterprise identities
- Established Group-Based Access Control (GBAC)
- Reviewed modern authentication methods and MFA configuration to support stronger identity verification
- Configured Conditional Access policies
- Configured a Report-Only Conditional Access policy designed to strengthen privileged administrator protection
- Documented a Zero Trust identity security approach designed to improve the organization's security posture.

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

## Key Project Highlights

### Challenge

Contoso Corporation required stronger identity protection controls for employees and privileged administrators.

### Solution

Configured and reviewed Microsoft Entra ID security capabilities, including:

- Enterprise user management
- Security groups
- Authentication methods
- Microsoft Authenticator
- Multi-Factor Authentication
- Conditional Access policies

### Result

Established a simulated Zero Trust identity security framework using Microsoft Entra ID, demonstrating enterprise identity management, security group administration, authentication methods, and Conditional Access policy configuration. The policies remained in Report-Only mode to support evaluation before enforcement.

---

## Production Considerations

While this project demonstrates the configuration of Zero Trust identity security controls in a simulated Microsoft Entra ID environment, implementing these controls in production would require additional planning, validation, and ongoing monitoring.

### 1. Pilot Testing

Before enforcing Conditional Access policies across an organization, I would begin with a small pilot group representing different departments and access requirements.

This would help identify potential authentication issues, application compatibility concerns, and unexpected access restrictions before expanding the policies to additional users.

### 2. Conditional Access Validation

The Conditional Access policies configured in this lab were maintained in Report-Only mode.

In a production environment, I would review Conditional Access evaluation results and sign-in logs to verify that policies apply to the intended users and applications.

After successful validation, I would gradually enable the appropriate policies while monitoring their impact on user authentication.

### 3. Multi-Factor Authentication (MFA) Enforcement

Before enforcing MFA requirements, I would verify that users have registered appropriate authentication methods, such as Microsoft Authenticator.

I would also communicate the authentication requirements to employees and provide support during registration.

MFA enforcement would be introduced gradually to minimize disruption while strengthening identity security.

### 4. Emergency Administrator Access

I would establish dedicated emergency access accounts to reduce the risk of administrative lockout if Conditional Access policies or authentication services become unavailable.

These accounts would be securely protected, appropriately excluded from policies that could cause lockout, and monitored for unexpected activity.

### 5. Security Monitoring and Continuous Improvement

I would regularly review sign-in logs, authentication activity, and Conditional Access results to identify unusual behavior or configuration issues.

Policies and authentication requirements would be periodically reviewed and adjusted to maintain an effective Zero Trust security posture.

### Lab Implementation vs. Production Deployment

In this lab, enterprise test users and security groups were created, authentication methods were reviewed, and Conditional Access policies were configured.

The Conditional Access policies remained in Report-Only mode and were not actively enforced.

Pilot deployment, organization-wide MFA enforcement, emergency access procedures, and continuous operational monitoring are recommended production practices rather than completed lab implementations.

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
