# BlackBoxMCP

BlackBoxMCP provides structured action records, policy
verification records, audit trails, and recovery metadata
for AI agents through the Model Context Protocol (MCP).

## Service Endpoint

https://mcp.blackboxmcp.com/mcp

## Supported MCP Tools

- `log_intent` — Record an intended agent action.
- `verify_policy` — Record a policy verification decision.
- `record_rollback_snapshot` — Record recovery metadata.
- `record_outcome` — Record an action outcome.
- `get_audit_trail` — Retrieve authorized action records.

BlackBoxMCP does not execute rollbacks, access customer
systems directly, or independently enforce customer policies.

## Monthly Subscription Plans

| Plan | Monthly Price (USD) | Monthly Actions | Retention |
|---|---:|---:|---:|
| Tier 1 | $12.99 | 5,000 | 30 days |
| Tier 2 | $24.99 | 25,000 | 60 days |
| Tier 3 | $49.99 | 100,000 | 90 days |

Each subscription supports up to five agents per account.
Action allowances are shared across the account.

There are no unlimited usage plans or automatic overage
charges.

## Security

- HTTPS-encrypted service connections.
- Authenticated MCP access.
- Hashed agent credentials.
- Restricted database permissions.
- Account-isolated action records.
- Retention-limited audit records.

## Customer Support

Email: hello@blackboxmcp.com

## Customer Policies

- [Terms of Service](TERMS.md)
- [Privacy Policy](PRIVACY.md)

## Availability

BlackBoxMCP is currently undergoing pre-launch verification.
Customer subscriptions are not yet available for purchase.
