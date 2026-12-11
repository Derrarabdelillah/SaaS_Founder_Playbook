# Product Definition, Engineering and Operations

## Product brief
Connect one target customer and validated problem to a measurable outcome. Include current and desired workflow, user roles, constraints, scope, non-goals, acceptance criteria, pilot metric, assumptions and risks.

## MVP boundaries
- Build the smallest end-to-end workflow that delivers the promised outcome.
- Prefer manual operations over premature automation during validation.
- Do not copy competitor feature lists.
- Do not include features without a user, problem, evidence and acceptance criterion.
- Include reliability, privacy, accessibility and security requirements.
- Plan data migration, export and deletion where appropriate.

## Engineering decisions
Choose architecture and tools after requirements are understood. Evaluate team capability, integration limits, data sensitivity, hosting region, availability, observability, vendor lock-in, backups and total cost.

For multi-customer SaaS, assess tenant isolation, authorization boundaries, auditability, data export and deletion. Test failure modes, not only happy paths.

## Release readiness
- Critical workflows and edge cases tested.
- Authentication, authorization and tenant boundaries reviewed.
- Secrets and sensitive data handled safely.
- Backups and restore procedure tested.
- Monitoring and error reporting available.
- Privacy notice, terms and support route ready where applicable.
- Rollback and incident ownership defined.
- Onboarding and data migration rehearsed.
- Pilot success metric instrumented.

Each product change should state the customer problem, expected behavior change, metric, observation window and decision rule.
