# Project 1 Interview Guide

## Tell me about a project where you implemented identity security controls.

### Situation

A fictional enterprise, Contoso Corporation, required stronger identity protection controls for employees and administrators using Microsoft Entra ID.

### Task

The objective was to implement Zero Trust controls that reduced the risk of unauthorized access while improving authentication security.

### Actions

- Created enterprise users and departments
- Implemented Security Groups
- Configured Authentication Methods
- Enabled Microsoft Authenticator
- Implemented MFA controls
- Created Conditional Access policies
- Protected privileged administrator accounts through dedicated security policies

### Result

Successfully established a Zero Trust identity model that improved authentication security, strengthened access controls, and provided an enterprise-ready IAM environment.

---

## Why did you use Security Groups?

Security Groups provide centralized authorization management. Instead of assigning permissions directly to users, access can be managed through group membership, improving scalability and reducing administrative complexity.

---

## Why did you use Conditional Access?

Conditional Access provides policy-driven security controls that enforce authentication requirements such as MFA before granting access to cloud resources.

---

## Why did you deploy policies in Report-Only mode?

Report-Only mode allows organizations to evaluate policy impact before enforcing controls, reducing the risk of disrupting user access.

---

## Why is MFA important?

MFA strengthens identity verification by requiring multiple authentication factors, significantly reducing the risk of compromised credentials being used to access resources.