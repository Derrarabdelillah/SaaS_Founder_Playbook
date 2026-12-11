# 11 | Technology and Delivery

## Purpose

Choose a reliable and maintainable way to deliver the product without allowing technology choices to replace customer validation.

## Start with constraints

Document:
- Core product requirements and critical workflows.
- Data sensitivity and regulatory obligations.
- Expected usage and performance needs.
- Integration dependencies.
- Team skills and maintenance capacity.
- Availability, recovery and support expectations.
- Budget and hosting constraints.

## Architecture principles

- Prefer the simplest architecture that meets demonstrated requirements.
- Minimize unnecessary services and operational dependencies.
- Define ownership of data, backups and recovery.
- Use secure authentication and least-privilege authorization.
- Protect secrets and customer data.
- Log important events without exposing sensitive information.
- Test critical workflows, permissions and failure paths.
- Plan migrations and rollback before risky changes.

## Delivery checklist

- [ ] Environments and configuration are separated.
- [ ] Secrets are not committed to source control.
- [ ] Authentication and authorization are tested.
- [ ] Input validation and output encoding are applied.
- [ ] Backups and restore procedures are verified.
- [ ] Monitoring and error reporting are enabled.
- [ ] Dependency and security updates have an owner.
- [ ] Deployment and rollback steps are documented.
- [ ] Support and incident response are defined.

## Exit criteria

The product can be deployed, monitored, maintained and recovered by the team. Document trade-offs and revisit them when real usage or risk changes.
