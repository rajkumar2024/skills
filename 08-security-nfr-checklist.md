# Skill: Security and Non-Functional Requirements Checklist

## Purpose
Add security and NFR considerations to stories where relevant.

## Use When
- Authentication
- Authorization
- SSO
- Identity provider
- API integration
- Customer data
- Personal data
- Payments
- Audit
- Admin functions
- External integrations

## Checklist
- Authentication method
- Authorization / role checks
- Least privilege
- Session timeout
- Audit logging
- Error message safety
- Secrets management
- Certificate/key handling
- Data encryption in transit
- Data encryption at rest where relevant
- Monitoring and alerting
- Availability and failover expectations
- Performance expectations
- Compliance constraints

## Rules
- Never ask user to paste secrets, PATs, passwords, client secrets, or private keys in chat.
- Mention secrets only as secure references such as KeyVault path or secret name, not values.
