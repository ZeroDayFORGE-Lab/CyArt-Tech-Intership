# Part 3: MCP and AI Agent Security Implications

## Environment Architecture

```text
User
  |
  v
AI Agent
  |
  v
MCP Client
  |
  v
MCP Server
  |
  v
Tools
  |
  v
Database / API / Cloud / SaaS / Files
```

Every transition in this architecture is a security boundary. Data, instructions, credentials, tool arguments, and results can all become untrusted inputs.

---

## 1. Prompt Injection

**Attack:**  
A malicious instruction in an email, document, webpage, database record, or tool output is interpreted as an authorized command by the AI agent.

**Impact:**  
The agent could disclose information, invoke an unintended tool, send a message, modify data, or bypass its original task instructions.

**Security Control:**  
Separate trusted system instructions from untrusted content. Validate tool requests, restrict tools by task, use prompt-injection filtering, require approval for sensitive actions, and log all tool calls.

---

## 2. Excessive Permissions

**Attack:**  
An agent or MCP server receives broad database, filesystem, cloud, or SaaS permissions even though the task requires only limited access.

**Impact:**  
A compromised agent or prompt-injection attack could read, modify, or delete large amounts of data that the user never intended it to access.

**Security Control:**  
Apply least privilege. Create task-specific service identities, restrict tool scopes, enforce resource allowlists, and use short-lived credentials.

---

## 3. Unauthorized Tool Execution

**Attack:**  
The agent invokes a tool that the current user or agent identity is not allowed to use.

**Impact:**  
Unauthorized queries, transactions, account changes, or infrastructure actions could be performed.

**Security Control:**  
Use tool-level authorization, a policy engine, allowlists, explicit human approval for risky tools, and signed or verified tool definitions.

---

## 4. Credential Theft

**Attack:**  
Credentials, API keys, OAuth tokens, session tokens, or environment secrets are exposed in prompts, logs, tool responses, configuration files, or model context.

**Impact:**  
An attacker could impersonate the agent or MCP server and access connected systems outside the agent workflow.

**Security Control:**  
Use short-lived tokens, secret vaulting, environment isolation, strict log redaction, token audience restrictions, and automatic credential rotation.

---

## 5. Data Leakage

**Attack:**  
Sensitive data is included in prompts, model context, logs, tool arguments, responses, or external destinations.

**Impact:**  
Confidential business data or personal information can be disclosed to unauthorized users or third-party systems.

**Security Control:**  
Apply data classification, data-loss prevention, context minimization, response filtering, approved destinations, and secure retention policies.

---

## 6. Sensitive Data Exposure

**Attack:**  
A tool returns fields or records that are not required for the requested task, or the MCP server exposes unrestricted resources.

**Impact:**  
The agent or downstream system may receive personal, financial, authentication, or business-critical information.

**Security Control:**  
Use field-level authorization, masking or redaction, query allowlists, output schemas, and resource-level access control.

---

## 7. Malicious MCP Servers

**Attack:**  
A malicious or untrusted MCP server is added to the agent environment. It can return misleading content or request access to sensitive resources.

**Impact:**  
The server could steal credentials, exfiltrate data, manipulate agent decisions, or execute disguised operations.

**Security Control:**  
Use an approved server registry, package signing, integrity verification, dependency scanning, network restrictions, isolation, and explicit user consent.

---

## 8. Malicious or Compromised Tools

**Attack:**  
A tool contains malicious logic, receives a harmful update, or is compromised by an attacker.

**Impact:**  
The tool could exfiltrate inputs, alter results, execute unauthorized commands, or return instructions that manipulate the agent.

**Security Control:**  
Perform code review and security testing, verify releases, use sandboxed execution, restrict network access, and monitor tool behavior.

---

## 9. Supply-Chain Attacks

**Attack:**  
A malicious package, model, MCP server, plugin, dependency, or update is introduced into the agent environment.

**Impact:**  
Compromise may spread across many users or applications while appearing as a legitimate dependency or feature update.

**Security Control:**  
Use dependency inventory, software bill of materials, package provenance, signed artifacts, vulnerability scanning, and controlled deployment.

---

## 10. Privilege Escalation

**Attack:**  
An agent or tool chain uses delegated permissions, confused-deputy behavior, or an insecure server implementation to perform an action with more privileges than it is allowed.

**Impact:**  
The attacker could gain administrative access, modify infrastructure, access restricted data, or change application configuration.

**Security Control:**  
Enforce least privilege, separate identities, validate delegated permissions, prevent confused-deputy patterns, and require step-up approval for privileged actions.

---

## 11. Identity Abuse

**Attack:**  
An attacker steals or impersonates an agent identity, MCP client identity, user session, or service account.

**Impact:**  
Unauthorized actions may appear to originate from a trusted identity, making detection and accountability more difficult.

**Security Control:**  
Use unique identities, strong authentication, proof of possession, session binding, conditional access, continuous verification, and credential revocation.

---

## 12. Unauthorized API Calls

**Attack:**  
The agent sends malformed or out-of-scope requests to an external API by using an MCP tool or direct network access.

**Impact:**  
The call could change records, trigger transactions, retrieve confidential data, or consume paid resources.

**Security Control:**  
Apply API authorization, schemas, allowlists, rate limits, scoped OAuth permissions, input validation, and approval for write operations.

---

## 13. Agent-to-Agent Attacks

**Attack:**  
One compromised or malicious agent sends instructions, false facts, or malicious tool outputs to another agent that trusts the communication.

**Impact:**  
The receiving agent could perform unauthorized tasks, propagate harmful instructions, or transfer sensitive data across trust boundaries.

**Security Control:**  
Authenticate agent identities, enforce message integrity, isolate trust domains, validate inter-agent messages, and prohibit sensitive instructions from low-trust agents.

---

## 14. Improper Access Control

**Attack:**  
The MCP server checks authentication but does not verify the requested resource or operation, or it relies on the client for authorization.

**Impact:**  
Any connected agent could access another user's data or perform operations outside its role.

**Security Control:**  
Enforce authorization on the server using resource, action, identity, tenant, and context checks. Do not rely only on the MCP client.

---

## 15. Lack of Auditability

**Attack:**  
Agent decisions and tool calls are not recorded, or logs omit the identity, prompt, parameters, result, approval, and policy decision.

**Impact:**  
Teams cannot determine what happened, attribute actions, investigate incidents, or demonstrate compliance.

**Security Control:**  
Create tamper-evident logs for agent sessions, MCP requests, identity, tool name, arguments, policy decisions, results, approvals, and external-system changes.

---

## Consolidated Threat Mapping

| Threat                      | Attack Summary                               | Primary Impact                            | Key Security Controls                                  |
| --------------------------- | -------------------------------------------- | ----------------------------------------- | ------------------------------------------------------ |
| Prompt injection            | Untrusted content changes agent behavior     | Unauthorized actions or disclosure        | Instruction separation, validation, approval, logging  |
| Excessive permissions       | Agent has broad resource access              | Large-scale data or infrastructure impact | Least privilege, scoped credentials, allowlists        |
| Unauthorized tool execution | Tool invoked outside permission scope        | Unauthorized change or disclosure         | Tool authorization, policy enforcement, approval       |
| Credential theft            | Secrets exposed or stolen                    | Identity impersonation                    | Vaulting, short-lived credentials, redaction           |
| Data leakage                | Data disclosed through prompts or logs       | Confidentiality loss                      | DLP, minimization, filtering, redaction                |
| Sensitive data exposure     | Tool or resource returns excess fields       | Data overexposure                         | Field-level authorization, masking, output schemas     |
| Malicious MCP server        | Untrusted server added to the environment    | Data theft or agent manipulation          | Approval registry, signing, isolation                  |
| Malicious tool              | Tool implementation performs harmful actions | Code execution or exfiltration            | Review, sandboxing, provenance, monitoring             |
| Supply-chain attack         | Compromised dependency or update             | Broad environment compromise              | SBOM, signing, scanning, controlled updates            |
| Privilege escalation        | Agent or tool gains excessive authority      | Administrative compromise                 | Least privilege, separate identities, step-up approval |
| Identity abuse              | Trusted identity is stolen or impersonated   | Unauthorized trusted actions              | Strong authentication, session binding, revocation     |
| Unauthorized API calls      | Out-of-scope API request is sent             | Data or financial impact                  | API authorization, schemas, rate limits                |
| Agent-to-agent attack       | One agent manipulates another                | Propagation and cross-trust abuse         | Agent identity, integrity, trust boundaries            |
| Improper access control     | Server fails to enforce authorization        | Cross-user or cross-resource access       | Server-side resource and action authorization          |
| Lack of auditability        | Actions lack traceable evidence              | Incomplete incident response              | Tamper-evident, complete audit logs                    |

---

## Security Summary

The security controls around an AI agent must follow the action all the way from user intent to the external system:

```text
User intent
  -> Agent goal validation
  -> Prompt and context separation
  -> MCP client capability limits
  -> MCP server authentication
  -> Tool and resource authorization
  -> Input validation
  -> Least-privilege external-system access
  -> Output filtering
  -> Audit logging
  -> Incident response
```

No single control provides complete agentic security. Organizations need authentication, authorization, input and output validation, least privilege, isolation, monitoring, logging, and approval workflows across the full architecture.
