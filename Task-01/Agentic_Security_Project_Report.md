# Agentic-Level Security via MCP

## Project Report

This report consolidates the research and proposed design for securing AI agents that interact with real-world systems through the Model Context Protocol (MCP).

## Table of Contents

1. [Company Research](#1-company-research)
2. [Cybersecurity Landscape](#2-cybersecurity-landscape)
3. [AI and MCP Fundamentals](#3-ai-and-mcp-fundamentals)
4. [Threat Model](#4-threat-model)
5. [Agentic-Level Security Architecture](#5-agentic-level-security-architecture)
6. [Security Controls](#6-security-controls)
7. [Gap Analysis](#7-gap-analysis)
8. [Final Proposal](#8-final-proposal)

## 1. Company Research

The project examined 25 cybersecurity companies:

| Company                      | Security Category                              |
| ---------------------------- | ---------------------------------------------- |
| Cloudflare                   | Application, API, and network security         |
| Palo Alto Networks           | Network, cloud, and security operations        |
| CrowdStrike                  | Endpoint security, EDR, and XDR                |
| SentinelOne                  | Endpoint security, EDR, and XDR                |
| Microsoft Security           | Enterprise, identity, cloud, and data security |
| Google Cloud Security        | Cloud security and threat detection            |
| Amazon Web Services Security | Cloud and identity security                    |
| Wiz                          | Cloud-native application protection            |
| Zscaler                      | Zero Trust and SASE                            |
| Okta                         | Identity and access management                 |
| CyberArk                     | Privileged access management                   |
| Ping Identity                | Authentication and dynamic authorization       |
| Snyk                         | Application and supply-chain security          |
| Veracode                     | Application security                           |
| Checkmarx                    | Application, API, and supply-chain security    |
| GitLab                       | DevSecOps and software supply-chain security   |
| Akamai                       | API and application security                   |
| F5                           | Application, API, and WAAP security            |
| Imperva                      | Application and data security                  |
| Varonis                      | Data security and DSPM                         |
| Rubrik                       | Data security and cyber resilience             |
| Proofpoint                   | Email, human-centric, and data security        |
| Netskope                     | SASE, cloud, and AI security                   |
| Darktrace                    | AI-driven threat detection                     |
| HiddenLayer                  | AI and machine-learning security               |

Detailed company fundamentals, products, workflows, threat mappings, and 5–10-line understanding sections are available in [Part 1](./Part1.md). The company-to-MCP applicability review is available in [Part 4](./Part4.md).

## 2. Cybersecurity Landscape

The 25 companies address several major security categories:

- **Network security:** Protect traffic, applications, internet access, and distributed infrastructure.
- **Endpoint security:** Detect and contain malware, ransomware, and suspicious behavior on devices.
- **Identity security:** Authenticate users, provide MFA, manage identities, and authorize access.
- **Privileged access security:** Protect administrators and powerful service credentials.
- **Application security:** Test source code and runtime applications for vulnerabilities.
- **API security:** Discover, validate, and protect application interfaces.
- **Cloud security:** Identify misconfiguration, compromised identities, vulnerabilities, and attack paths.
- **Data security:** Classify data, control permissions, prevent leakage, and support recovery.
- **Email security:** Stop phishing, malicious attachments, impersonation, and data loss.
- **Security operations:** Collect telemetry, correlate alerts, automate response, and support investigation.
- **AI security:** Protect models, runtime interactions, prompts, tool use, and AI supply chains.

Together, these categories show that an agent environment needs more than a model or API gateway. It requires controls across identity, infrastructure, applications, data, operations, and AI runtime behavior.

## 3. AI and MCP Fundamentals

The core flow is:

```text
LLM
  -> AI Agent
  -> Tool Calling
  -> MCP
  -> MCP Client
  -> MCP Server
  -> MCP Tool
  -> External System
```

### Key Terms

- **LLM:** Generates or classifies language and reasons over prompts.
- **AI agent:** Uses a model to plan and perform tasks involving tools and external data.
- **Agentic AI:** Pursues multistep goals with some independence.
- **Tool calling:** Requests a structured operation to be performed.
- **API:** Defines how software communicates with a service.
- **MCP:** Standardizes communication between AI applications and tools or data sources.
- **MCP client:** Discovers capabilities and communicates with MCP servers.
- **MCP server:** Exposes approved tools and resources.
- **MCP tool:** Performs or requests an operation.
- **MCP resource:** Provides readable context or data.

Detailed explanations and architecture diagrams are available in [Part 2](./Part2.md).

## 4. Threat Model

The principal MCP and agent threats include:

| Threat                        | Potential Impact                    | Primary Control                              |
| ----------------------------- | ----------------------------------- | -------------------------------------------- |
| Prompt injection              | Unauthorized tool use or disclosure | Instruction separation, validation, approval |
| Excessive permissions         | Broad data or infrastructure impact | Least privilege and scoped credentials       |
| Unauthorized tool execution   | Unauthorized change or disclosure   | Tool-level authorization                     |
| Credential theft              | Identity impersonation              | Vaulting and short-lived credentials         |
| Data leakage                  | Confidentiality loss                | DLP and output filtering                     |
| Sensitive data exposure       | Excessive disclosure                | Field-level authorization and masking        |
| Malicious MCP server          | Agent manipulation or exfiltration  | Signed, approved server registry             |
| Malicious or compromised tool | Harmful code or altered results     | Sandbox, provenance, monitoring              |
| Supply-chain attack           | Broad environment compromise        | SBOM, signing, and controlled updates        |
| Privilege escalation          | Administrative compromise           | Separate identities and step-up approval     |
| Identity abuse                | Trusted identity impersonation      | Strong authentication and revocation         |
| Unauthorized API calls        | Data or financial impact            | API authorization and rate limits            |
| Agent-to-agent attacks        | Cross-trust propagation             | Agent identity and trust boundaries          |
| Improper access control       | Cross-user or cross-resource access | Server-side authorization                    |
| Lack of auditability          | Incomplete incident response        | Tamper-evident audit records                 |

The complete attack-impact-control analysis is available in [Part 3](./Part3.md).

## 5. Agentic-Level Security Architecture

```text
Enterprise Identity Provider
            |
            v
User + MFA -> AI Agent with Unique Identity
            |
            v
MCP Client
            |
            v
MCP Gateway / Policy Engine
  - Authentication
  - Tool allowlist
  - Context authorization
  - Approval verification
  - Input validation
  - Tool-chain risk analysis
            |
            v
Authenticated MCP Server
            |
            v
Sandboxed and Verified MCP Tools
            |
            v
Database / API / SaaS / Files
            |
            v
Response Filter -> Agent
            |
            v
SIEM / Audit / SOAR
```

The policy gateway provides central enforcement, but the MCP server and external system must also enforce authorization independently. The architecture detailed in [Part 5](./Part5.md) is designed around:

- Unique identities.
- Default-deny authorization.
- Least privilege.
- Short-lived credentials.
- Verified tools and servers.
- Human approval for high-risk actions.
- Response filtering.
- Complete session audit.

## 6. Security Controls

### Identity

- Authenticate users with enterprise SSO and MFA.
- Give each agent a unique service identity.
- Authenticate MCP clients and servers separately.
- Bind sessions to the user, agent, task, and approved tools.
- Revoke identities quickly when compromised.

### Authentication

- Use short-lived tokens and mutual TLS where appropriate.
- Bind credentials to the intended audience and MCP server.
- Never reuse an administrator password or unrestricted API key.
- Require step-up authentication for sensitive actions.

### Authorization

- Apply allowlists for users, agents, tools, resources, tenants, and actions.
- Evaluate tool, data, operation, environment, and approval context.
- Use server-side and external-system authorization.
- Revalidate authorization before each sensitive action.
- Automatically revoke task-specific permissions.

### Tool Security

- Verify tool source, signature, provenance, owner, and dependencies.
- Review input and output schemas.
- Use isolated sandboxes and restricted network access.
- Block unapproved or changed tools.
- Detect harmful or unexpected tool chains.

### Data Security

- Minimize context and response fields.
- Apply row-level, column-level, tenant, and resource authorization.
- Mask or redact sensitive fields.
- Limit query size and export volume.
- Use read-only identities when writes are unnecessary.
- Apply DLP and approved destination controls.

### Policy Enforcement

- Use a default-deny policy.
- Classify actions by risk.
- Require human approval for destructive or high-impact operations.
- Bind approvals to the exact parameters and expire them quickly.
- Evaluate cumulative session risk.

### Monitoring and Detection

Monitor identities, sessions, tool calls, parameters, resources, data volume, API destinations, authorization failures, approval decisions, server changes, and external-system changes.

Generate alerts for:

- Privileged or destructive actions.
- Cross-tenant access attempts.
- Repeated denied actions.
- Unapproved tools or server changes.
- Sensitive exports.
- Unusual tool chains.
- Credential use outside normal context.
- Prompt-injection indicators.

### Audit Logging

Logs should include:

- Timestamp and trace ID.
- Human user.
- Agent and agent version.
- MCP client and server.
- Tool and resource.
- Requested action and parameters.
- Authorization policy and decision.
- Approval identity and scope.
- Data accessed.
- External-system destination.
- Result and data volume.
- Error or denial reason.

### Incident Response

When an agent attempts a suspicious action:

1. Deny the action.
2. Pause the session.
3. Record the request and policy decision.
4. Revoke short-lived credentials.
5. Quarantine or isolate the agent or server.
6. Block additional tools.
7. Alert the security operations team.
8. Preserve evidence.
9. Investigate the prompt, tool chain, and external result.
10. Require security review before restoration.

## 7. Gap Analysis

The main security gaps are documented in [Part 6](./Part6.md). Key findings are:

1. Traditional identity security does not fully represent task-bound agent identities.
2. API security does not understand all MCP tool semantics or tool chains.
3. MCP protocol compliance does not establish server trust.
4. A permitted action may still be illegitimate for the current task.
5. Permissions must change by purpose, context, resource sensitivity, and session state.
6. Traditional behavioral baselines do not fully model agent tool sequences.
7. Encryption protects communication but does not validate agent intent or parameters.
8. Several low-risk tools can be chained into a harmful outcome.
9. Human approval must be bound exactly to proposed parameters.
10. Audit logs must cover agent decisions, tool chains, approvals, and external-system results.

The proposed extensions include:

- Identity chains that link human, agent, server, tool, and external resource.
- Context-aware authorization.
- Purpose-bound task permissions.
- MCP server trust tiers.
- Tool-chain graph analysis.
- Cumulative session-risk limits.
- Exact, expiring, one-time approval records.
- Agent-specific behavioral baselines.
- Default-deny MCP gateway enforcement.

## 8. Final Proposal

An enterprise should allow AI agents to interact with real-world systems only through a default-deny, identity-aware, context-dependent, and human-controlled architecture.

The agent flow should be:

```text
Authenticate user
  -> Create unique task-bound agent identity
  -> Authenticate MCP client and server
  -> Discover only approved tools
  -> Evaluate task, action, resource, and data sensitivity
  -> Authorize by tool and context
  -> Require approval for high-risk actions
  -> Execute in a sandboxed MCP server
  -> Filter the response
  -> Record the complete audit trail
  -> Monitor behavior and tool chains
  -> Isolate and revoke on suspicious activity
```

The central principle is:

> An AI agent should be treated as a restricted, observable, task-bound identity that can perform only explicitly authorized actions against explicitly approved tools and resources.

## 9. Supporting Project Files

- [Part 1: Company Research](./Part1.md)
- [Part 2: AI and MCP Fundamentals](./Part2.md)
- [Part 3: MCP and AI Agent Threat Model](./Part3.md)
- [Part 4: Existing Security to MCP Mapping](./Part4.md)
- [Part 5: Agentic-Level Security Architecture](./Part5.md)
- [Part 6: Security Gaps and Final Proposal](./Part6.md)
