# Core High-Level Threats & Security Requirements

Each core area pairs a threat with the security requirement that answers it. Pairs marked **2026** are the November 2026 AI update: AI agents with their own credentials, assistants that search company documents, prompt injection, AI coding assistants, AI spend and AI features inside existing software. The version 1.0 pairs (27 July 2024) are unchanged.

## Identity & Access Management

Threats related to gaining unauthorized access to systems or data, or performing unauthorized actions.

| Threat | Security requirement |
| --- | --- |
| Unauthorized access is gained from a compromised password | Use multi-factor authentication (MFA) when accessing all parts of the system |
| Unauthorized access is gained from compromised credentials | Use single sign-on (SSO) where possible |
| Privileged access is gained through abusing complicated access rights | Use role-based access control (RBAC), with a clear overview of roles, the rights per role, and the users assigned to roles |
| Users who should no longer have access gain unauthorized access using existing rights | Perform periodic access reviews for all users, administrators and highly privileged users |
| Unauthorized (and privileged) access is gained by abusing non-personal or system accounts | Manage non-personal accounts, high-privileged accounts and service accounts effectively |
| Users abuse access rights that are not required | Apply least privilege: users only have the access rights they need |
| Users abuse sensitive functions and access rights | Use segregation of duties for privileged or highly sensitive actions |
| **2026** AI agents act with broad, shared or standing credentials | Give each agent its own identity with scoped, short-lived credentials and a named owner |
| **2026** Agent identities outlive the project they were made for | Set an end date on every agent identity when its access is approved, and have the owner renew it |

## Data Security & Privacy

Threats related to gaining or intercepting unencrypted business, technical or personal data.

| Threat | Security requirement |
| --- | --- |
| Data is intercepted via the network | Encrypt confidential data in transit |
| Data is maliciously retrieved from a database or system | Encrypt confidential data at rest |
| Encrypted traffic or files are decrypted using stolen keys or secrets | Manage security and encryption keys securely using proven systems and processes |
| Unauthorized access to data by or through a service or cloud provider | Use customer-managed keys when hosting data or systems in public cloud environments |
| **2026** Staff paste confidential or personal data into AI tools | Keep a list of approved AI tools, state what may be pasted into them, and check traffic to unapproved ones |
| **2026** Prompts, outputs and assistant memory keep personal data with no owner | Treat prompt logs and assistant memory as data stores, with retention, access control and deletion |
| **2026** An AI assistant returns documents the user may not open | Run retrieval with the asking user's own permissions, and remove deleted or restricted files from the index |

## Infrastructure Security

Threats related to exploiting configuration weaknesses in systems and unauthorized network access to systems or data.

| Threat | Security requirement |
| --- | --- |
| Misconfigurations are abused for unauthorized access or disruption | Harden all technical components of the system |
| Unnecessary services, pages or ports are abused | Remove unnecessary services that are on by default or were enabled during development |
| Sensitive pages or services are accessed externally | Reduce the exposure of services, web pages and administrator panels |
| Outdated software with vulnerabilities is abused | Apply security patches to the technical components of the system |
| Exposed secrets or tokens are used for abuse or access | Manage secrets and tokens in a vault or similar technology |
| Production data is lost in the development or testing phase | Use separate development, test, acceptance and production environments |
| Critical technical components are abused from external networks | Segment internal parts of the solution at the network level |
| Services and ports are maliciously accessed from external networks | Use a firewall between trusted and untrusted zones |
| Attackers hop from one network or application zone to another | Use firewalls or other network filtering between applications and infrastructure (micro-segmentation) |
| **2026** Secrets pasted into AI tools end up in prompt logs | Scan prompt logs for secrets the way repositories are scanned, and rotate anything found |
| **2026** AI tool servers and model endpoints are exposed without authentication | Inventory every AI endpoint and tool server, and require authentication on each |

## Security Logging, Monitoring & Response

Threats related to abuse that goes undetected, or is not identified and remediated.

| Threat | Security requirement |
| --- | --- |
| Security events at infrastructure level are not identified | Log technical events at the infrastructure level |
| Security events at application level are not identified | Log important events at the application level |
| Security events are not analyzed by security professionals | Actively monitor critical events at infrastructure and application level |
| Security events are not resolved by security professionals or the SOC | Have response measures by the SOC or other security professionals for critical events |
| **2026** Agent actions cannot be reconstructed after an incident | Log every agent tool call with the agent's identity, the input and the result |
| **2026** A misbehaving agent cannot be stopped quickly | Keep a tested way to stop each agent: revoke its credentials and confirm its calls are refused |

## IT Resilience

Threats related to disrupting the availability of systems or data.

| Threat | Security requirement |
| --- | --- |
| Data is lost in a cyber event or attack | Perform periodic backups of systems and data |
| Data is lost in a ransomware attack | Perform air-gapped backups of systems and data |
| Systems or data cannot be recovered after a cyber attack | Perform regular recovery tests using backup data |
| Processes cannot recover after a cyber attack | Hold regular business continuity sessions to recover from a simulated attack or outage |
| Systems are down due to a single point of failure | Build redundancy into systems and processes with high availability requirements |
| **2026** An AI provider outage stops a business process | Write down the manual fallback for each AI-dependent process, who still knows it, and when to switch |
| **2026** The AI provider changes terms or ends a service | Keep an exit plan per provider: data export, a second option, and the time to move |

## Secure Development

Threats related to insecure development processes and tooling.

| Threat | Security requirement |
| --- | --- |
| Vulnerabilities and weaknesses in the code base are abused | Use code scanning tools on newly developed or committed code |
| Malicious code is added to the code base by an insider | Apply the four-eyes principle to newly committed code |
| The system is abused via dependencies or libraries | Use only trusted and secured dependencies, frameworks and libraries, and scan them for known vulnerabilities |
| Previously unidentified vulnerabilities or weaknesses are abused | Pentest newly developed applications, and after major changes |
| **2026** AI coding assistants add packages that do not exist or were planted by attackers | Treat every dependency added in an AI-assisted change as new: install from an internal mirror and review who publishes it |
| **2026** AI-written code is merged without the usual checks | Apply the same review, scanning and testing to AI-written code as to any other code |

## Cloud Security

Threats related to attacks on cloud-based applications and infrastructure.

| Threat | Security requirement |
| --- | --- |
| Misconfigurations expose confidential or technical data | Continuously monitor for cloud misconfigurations and use infrastructure as code |
| Unauthorized access to cloud accounts or resources | Enforce MFA, granular access controls and least privilege |
| Lack of visibility into cloud activity | Deploy cloud security monitoring and logging |
| API vulnerabilities lead to unauthorized access | Secure APIs with authentication, authorization, input validation and thorough security testing |
| Exposed access keys compromise cloud storage | Manage and rotate storage keys, credentials and secrets securely, with strong access controls |
| Essential cloud services are subject to network-based unauthorized access | Apply network micro-segmentation around cloud services, applications and assets |
| DDoS attacks on cloud services cause costly downtime | Use cloud-based DDoS prevention at network and application level |
| **2026** AI features or agents run up cost in loops nobody notices | Set a spend cap per AI feature and per agent, enforced in the code that makes the calls, with an alert before it is reached |

## Attack Surface Management

Threats related to attacks on externally facing assets, applications and infrastructure.

| Threat | Security requirement |
| --- | --- |
| Unknown assets expand the attack surface | Continuously discover and inventory assets using automated tools |
| Externally facing weaknesses are attacked and used as a stepping stone | Minimise exposure, harden systems and implement strong perimeter defences |
| Outdated software with known vulnerabilities is attacked | Run continuous external vulnerability management and patch in time |
| Emerging threats are exploited before they are identified | Integrate threat intelligence feeds and analysis into the security programme |
| Unsecured subdomains lead to website takeover | Configure and secure all subdomains, and include them in attack surface assessments |
| Externally facing open ports and services are discovered by attackers | Minimise open ports, use firewalls and configure secure cloud security groups |
| **2026** AI tools and AI features inside existing software are in use without anyone knowing | Continuously discover AI systems, including AI features switched on in existing SaaS, and keep an inventory with owners |

## AI Security

Threats related to abuse of AI applications, services or features.

| Threat | Security requirement |
| --- | --- |
| Data poisoning leads to incorrect or malicious AI output | Validate training data, implement data integrity checks and secure data storage |
| Model manipulation by backdooring, theft or evasion | Develop AI models securely, enforce access controls and test integrity regularly |
| Unethical AI use: bias, privacy violations, lack of transparency | Define and follow ethical guidelines, mitigate bias, use privacy-preserving techniques and ensure transparency |
| Reverse engineering of AI models exposes intellectual property | Prevent reverse engineering, for example with code obfuscation or secure enclaves |
| Missing model monitoring lets degradation or malicious drift go undetected | Monitor model performance and behaviour over time to detect anomalies and breaches |
| Insufficient testing lets unexpected vulnerabilities be exploited in production | Test AI systems with diverse inputs, including adversarial examples, before deployment |
| **2026** Instructions hidden in documents, emails or web pages steer the AI (prompt injection) | Treat everything the AI reads as untrusted, limit what it can do with it, and require a person's approval for high-impact actions |
| **2026** An agent calls tools or reaches data beyond its task | Give each agent an allow-list of tools and data, checked on every call |
| **2026** The provider changes the model behind an approved system | Record the model and version for each AI system, and re-test before accepting a change |
| **2026** Wrong AI output is used as fact in decisions about people or customers | Require human review where AI output affects people, customers or money, and record who reviewed it |

---

Author: Tejvir Singh. Version 1.0 was co-written with Nick Kirtley. Licensed under CC BY-NC 4.0 (see LICENSE.md).
