# HIPAA Compliance for Microsoft 365 and Copilot in Healthcare

**Author:** Ayush Pandey
**Last updated:** 13 December 2026
**Region:** United States
**Applies to:** Covered entities (providers, health plans, clearinghouses) and their business associates using Microsoft 365, Azure and Microsoft 365 Copilot.

> Technical guide, not legal advice. Confirm interpretation with your compliance officer or counsel.

---

## 1. The short version

HIPAA asks three things of anyone holding electronic protected health information (ePHI):

1. **Keep it private** (Privacy Rule): use and share PHI only as allowed, and only the minimum necessary.
2. **Keep it secure** (Security Rule): administrative, physical and technical safeguards based on a documented risk analysis.
3. **Report breaches** (Breach Notification Rule): tell affected people, HHS and sometimes the media.

Generative AI like Copilot does not change the rules. It changes the risk: Copilot can surface any file a user already has access to. If permissions are loose, Copilot makes the oversharing visible in seconds.

## 2. What is changing

HHS proposed a major Security Rule update in January 2025. It would make controls such as encryption, multi-factor authentication and network segmentation firm requirements instead of "addressable", require annual penetration tests and tested incident response plans, and require business associates to verify their technical safeguards. As of late 2026, the final rule is listed on the federal regulatory agenda for **July 2027**.

Plan for it now. Most proposed controls are already good practice, and auditors increasingly expect them.

## 3. What has to be met

### 3.1 Security Rule

| Safeguard | Key requirements | Microsoft controls |
|---|---|---|
| **Risk analysis and management** | Accurate, thorough assessment of risks to ePHI; documented risk management plan | Purview Compliance Manager (HIPAA/HITECH template), Defender for Cloud secure score |
| **Workforce security and access management** | Only authorised staff can reach ePHI; prompt removal at exit | Entra ID, access reviews, lifecycle workflows |
| **Security awareness training** | Ongoing training, phishing protection, password management | Defender for Office 365 attack simulation |
| **Incident procedures** | Identify, respond to and document incidents | Defender XDR, Microsoft Sentinel |
| **Contingency plan** | Backups, disaster recovery, emergency mode operation | Microsoft 365 Backup, Azure Backup, Site Recovery |
| **Business associate agreements** | Signed BAA with every vendor touching ePHI | Microsoft BAA through the Product Terms; check which services are in scope |
| **Facility and device controls** | Physical access, workstation security, media disposal | Intune compliance policies, BitLocker, remote wipe |
| **Access control** | Unique user IDs, emergency access, automatic logoff, encryption | Entra ID, Conditional Access, session controls |
| **Audit controls** | Record and examine activity in systems holding ePHI | Purview Audit (Standard or Premium), Sentinel |
| **Integrity** | Protect ePHI from improper change or destruction | Retention labels, immutable storage, versioning |
| **Authentication** | Verify that a person is who they claim | MFA through Conditional Access, phishing-resistant methods |
| **Transmission security** | Protect ePHI in transit | TLS, Purview Message Encryption, DLP |

### 3.2 Privacy Rule points that affect IT

- **Minimum necessary:** users should see only the PHI their job needs. This is the rule Copilot tests hardest.
- **Patient right of access:** be able to find and export a patient's records within 30 days (one 30-day extension allowed).
- **Accounting of disclosures:** keep records of certain disclosures.

### 3.3 Breach Notification Rule

| Breach size | Who to tell | When |
|---|---|---|
| Any breach of unsecured PHI | Each affected individual | Without unreasonable delay, no later than 60 days after discovery |
| 500 or more residents of a state or jurisdiction | Prominent media outlets there | Same 60-day limit |
| 500 or more people | HHS | Same 60-day limit |
| Fewer than 500 people | HHS | Within 60 days after the end of the calendar year |

PHI encrypted to HHS guidance standards is not "unsecured". Encryption can turn a reportable breach into a non-event. That is the strongest argument for encrypting everything.

## 4. Getting Microsoft 365 Copilot ready for PHI

### Step 1: Confirm the contract

- Make sure the Microsoft BAA covers your tenant and that Microsoft 365 Copilot is listed as in scope in the current Product Terms and service documentation.
- Check any plugins, connectors or agents. A third-party connector can send data outside the BAA.

### Step 2: Fix oversharing before switching Copilot on

- Run a SharePoint and OneDrive oversharing assessment (Purview DSPM for AI, SharePoint Advanced Management data access governance reports).
- Remove "Everyone except external users" access from sites holding PHI.
- Turn off or limit organisation-wide sharing links.
- Use restricted SharePoint search or restricted content discovery for sensitive sites during the rollout.

### Step 3: Label PHI

- Create sensitivity labels such as **PHI - Confidential** with encryption.
- Auto-label using sensitive information types (US Social Security number, medical terms, DEA number, health plan numbers) and trainable classifiers.
- Copilot respects labels: if encryption is applied, a user needs the **VIEW** and **EXTRACT** usage rights for Copilot to use the content. New content Copilot creates inherits the label.

### Step 4: Add DLP for Copilot

- Use the **Microsoft 365 Copilot and Copilot Chat** DLP location to stop Copilot processing prompts with sensitive information types or files with chosen labels.
- Keep standard DLP on Exchange, SharePoint, OneDrive, Teams and endpoints.

### Step 5: Audit, retain and investigate

- Copilot prompts and responses go into the unified audit log, including referenced files and their labels.
- Set retention for **Microsoft Copilot experiences** to match your record policy.
- Use eDiscovery to search Copilot activity for investigations and legal holds.
- Turn on Insider Risk Management's **Risky AI usage** template and Communication Compliance for AI interactions.

### Step 6: Pilot, then expand

- Pilot with a small group in a low-risk department.
- Review DSPM for AI reports and DLP alerts weekly during the pilot.
- Expand by department once oversharing findings are closed.

## 5. How to audit

| Control | Test | Evidence |
|---|---|---|
| Risk analysis | Is it current (reviewed within 12 months) and does it include Copilot? | Risk analysis document |
| BAA | Does it cover every service handling ePHI? | Signed BAA, service list |
| Oversharing | Sample 20 PHI sites. Who has access? | Data access governance report |
| Labels | Sample PHI documents. Are they labelled and encrypted? | Content explorer export |
| DLP | Try sharing test PHI externally and pasting it into a Copilot prompt. | DLP alert and block event |
| MFA | Are there accounts without MFA or exempt from Conditional Access? | Entra sign-in and policy report |
| Audit logs | Can you pull a Copilot interaction from 6 months ago? | Audit search result |
| Backup | Restore a test mailbox and site. Time it. | Restore report |
| Incident response | Tabletop a Copilot data exposure scenario. | Tabletop notes |
| Patient access | Find and export one test patient's records. Time it. | eDiscovery case |

## 6. Common findings and fixes

| Finding | Fix |
|---|---|
| PHI sites open to the whole organisation | Remove broad groups, apply site-level sensitivity labels, review owners |
| Copilot summarising PHI for users who should not see it | Fix permissions first. Then add DLP for Copilot on PHI labels |
| No labels on legacy PHI | Auto-labelling simulation, then enforcement |
| Audit retention too short for investigations | Purview Audit (Premium) or export to Sentinel with longer retention |
| Third-party Copilot connectors without a BAA | Block the connector until the vendor signs |
| Risk analysis does not mention AI | Update it, with a section per AI tool |

## 7. My work on this

I have worked on HIPAA-aligned Microsoft 365 Copilot deployments for a US healthcare client, covering Purview labelling, DLP, retention and Copilot administration. Client names and tenant details are left out of this guide.

## Sources

- [Fierce Healthcare: HIPAA Security Rule overhaul pushed to July 2027](https://www.fiercehealthcare.com/health-tech/feds-push-back-hipaa-security-rule-overhaul-july-2027)
- [Microsoft Learn: Purview protections for Microsoft 365 Copilot](https://learn.microsoft.com/en-us/purview/ai-m365-copilot)
- [Microsoft Learn: Purview protections for generative AI apps](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview)
- [Microsoft Learn: Compliance Manager regulations list](https://learn.microsoft.com/purview/compliance-manager-regulations-list)
