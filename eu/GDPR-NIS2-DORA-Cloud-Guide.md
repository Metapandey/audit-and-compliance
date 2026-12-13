# GDPR, NIS2 and DORA: A Cloud Engineer's Guide for Europe

**Author:** Ayush Pandey
**Last updated:** 13 December 2026
**Region:** European Union and EEA
**Applies to:** Organisations processing personal data of people in the EU, and essential or financial entities under NIS2 and DORA, using Microsoft, AWS or Google Cloud.

> Technical guide, not legal advice. Member state laws add their own rules on top.

---

## 1. Three laws, one engineering programme

| Law | Protects | Applies to | Breach clock |
|---|---|---|---|
| **GDPR** | People's personal data | Anyone processing EU residents' personal data | 72 hours to the supervisory authority |
| **NIS2** | Continuity of essential services | Medium and large entities in sectors such as energy, health, transport, banking, digital infrastructure, ICT service management | 24-hour early warning, 72-hour notification, final report within one month |
| **DORA** | Digital resilience of finance | Banks, insurers, investment firms, payment firms and their critical ICT providers. Applies since 17 January 2025 | Initial notice, intermediate and final reports to the financial regulator |

The controls overlap heavily. Build once, map to all three.

## 2. GDPR: what has to be met

| Requirement | Article | In practice |
|---|---|---|
| Principles: lawful, fair, transparent; purpose limitation; minimisation; accuracy; storage limitation; integrity and confidentiality; accountability | 5 | Every control below traces back to these |
| Lawful basis for each processing activity | 6 | Recorded per activity |
| Extra conditions for special category data (health, biometrics, religion and others) | 9 | Stronger access control and DPIA |
| Transparent information to people | 12 to 14 | Privacy notices |
| Rights: access, rectification, erasure, restriction, portability, objection, automated decisions | 15 to 22 | Answer within one month (extendable by two months for complex cases) |
| Data protection by design and by default | 25 | Privacy built into systems from the start |
| Processor contracts | 28 | DPAs with every vendor |
| Records of processing activities | 30 | Maintained and current |
| Security of processing | 32 | Encryption, pseudonymisation, resilience, restore ability, regular testing |
| Breach notification to the authority | 33 | Within 72 hours where feasible |
| Breach notice to people | 34 | Without undue delay when high risk |
| Data Protection Impact Assessment | 35 | For high-risk processing, including many AI uses |
| Data Protection Officer | 37 | When core activities involve large-scale monitoring or special data |
| International transfers | 44 to 49 | Adequacy decision, SCCs or other safeguards |

**Fines:** up to €20 million or 4% of worldwide annual turnover, whichever is higher.

### Transfers to the US

The EU-US Data Privacy Framework (adequacy decision, July 2023) allows transfers to certified US companies. The EU General Court upheld it in September 2025. Keep Standard Contractual Clauses as a fallback, because challenges continue.

## 3. NIS2 essentials for IT

- Management bodies must approve and oversee cybersecurity measures and can be held liable.
- Required measures include risk analysis, incident handling, business continuity and backups, supply chain security, secure development, vulnerability handling, cryptography and encryption, access control, MFA, and staff training.
- Report significant incidents: early warning within 24 hours, notification within 72 hours, final report within one month.

## 4. DORA essentials for IT

- ICT risk management framework approved by the management body.
- Major ICT incident classification and reporting.
- Digital operational resilience testing, with threat-led penetration testing for larger firms.
- ICT third-party risk: a register of all ICT contracts, exit strategies, and contract terms set by DORA.

## 5. Tools across the three clouds

| Need | Microsoft | AWS | Google |
|---|---|---|---|
| Data residency in the EU | EU Data Boundary for Microsoft Cloud, EU Azure regions | EU regions; AWS European Sovereign Cloud | EU regions, sovereign cloud partner offerings |
| Find personal data | Purview Information Protection and Data Map (EU sensitive info types) | Macie | Sensitive Data Protection |
| DLP | Purview DLP | Macie with S3 controls | Workspace DLP, SDP |
| Encryption and keys | Key Vault, Managed HSM, Customer Key | KMS, CloudHSM, external key store | Cloud KMS, External Key Manager |
| Pseudonymisation | Dynamic Data Masking, Always Encrypted | Glue and Lambda transforms | SDP de-identification |
| Rights requests | Priva Subject Rights Requests, eDiscovery | Custom search across S3 and databases | Google Vault, BigQuery |
| Logging and detection | Purview Audit, Sentinel, Defender XDR | CloudTrail, GuardDuty, Security Hub | Cloud Audit Logs, Security Command Center |
| Resilience testing | Azure Site Recovery, Chaos Studio | AWS Resilience Hub, Fault Injection Service | Backup and DR Service |
| Compliance tracking | Compliance Manager templates for EU GDPR, NIS2 and DORA | Audit Manager GDPR framework, custom frameworks | Security Command Center compliance, Assured Workloads |

## 6. How to audit

| Area | Test | Evidence |
|---|---|---|
| Records of processing | Compare to discovery scans | RoPA, scan reports |
| Lawful basis | Sample five activities and check basis and notice | RoPA entries, notices |
| Rights requests | Submit a test access request; time it end to end | Ticket, export, timestamps |
| Erasure | Delete a test user. Check backups and processors | Deletion evidence |
| Security (Art. 32) | Encryption, MFA, restore tests | Policy reports, restore report |
| Breach readiness | Tabletop with 72-hour GDPR and 24-hour NIS2 clocks running together | Tabletop notes |
| Transfers | List every non-EU processor and the transfer mechanism | Transfer register |
| DPIA | Check DPIAs exist for high-risk processing and AI tools | DPIAs |
| Third parties (DORA) | Register of ICT contracts complete and current | Register |

## 7. Common findings and fixes

| Finding | Fix |
|---|---|
| Logs and analytics hold personal data nobody listed | Pseudonymise at ingestion, add to RoPA, set retention |
| Data replicated outside the EU by default | Change region settings, update transfer register |
| Rights requests handled by email with no tracking | One intake form and tracker |
| No DPIA for Copilot or other AI tools | Run a DPIA per AI deployment |
| Backups keep erased data forever | Document backup retention and the "put beyond use" approach |
| Vendor list incomplete | Use cloud access security broker discovery to find shadow SaaS |

## Sources

- [Microsoft Learn: Compliance Manager regulations list](https://learn.microsoft.com/purview/compliance-manager-regulations-list)
- GDPR text: Regulation (EU) 2016/679
- NIS2: Directive (EU) 2022/2555
- DORA: Regulation (EU) 2022/2554
