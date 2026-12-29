# Part 5: Agentic-Level Security Architecture via MCP

## 1. Design Goals

The architecture should ensure that every agent action is:

- Performed by a verified identity.
- Authorized for a specific user, agent, tool, resource, and action.
- Limited to the minimum required data and permissions.
- Reviewed or approved when the action has high impact.
- Logged from request through external-system result.
- Detectable and stoppable when behavior becomes suspicious.

An AI agent must not be trusted only because a language model requested an action.

---

## 2. Security Architecture

```text
                Identity Provider
             User / Agent / Server Identities
                        |
                        v
User --> AI Agent --> MCP Client --> MCP Gateway/Policy Engine
                                     |
                                     v
                            Authenticated MCP Server
                                     |
                     +---------------+---------------+
                     |                               |
                     v                               v
                 Tool Registry                   Resource Registry
                     |                               |
                     v                               v
          Approved MCP Tools and Actions       Approved Data Sources
                     |                               |
                     +---------------+---------------+
                                     |
                                     v
                        Database / API / SaaS / Files
                                     |
                                     v
                         Validation and Response Filter
                                     |
                                     v
                           SIEM / Audit / SOAR
```

The MCP gateway or policy engine is a central enforcement point. MCP servers and external systems must also enforce authorization independently.

---

## 3. Identity

### User Authentication

- Authenticate users with enterprise SSO and MFA.
- Bind sessions to the user identity and managed device.
- Use short-lived tokens instead of shared credentials.
- Reauthenticate or require step-up authentication for sensitive actions.
- Revoke sessions when the user leaves or the account is compromised.

### AI Agent Identification

Each agent should have a unique, non-human service identity.

For example:

```text
User: kaushik@organization.example
Agent: coding-assistant-prod
Session: session-2026-001
MCP server: github-mcp-prod
Tool: create_issue
```

Every request should include:

- The user identity.
- The agent identity.
- The session or task identifier.
- The selected MCP server.
- The selected tool or resource.
- A trace or correlation identifier.

The agent identity must not inherit every permission of the invoking user.

### MCP Server Authentication

- Authenticate every MCP server before a client can connect.
- Use mutual TLS or signed, short-lived credentials.
- Allow only server identities from an approved registry.
- Verify server signatures and package provenance.
- Use separate identities for development and production servers.
- Rotate server credentials and revoke compromised servers immediately.

MCP servers should authenticate API calls using their own restricted service identity rather than reusing a user's password or API key.

---

## 4. Authorization

### Tool Authorization

Each tool should have an authorization policy containing:

- Allowed agent identities.
- Allowed users or roles.
- Allowed operations.
- Allowed resources or tenants.
- Maximum data volume.
- Required approval level.
- Time and environment restrictions.

Example policy:

```json
{
  "agent": "finance-assistant",
  "tool": "create_payment",
  "actions": ["submit"],
  "approval": "human",
  "amount_limit": 1000,
  "allowed_accounts": ["account-123"],
  "environment": "production"
}
```

Authorization must be enforced by the MCP server and external system. Client-side checks are insufficient.

### Data Authorization

Data access should be limited by:

- Row-level access.
- Column or field-level access.
- Tenant or organization.
- Resource owner.
- Data classification.
- Agent and user permissions.
- Time and purpose.

The agent should receive only the fields and records needed for the task.

### Approval Requirements

Actions can be classified by impact:

| Risk     | Example                                                | Approval                              |
| -------- | ------------------------------------------------------ | ------------------------------------- |
| Low      | Search, summarize, read public content                 | No approval                           |
| Medium   | Create a ticket, update a draft, export limited data   | Optional policy or user confirmation  |
| High     | Delete data, make payments, change privileged roles    | Explicit human approval               |
| Critical | Disable security controls or production infrastructure | Named approver and emergency workflow |

Human approval must be bound to the exact proposed action, parameters, identity, and session. A general approval must not authorize a later different action.

### Granting and Revoking Permissions

Permissions should be:

- Granted through a policy or identity workflow.
- Scoped to the minimum required tool and data.
- Time limited where possible.
- Reviewed periodically.
- Revoked automatically when the task ends.
- Revoked immediately when the agent, MCP server, user, or tool is compromised.

If a policy or MCP server is changed, active sessions should be revalidated before the next sensitive tool call.

---

## 5. Tool Security

### Tool Verification

Before an MCP tool is enabled:

1. Confirm the MCP server is from an approved registry.
2. Verify package signatures or build provenance.
3. Scan dependencies and source code.
4. Review tool descriptions and input schemas.
5. Test for injection, authorization bypass, SSRF, secrets, and data exposure.
6. Sandbox the tool.
7. Restrict network and filesystem access.
8. Obtain security and owner approval.

### Tool Trust Model

A tool is trustworthy only if the organization can verify:

- Who published it.
- What it is permitted to access.
- What network destinations it can reach.
- Which external identities it uses.
- Whether its behavior is reproducible.
- Whether it is actively maintained.
- Whether it returns data safely.
- Whether it has a tested rollback or revocation process.

Unknown or community tools should be isolated and unapproved by default.

### Preventing Unauthorized Tool Execution

The MCP client should block tools that are:

- Not in the approved registry.
- Not authorized for the current agent or user.
- Changed since approval.
- Missing authentication or integrity verification.
- Requesting parameters outside the input schema.
- Performing a high-risk action without approval.

The MCP server must independently revalidate authorization before executing every tool call.

---

## 6. Data Security

### Database Access

- Use one restricted database identity per agent role.
- Use read-only identities for lookup tools.
- Avoid shared administrator credentials.
- Validate SQL or query parameters.
- Allow only predefined queries where practical.
- Apply row-level security and tenant isolation.
- Mask sensitive fields.
- Set query and result-size limits.
- Encrypt database connections and stored credentials.

### Filesystem Access

- Use a dedicated workspace or mount point.
- Restrict tools to approved directories.
- Reject paths containing traversal sequences or symbolic-link escapes.
- Apply read-only mounts where write access is unnecessary.
- Scan uploaded or downloaded files for malicious content.
- Quarantine sensitive exports.

### API and SaaS Access

- Use scoped OAuth permissions.
- Restrict API endpoints and HTTP methods.
- Validate schemas and response values.
- Apply rate limits and quota controls.
- Prevent SSRF and unapproved external destinations.
- Review third-party SaaS terms and data handling.
- Use short-lived delegated tokens.

### Preventing Sensitive Data Leakage

- Classify sensitive data.
- Apply data-loss prevention to prompts, tool arguments, and responses.
- Minimize context and tool output.
- Redact secrets and personal data.
- Prevent copying sensitive data to unapproved AI or SaaS services.
- Restrict exports and external sharing.
- Avoid logging full sensitive values.

---

## 7. Detection and Monitoring

### Data to Monitor

Monitor:

- Agent and user identities.
- Login and session activity.
- MCP client and server connections.
- Tool discovery and tool changes.
- Tool invocations and parameters.
- Resource access.
- Data volume and sensitivity.
- API destinations.
- Authentication failures.
- Authorization denials.
- Approval requests and decisions.
- External-system changes.
- Output size and unusual transfers.
- Agent loops and repeated retries.

Avoid logging secrets or full sensitive values. Store hashes or references where possible.

### Abnormal Agent Behavior

Abnormal behavior may include:

- An agent requesting tools outside its normal role.
- A read-only agent attempting a write operation.
- Repeated authorization failures.
- Rapid tool calls or high-volume exports.
- Access outside normal locations or working hours.
- Requests for unusually sensitive resources.
- Tool calls that do not match the task description.
- A large number of user or server identities in one session.
- Unexpected network destinations.
- Long-running loops or repeated retries.
- Prompt-injection indicators in resources or tool output.

Detection should use identity, tool, resource, data, behavior, and time context rather than prompts alone.

### Alert Triggers

Generate alerts for:

- Privileged or destructive tool execution.
- Attempts to access another tenant or unauthorized resource.
- Credential use from unexpected locations.
- Repeated denied actions.
- MCP server version or signature changes.
- New or unapproved tools.
- Data exfiltration indicators.
- Agent identity impersonation.
- API or database anomalies.
- Policy bypass attempts.
- Tool or server compromise signals.

---

## 8. Audit Logging

Every sensitive MCP interaction should log:

- Timestamp.
- Trace and session identifiers.
- Human user identity.
- Agent identity and agent version.
- MCP client identity.
- MCP server identity.
- Server and tool version.
- Tool or resource name.
- Requested action.
- Parameters, excluding secrets or with safe redaction.
- Authorization policy and decision.
- Approval identity and approval scope.
- Data resources and fields accessed.
- External-system identity.
- Result status.
- Returned record or data volume.
- Errors or policy denials.
- Quarantined or blocked output.

Logs should be protected from modification and retained under an organization-defined schedule.

Example audit record:

```json
{
  "timestamp": "2026-12-29T10:55:49Z",
  "user": "kaushik@organization.example",
  "agent": "coding-assistant-prod",
  "session": "session-2026-001",
  "mcp_server": "github-mcp-prod",
  "tool": "create_issue",
  "action": "create",
  "parameters": {
    "repository": "example/application",
    "title": "Security review"
  },
  "authorization": "allowed",
  "approval": "not-required",
  "result": "success",
  "trace_id": "trace-12345"
}
```

---

## 9. Response

When an agent attempts a suspicious or dangerous action:

1. Deny the tool call by default.
2. Pause the agent session.
3. Record the complete request and policy decision.
4. Revoke short-lived credentials if compromise is suspected.
5. Quarantine or isolate the agent host or MCP server.
6. Block the agent identity from additional tools.
7. Alert security operations.
8. Preserve relevant logs and evidence.
9. Notify the user or agent owner.
10. Investigate the prompt, tool, resource, and external-system result.
11. Revoke or rotate exposed credentials.
12. Require review before restoring the agent.

### Automated Response by Risk

| Risk Level          | Response                                                                     |
| ------------------- | ---------------------------------------------------------------------------- |
| Low violation       | Warn, log, and retry with restricted parameters                              |
| Medium violation    | Pause session and require user confirmation                                  |
| High violation      | Deny action, isolate agent, and alert security                               |
| Critical compromise | Revoke identity, block server, quarantine tools, and start incident response |

---

## 10. Deployment Controls

Before deployment:

- Use a reviewed allowlist of MCP servers and tools.
- Require security testing for every tool.
- Keep development and production credentials separate.
- Implement a rollback procedure.
- Establish ownership for every tool and server.
- Configure budget and rate limits.
- Test prompts and tool outputs for injection.
- Test denied, approved, and expired authorization scenarios.
- Verify that logs are complete and searchable.

Before granting production access:

- Complete a security review.
- Confirm that least-privilege identities exist.
- Verify monitoring and response integration.
- Document high-risk approval requirements.
- Establish a process for emergency revocation.

---

## 11. Architecture Summary

The recommended security model is:

> Identity is unique. Authorization is explicit. Tools are verified. Data is minimized. Actions are approved by risk. Every request is monitored and every significant action is auditable.
