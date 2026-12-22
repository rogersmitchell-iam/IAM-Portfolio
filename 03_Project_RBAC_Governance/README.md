# Project 3 - RBAC, PIM & Identity Governance Using Microsoft Entra ID

## Overview

This project explores Role-Based Access Control (RBAC), Privileged Identity Management (PIM), and Identity Governance capabilities using Microsoft Entra ID. The solution focuses on administrative roles, least-privilege principles, privileged access management, access reviews, and governance concepts.

The project simulates a real-world enterprise identity environment and showcases practical Identity and Access Management (IAM) skills commonly required for IAM Administrator, IAM Analyst, Identity Engineer, and Cybersecurity roles.

---

## Business Scenario

Contoso Corporation required stronger controls around privileged access and administrative permissions. The organization needed to ensure that users received only the permissions necessary to perform their job responsibilities while maintaining governance and compliance standards.

The organization wanted to:

- Implement Role-Based Access Control (RBAC)
- Follow least-privilege access principles
- Strengthen administrative access management
- Improve privileged account security
- Implement governance controls
- Review and validate privileged access regularly

---

## Project Objectives

- Review Microsoft Entra administrative roles
- Demonstrate Role-Based Access Control (RBAC)
- Apply least-privilege access principles
- Review privileged administrative permissions
- Explore Privileged Identity Management (PIM)
- Review Access Reviews functionality
- Demonstrate Identity Governance concepts

---

## Technologies Used

- Microsoft Entra ID
- Role-Based Access Control (RBAC)
- Administrative Roles
- Privileged Identity Management (PIM)
- Identity Governance
- Access Reviews
- Least Privilege
- Administrative Role Management

---

## Architecture Diagram

![RBAC Governance Architecture](./Architecture/RBAC-Governance-Architecture.png)

### Architecture Components

- Users
- Microsoft Entra ID
- Role-Based Access Control (RBAC)
- Administrative Roles (Least Privilege)
- Privileged Identity Management (PIM)
- Access Reviews
- Identity Governance

---

## Role-Based Access Control (RBAC)

Microsoft Entra ID administrative roles were reviewed to understand how permissions can be delegated according to business responsibilities.

RBAC allows organizations to:

- Assign permissions based on job functions
- Reduce excessive privileges
- Simplify administration
- Improve security and compliance

---

## Administrative Roles

Built-in administrative roles were reviewed to demonstrate how delegated administration and least-privilege access management can be implemented in Microsoft Entra ID.

Examples include:

- Application Administrator
- Global Administrator
- Security Administrator
- User Administrator

Administrative roles help organizations avoid granting excessive permissions to users and administrators.

---

## Application Administrator Role

The Application Administrator role was reviewed as an example of delegated administration.

Capabilities include:

- Managing enterprise applications
- Managing application registrations
- Managing application policies
- Configuring authentication settings

This role demonstrates how administrative responsibilities can be delegated without granting Global Administrator access.

---

## Privileged Identity Management (PIM)

Privileged Identity Management (PIM) was reviewed to demonstrate governance and privileged access management concepts.

Key PIM capabilities include:

- Just-In-Time (JIT) Access
- Role Activation
- Privileged Role Discovery
- Privileged Access Monitoring
- Temporary Administrative Access

PIM helps reduce standing privileges and supports least-privilege access models.

---

## Access Reviews

Access Reviews were reviewed as part of Microsoft Entra Identity Governance capabilities.

Access Reviews help organizations:

- Validate user access
- Review role assignments
- Enforce least privilege
- Improve compliance
- Reduce access sprawl

Periodic access reviews help ensure that users retain only the permissions necessary for their responsibilities.

---

## Identity Governance

Identity Governance capabilities were reviewed to demonstrate access lifecycle management and governance controls.

Visible governance features included:

- Access Reviews
- Entitlement Management
- Lifecycle Workflows
- Access Packages

These capabilities support secure and compliant identity management practices.

---

## Security Benefits

When appropriately implemented and maintained in production, these IAM and governance controls can provide the following benefits:

- Least-privilege access enforcement
- Reduced privileged access risk
- Improved administrative security
- Enhanced governance controls
- Better access visibility
- Stronger compliance alignment

---

## Project Outcomes

Successfully reviewed Microsoft Entra administrative roles, RBAC concepts, Privileged Identity Management (PIM), and Identity Governance capabilities in a simulated enterprise environment.

Key outcomes include:

- Reviewed Microsoft Entra administrative roles and their associated permissions.
- Demonstrated least-privilege concepts
- Reviewed privileged role management workflows
- Explored Just-In-Time access concepts
- Reviewed Access Reviews governance controls
- Strengthened understanding of privileged access management

---

## Screenshots

### Roles and Administrators

![Roles and Administrators](./Screenshots/01-Roles-and-Administrators.png)

### Application Administrator Role

![Application Administrator Role](./Screenshots/02-Application-Administrator-Role.png)

### Role Permissions

![Role Permissions](./Screenshots/03-Role-Permissions.png)

### Privileged Identity Management (PIM)

![PIM Overview](./Screenshots/04-PIM-Overview.png)

### Access Reviews

![Access Reviews](./Screenshots/05-Access-Reviews.png)

---

## Skills Demonstrated

- Microsoft Entra ID Administration
- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC)
- Administrative Role Management
- Least Privilege
- Privileged Identity Management (PIM)
- Identity Governance
- Access Reviews
- Privileged Access Management
- Governance and Compliance

---

## Key IAM Concepts Demonstrated

- Authentication
- Authorization
- Role-Based Access Control
- Least Privilege
- Privileged Access Management
- Identity Governance
- Access Reviews
- Administrative Security
- Governance Controls

---

## Key Project Highlights

### Challenge

Contoso Corporation required stronger controls around administrative permissions and privileged access while maintaining governance and compliance requirements.

### Solution

Reviewed Microsoft Entra RBAC and delegated administration concepts, explored Privileged Identity Management (PIM), and examined Identity Governance capabilities, including Access Reviews.

### Result

Demonstrated an understanding of administrative role management, least-privilege principles, privileged access workflows, and identity governance concepts through Microsoft Entra ID. The project provides a foundation for implementing and validating these controls in a production environment.

---

## Production Considerations

While this project explores Role-Based Access Control (RBAC), Privileged Identity Management (PIM), and Identity Governance capabilities using Microsoft Entra ID, implementing these controls in a production environment would require additional planning, validation, and ongoing governance processes.

### 1. Least-Privilege Role Assignments

In a production environment, I would assign administrative permissions based on business responsibilities and the principle of least privilege.

Rather than granting Global Administrator access unnecessarily, I would select the most appropriate built-in administrative roles for each job function.

I would also validate role permissions to ensure administrators can perform authorized tasks without receiving excessive privileges.

### 2. Privileged Access Management

I would establish processes for requesting, approving, and monitoring privileged administrative access.

Privileged responsibilities would be separated from standard user activities where appropriate to reduce unnecessary exposure.

Administrative permissions would also be reviewed regularly to identify excessive or outdated access.

### 3. Privileged Identity Management (PIM) Activation

Where supported by licensing and organizational requirements, I would configure eligible role assignments through Microsoft Entra Privileged Identity Management.

Privileged roles would be activated only when required, with appropriate controls such as Multi-Factor Authentication, justification, approval, and time-limited access.

I would also verify that privileged access expires according to the configured activation settings.

### 4. Periodic Access Reviews

I would establish scheduled Access Reviews to verify that users and administrators continue to require their assigned permissions.

Reviewers would evaluate access based on current job responsibilities and business requirements.

Unnecessary permissions would be removed, and review decisions would be documented to support governance and audit requirements.

### 5. Identity Lifecycle Management

I would integrate access management with employee onboarding, transfers, and offboarding processes.

New employees would receive access appropriate to their roles, while employees changing positions would have their permissions reassessed.

Access would be removed promptly when employees leave the organization.

### 6. Monitoring and Auditing

I would monitor administrative role assignments, privileged access activation, and governance activities.

Audit logs and access review results would be periodically evaluated to identify unauthorized changes, excessive privileges, and compliance concerns.

### Lab Implementation vs. Production Deployment

In this lab, Microsoft Entra administrative roles, RBAC concepts, PIM capabilities, Access Reviews, and Identity Governance features were reviewed and explored.

The project did not demonstrate completed PIM role activation, automated governance workflows, or a completed Access Review.

The production considerations described above represent recommended implementation and operational practices rather than controls already deployed in the lab.

---

## Future Enhancements

- PIM Role Activation Workflows
- Entitlement Management
- Access Packages
- Lifecycle Workflows
- Administrative Units
- Separation of Duties Controls

---

## Project Focus

Microsoft Entra ID | RBAC | Least Privilege | Administrative Roles | Privileged Identity Management (PIM) | Identity Governance | Access Reviews | IAM
