# Part 4: Mapping Existing Security Companies to MCP and AI Agent Environments

## Applicability Scale

- **Directly Applicable:** The company's controls map directly to one or more MCP components or agent security requirements.
- **Partially Applicable:** The controls provide useful supporting protection, but they require integration or additional agent-specific controls.
- **Not Obviously Applicable:** The primary offering is not clearly relevant to MCP security, although indirect business or infrastructure benefits may exist.

---

## 1. Cloudflare

**Existing capability:** WAF, API protection, bot management, DDoS protection, and Zero Trust.

**MCP use case:** Protect MCP server APIs and external agent traffic.

**Applicability:** Directly Applicable

**Reason:** Cloudflare can inspect traffic to MCP servers, restrict malicious requests, apply rate limits, identify automated activity, and support identity-aware access. Tool-specific authorization and server-side policy enforcement must still be implemented by the MCP application.

---

## 2. Palo Alto Networks

**Existing capability:** Network security, cloud security, endpoint detection, and security orchestration.

**MCP use case:** Protect agent infrastructure, inspect traffic, and coordinate incident response.

**Applicability:** Directly Applicable

**Reason:** Its firewall, cloud, endpoint, and SOAR capabilities can control communication between agents and MCP servers and respond to suspicious activity. MCP-specific tool permissions remain a separate control layer.

---

## 3. CrowdStrike

**Existing capability:** Endpoint detection and response with behavioral analysis.

**MCP use case:** Monitor compromised workstations or servers that host AI agents and MCP clients.

**Applicability:** Directly Applicable

**Reason:** CrowdStrike can detect malicious processes and suspicious behavior on agent hosts. It can isolate affected endpoints and support containment, although it does not directly authorize MCP tools.

---

## 4. SentinelOne

**Existing capability:** Autonomous endpoint protection and rollback.

**MCP use case:** Protect agent hosts and workloads from malware or harmful behavior.

**Applicability:** Directly Applicable

**Reason:** SentinelOne can stop malicious processes, quarantine files, and remediate endpoints used by agents or MCP servers. Additional controls are required for agent prompts and tool authorization.

---

## 5. Microsoft Security

**Existing capability:** XDR, SIEM, identity protection, endpoint security, cloud security, and data protection.

**MCP use case:** Identity, audit, telemetry, and response across an enterprise agent environment.

**Applicability:** Directly Applicable

**Reason:** Microsoft Entra can provide identities and conditional access, while Defender and Sentinel can detect and respond to suspicious agent activity. Purview can help classify and protect data used by MCP tools.

---

## 6. Google Cloud Security

**Existing capability:** Cloud posture management, identity controls, WAF, logging, and threat detection.

**MCP use case:** Secure MCP workloads and identities hosted in Google Cloud.

**Applicability:** Directly Applicable

**Reason:** Cloud IAM and audit logs can restrict and record agent access. Security Command Center can identify misconfiguration and risks affecting MCP infrastructure.

---

## 7. Amazon Web Services Security

**Existing capability:** IAM, WAF, GuardDuty, CloudTrail, Security Hub, and Inspector.

**MCP use case:** Control MCP credentials, monitor cloud activity, and protect AWS resources.

**Applicability:** Directly Applicable

**Reason:** AWS IAM can apply least privilege to agent identities and MCP tools. CloudTrail creates audit records, while GuardDuty and Inspector identify threats and vulnerable workloads.

---

## 8. Wiz

**Existing capability:** Cloud security graph, CNAPP, workload scanning, and attack-path analysis.

**MCP use case:** Identify unsafe MCP infrastructure, secrets, exposed services, and risky permissions.

**Applicability:** Directly Applicable

**Reason:** Wiz can correlate exposed MCP servers, vulnerable workloads, identities, and cloud resources. It helps prioritize attack paths, although it does not manage prompt or tool authorization directly.

---

## 9. Zscaler

**Existing capability:** Zero Trust network access, secure web gateway, and private application access.

**MCP use case:** Restrict which agents and users can reach MCP servers and external services.

**Applicability:** Directly Applicable

**Reason:** Zscaler can apply identity-aware network policies and prevent direct access from untrusted locations. It should be combined with MCP server authentication and tool-level authorization.

---

## 10. Okta

**Existing capability:** Identity management, SSO, MFA, lifecycle management, and API access management.

**MCP use case:** Authenticate users and establish identities for agent sessions and delegated tool access.

**Applicability:** Directly Applicable

**Reason:** Okta can issue identities and enforce authentication before an agent accesses tools. Short-lived, scoped tokens can represent delegated permissions, but tool authorization must also exist in the MCP layer.

---

## 11. CyberArk

**Existing capability:** Privileged access management, secrets management, and session monitoring.

**MCP use case:** Protect database, cloud, and infrastructure credentials used by MCP tools.

**Applicability:** Directly Applicable

**Reason:** CyberArk can store secrets centrally, issue privileged credentials just in time, and monitor administrative sessions. This is especially useful for MCP tools that can perform high-risk infrastructure actions.

---

## 12. Ping Identity

**Existing capability:** Authentication, federation, and dynamic authorization.

**MCP use case:** Assign and verify delegated permissions for agents, users, and tools.

**Applicability:** Directly Applicable

**Reason:** Ping can evaluate identity, context, and policy for access decisions. MCP tools can adopt a similar policy model to determine whether an agent may perform an operation.

---

## 13. Snyk

**Existing capability:** Code, dependency, container, infrastructure, and secret scanning.

**MCP use case:** Secure MCP server implementations and generated agent code.

**Applicability:** Directly Applicable

**Reason:** Snyk can identify vulnerable dependencies, secrets, insecure code, and container flaws in MCP servers and tool integrations before deployment.

---

## 14. Veracode

**Existing capability:** SAST, DAST, SCA, and remediation guidance.

**MCP use case:** Test MCP servers and the applications that implement tools.

**Applicability:** Directly Applicable

**Reason:** Static and dynamic testing can detect vulnerabilities in MCP server code and APIs. This directly reduces the risk of unauthorized access or unsafe tool behavior.

---

## 15. Checkmarx

**Existing capability:** Code, dependency, API, container, and application security testing.

**MCP use case:** Analyze tool implementations, exposed APIs, and agent-generated code.

**Applicability:** Directly Applicable

**Reason:** Checkmarx can discover application and API risks that MCP tools may expose. Security testing should cover tool authentication, authorization, and input validation.

---

## 16. GitLab

**Existing capability:** DevSecOps pipelines, SAST, DAST, dependency scanning, and secret detection.

**MCP use case:** Add security gates for MCP server and tool development.

**Applicability:** Directly Applicable

**Reason:** GitLab can prevent vulnerable MCP code, exposed secrets, or risky dependencies from reaching production. Policies can require security scans before deployment or merge.

---

## 17. Akamai

**Existing capability:** Web and API protection, bot management, and DDoS mitigation.

**MCP use case:** Protect internet-facing MCP gateways and APIs.

**Applicability:** Directly Applicable

**Reason:** Akamai can block abusive clients and malformed API traffic. MCP servers still need their own authentication and tool-level authorization.

---

## 18. F5

**Existing capability:** Web application firewall, API protection, schema validation, and traffic management.

**MCP use case:** Validate MCP API traffic and block malformed or malicious requests.

**Applicability:** Directly Applicable

**Reason:** F5 can apply API schemas and traffic policies at the network edge. It can support secure MCP communication but cannot determine every application-level tool permission.

---

## 19. Imperva

**Existing capability:** WAF, API protection, database security, and data protection.

**MCP use case:** Protect MCP APIs and databases accessed through tools.

**Applicability:** Directly Applicable

**Reason:** Imperva can detect SQL injection and abnormal database access. MCP tools still require server-side authorization and least-privilege identities.

---

## 20. Varonis

**Existing capability:** Data classification, permission analysis, DSPM, and unusual-access detection.

**MCP use case:** Identify overexposed files and records consumed by agents.

**Applicability:** Directly Applicable

**Reason:** Varonis can discover sensitive data and excessive permissions. It can limit agent access to data that should not be returned through MCP resources or tools.

---

## 21. Rubrik

**Existing capability:** Protected backup, sensitive-data monitoring, and cyber recovery.

**MCP use case:** Recover agent configuration and enterprise data after malicious tool actions or ransomware.

**Applicability:** Partially Applicable

**Reason:** Rubrik is valuable for recovery and resilience, but it is not a real-time MCP authorization or prompt-security control. It becomes important after compromise or destructive agent activity.

---

## 22. Proofpoint

**Existing capability:** Email security, phishing protection, DLP, and human-risk awareness.

**MCP use case:** Secure email workflows and reduce malicious instructions delivered through messages.

**Applicability:** Partially Applicable

**Reason:** Proofpoint can stop phishing and malicious attachments that trigger agent activity. It may not inspect internal MCP tool calls or enforce agent authorization directly.

---

## 23. Netskope

**Existing capability:** CASB, secure web gateway, DLP, private access, and AI security controls.

**MCP use case:** Control SaaS access and prevent sensitive data from being sent to unauthorized AI services.

**Applicability:** Directly Applicable

**Reason:** Netskope can inspect agent or MCP traffic, restrict risky cloud destinations, and enforce DLP. Tool-level permissions still need to be implemented inside the MCP architecture.

---

## 24. Darktrace

**Existing capability:** Behavioral anomaly detection and autonomous response.

**MCP use case:** Identify unusual agent behavior, tool traffic, or MCP communication.

**Applicability:** Directly Applicable

**Reason:** Darktrace can establish behavioral baselines and detect abnormal agent or network activity. It does not replace explicit authorization, but it can detect and contain suspicious behavior.

---

## 25. HiddenLayer

**Existing capability:** AI discovery, model security, AI supply-chain security, runtime security, and guardrails.

**MCP use case:** Protect models, agent runtimes, tool dependencies, and AI interactions.

**Applicability:** Directly Applicable

**Reason:** HiddenLayer is designed specifically for AI systems and directly addresses model tampering, prompt attacks, malicious artifacts, and runtime misuse. Its controls complement, rather than replace, MCP tool authorization and server-side access control.

---

## Consolidated Applicability Mapping

| Company               | Existing Capability                   | MCP Use Case                       | Applicability        |
| --------------------- | ------------------------------------- | ---------------------------------- | -------------------- |
| Cloudflare            | API, WAF, Zero Trust                  | MCP edge and API protection        | Directly Applicable  |
| Palo Alto Networks    | Network, cloud, security operations   | Agent infrastructure and response  | Directly Applicable  |
| CrowdStrike           | Endpoint detection and response       | Agent-host monitoring              | Directly Applicable  |
| SentinelOne           | Endpoint protection                   | Agent-host containment             | Directly Applicable  |
| Microsoft Security    | Identity, XDR, SIEM, DLP              | Enterprise agent security          | Directly Applicable  |
| Google Cloud Security | Cloud IAM, logging, WAF               | Google Cloud MCP workloads         | Directly Applicable  |
| AWS Security          | IAM, logging, threat detection        | AWS MCP credentials and monitoring | Directly Applicable  |
| Wiz                   | CNAPP and attack paths                | MCP cloud exposure analysis        | Directly Applicable  |
| Zscaler               | Zero Trust access                     | MCP communication restrictions     | Directly Applicable  |
| Okta                  | Identity and MFA                      | Agent and delegated identity       | Directly Applicable  |
| CyberArk              | PAM and secrets                       | MCP privileged credentials         | Directly Applicable  |
| Ping Identity         | Dynamic authorization                 | MCP tool authorization policy      | Directly Applicable  |
| Snyk                  | Application and supply-chain security | MCP server code security           | Directly Applicable  |
| Veracode              | SAST, DAST, SCA                       | MCP application testing            | Directly Applicable  |
| Checkmarx             | AppSec and API security               | MCP tool/API security              | Directly Applicable  |
| GitLab                | DevSecOps                             | MCP CI/CD security gates           | Directly Applicable  |
| Akamai                | API protection and DDoS               | Internet-facing MCP gateway        | Directly Applicable  |
| F5                    | WAAP and schema validation            | MCP request validation             | Directly Applicable  |
| Imperva               | WAF and database security             | MCP API/database protection        | Directly Applicable  |
| Varonis               | DSPM and access governance            | Agent data access                  | Directly Applicable  |
| Rubrik                | Backup and recovery                   | MCP incident recovery              | Partially Applicable |
| Proofpoint            | Email security and DLP                | Email-triggered agent security     | Partially Applicable |
| Netskope              | CASB, DLP, AI security                | Agent SaaS and data control        | Directly Applicable  |
| Darktrace             | Behavioral detection                  | Agent anomaly detection            | Directly Applicable  |
| HiddenLayer           | AI and model security                 | Agent runtime and model protection | Directly Applicable  |

---

## Summary

Most assigned companies are useful in an MCP environment because their capabilities address infrastructure, identity, applications, APIs, data, or runtime behavior surrounding the agent.

Their applicability can be grouped into three areas:

1. **Identity and access:** Okta, CyberArk, Ping Identity, Zscaler, Microsoft, and cloud providers.
2. **Infrastructure and application protection:** Cloudflare, Akamai, F5, Imperva, Palo Alto Networks, Snyk, Veracode, Checkmarx, and GitLab.
3. **Detection and AI security:** CrowdStrike, SentinelOne, Darktrace, Wiz, Netskope, Varonis, and HiddenLayer.
