# Security policy

## Reporting a vulnerability

Do not report security vulnerabilities in public issues. Contact the repository maintainer privately through the GitHub security advisory feature or the contact method listed on the maintainer's profile.

## Security boundaries in this reference implementation

- OIDC/JWKS validation is required for API and MCP requests; missing identity configuration fails closed.
- RAG retrieval filters by tenant and document principal grants in the database query.
- The MCP surface exposes read-only capabilities. No write tool is enabled in the starter.
- Model prompts, retrieved content, bearer tokens, and API keys are excluded from application telemetry.
- Deployment guides assume private service networking, managed secrets, workload identities, and least-privilege roles.

This repository is a reference implementation, not a security certification. Review the threat model, identity-provider configuration, dependency policy, network controls, data-retention rules, and deployment hardening for your environment before production use.
