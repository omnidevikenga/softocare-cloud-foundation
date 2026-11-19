# Security Baseline

- Root account uses MFA.
- Daily administration uses IAM Identity Center.
- No root credentials in code or scripts.
- No long-lived access keys unless there is a documented reason.
- Least privilege is the target for application permissions.
- Encryption is required for stored data and backups.
- Secrets must be stored in a secrets manager, not in Git.
- Access must be auditable.
- Development uses synthetic data only.
- Real care or health data must not be uploaded to development resources.
- Human review is required before AI-generated care records are approved.
