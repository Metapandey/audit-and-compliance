# DPDP Act Compliance: A Practical Guide for Cloud and On-Premises Environments

**Author:** Ayush Pandey
**Last updated:** 13 December 2026
**Scope:** India's Digital Personal Data Protection Act, 2023 and the DPDP Rules, 2025, applied to Microsoft, AWS, Google Cloud and on-premises infrastructure.

> This is a technical guide written by an engineer, not legal advice. Use it to plan and build controls. Confirm legal interpretation with a qualified privacy lawyer before you rely on it.

---

## Contents

1. [Why this matters now](#1-why-this-matters-now)
2. [Who the law applies to](#2-who-the-law-applies-to)
3. [What has to be met](#3-what-has-to-be-met)
4. [How to become compliant, step by step](#4-how-to-become-compliant-step-by-step)
5. [Finding personal data](#5-finding-personal-data)
6. [Tools by cloud: Microsoft, AWS and Google](#6-tools-by-cloud-microsoft-aws-and-google)
7. [On-premises data](#7-on-premises-data)
8. [How to audit DPDP compliance](#8-how-to-audit-dpdp-compliance)
9. [How to fix what the audit finds](#9-how-to-fix-what-the-audit-finds)
10. [Breach response runbook](#10-breach-response-runbook)
11. [A plan for the months left](#11-a-plan-for-the-months-left)
12. [Sources](#12-sources)

---

## 1. Why this matters now

The DPDP Rules were notified on 13 November 2025. They come into force in three phases:

| Phase | When | What comes into force |
|---|---|---|
| 1 | 13 November 2025 | Rules 1, 2 and 17 to 21. The Data Protection Board is set up and can take complaints. |
| 2 | 13 November 2026 (12 months) | Rule 4. Consent Managers can register and operate. |
| 3 | **13 May 2027 (18 months)** | Rules 3, 5 to 16, 22 and 23. Notice, security, breach reporting, erasure, children's data, Significant Data Fiduciary duties, rights and grievances. |

So the real deadline for most companies is **13 May 2027**. After that date, every substantive obligation applies.

The penalties under the Act's Schedule are large:

| Failure | Maximum penalty |
|---|---|
| Not taking reasonable security safeguards to prevent a breach | ₹250 crore |
| Not notifying the Board and affected people of a breach | ₹200 crore |
| Breaking the rules on children's data | ₹200 crore |
| Breaking the extra duties of a Significant Data Fiduciary | ₹150 crore |
| Any other breach of the Act or Rules | ₹50 crore |

The biggest penalty is for weak security. That is an engineering problem, not a legal one.

---

## 2. Who the law applies to

**It applies to** digital personal data processed in India, and to processing outside India if it relates to offering goods or services to people in India. Personal data collected on paper and later digitised is also covered.

**Key roles:**

| Term | Meaning | Cloud equivalent |
|---|---|---|
| Data Principal | The person the data is about. For a child, this includes the parent. | Your customer, employee or user |
| Data Fiduciary | The organisation that decides why and how data is processed. | Your company |
| Data Processor | Processes data on behalf of the Fiduciary. | Your SaaS vendors, cloud providers, outsourced support |
| Significant Data Fiduciary (SDF) | A Fiduciary the government names because of volume, sensitivity or risk. Extra duties apply. | Large banks, platforms, telecoms (as notified) |
| Consent Manager | A registered Indian company that lets people give, manage and withdraw consent across services. | A consent platform you integrate with |

**Important:** the Fiduciary stays responsible even when a Processor does the work. If your vendor leaks data, the penalty can still land on you.

---

## 3. What has to be met

This is the checklist. Each line is something an auditor will ask you to prove.

### 3.1 Lawful basis and notice

| Requirement | Source | What it means in practice |
|---|---|---|
| Process personal data only with consent or for a "legitimate use" | Act s.4, s.6, s.7 | Every data flow needs a recorded basis. |
| Give a clear, standalone notice | Act s.5, Rule 3 | Itemised list of personal data, specific purpose, the services it enables, how to withdraw consent, how to use rights, how to complain to the Board. Not buried in terms of service. |
| Consent must be free, specific, informed, unconditional and unambiguous | Act s.6 | No pre-ticked boxes. No bundled consent. |
| Withdrawing consent must be as easy as giving it | Act s.6, Rule 3 | A working withdraw link or button, and back-end systems that actually stop processing. |

### 3.2 Security and breach

| Requirement | Source | What it means in practice |
|---|---|---|
| Reasonable security safeguards | Act s.8(5), Rule 6 | At least: encryption, obfuscation, masking or tokenisation; access control; logging and monitoring to detect unauthorised access; backups and continuity; and security terms in processor contracts. |
| Keep logs for at least one year | Rule 6, Rule 8 | Access logs, processing logs and traffic data, kept for a minimum of one year. |
| Tell affected people about a breach without delay | Act s.8(6), Rule 7 | Plain language: what happened, when, likely impact, what you are doing, who to contact. |
| Tell the Board about a breach | Act s.8(6), Rule 7 | An initial report without delay, then a detailed report within 72 hours: nature, extent, timing, location, likely impact, steps taken, and findings on cause. |

### 3.3 Retention and erasure

| Requirement | Source | What it means in practice |
|---|---|---|
| Erase data when the purpose is served or consent is withdrawn | Act s.8(7) | Retention rules per data type, and deletion that reaches backups and processors. |
| Sector time limits for certain large platforms | Rule 8, Third Schedule | For listed classes (for example large e-commerce, gaming and social media platforms), erase after three years of inactivity unless law requires otherwise. |
| Warn before erasing | Rule 8 | Notify the person at least 48 hours before erasure under the time limit. |

### 3.4 Rights and grievances

| Requirement | Source | What it means in practice |
|---|---|---|
| Right to a summary of data and processing | Act s.11 | Be able to tell a person what data you hold and who you shared it with. |
| Right to correct, complete, update and erase | Act s.12 | A request process that reaches every system holding that person's data. |
| Grievance redressal | Act s.13, Rule 14 | Publish how to raise a grievance. Resolve within 90 days at most. |
| Right to nominate | Act s.14 | Allow a nominee to act if the person dies or cannot act. |
| Publish a contact person | Act s.8(9), Rule 9 | A DPO or named contact, shown on your website or app and in responses. |

### 3.5 Children and persons with disability

| Requirement | Source | What it means in practice |
|---|---|---|
| Verifiable parental consent for anyone under 18 | Act s.9, Rule 10 | Verify the parent's identity and age using reliable details you hold or a government-backed token such as DigiLocker. Self-declaration alone is not enough. |
| No tracking, behavioural monitoring or targeted ads directed at children | Act s.9 | Turn off ad and behaviour tracking for child accounts, subject to notified exemptions. |
| Verified guardian consent for persons with disability | Rule 11 | Check the guardian's legal appointment before processing. |

### 3.6 Significant Data Fiduciaries only

| Requirement | Source | What it means in practice |
|---|---|---|
| Appoint a DPO based in India | Act s.10 | Reports to the board of directors. |
| Appoint an independent data auditor | Act s.10 | External audit of DPDP compliance. |
| Annual Data Protection Impact Assessment and audit | Act s.10, Rule 13 | Done every 12 months, with key findings reported to the Board. |
| Due diligence on algorithms | Rule 13 | Check that software, including AI models, does not put people's rights at risk. |
| Restrictions on specified data | Rule 13 | Some categories may need to stay in India, as the government specifies. |

### 3.7 Processors and transfers

| Requirement | Source | What it means in practice |
|---|---|---|
| Use processors only under a valid contract | Act s.8(2) | Contracts must pass down security, breach support, deletion, log retention and cooperation duties. |
| Transfers outside India | Act s.16, Rule 15 | Allowed, except to countries the government restricts, and subject to conditions it may set. Track where every dataset lives. |

### 3.8 Other reporting you must not forget

DPDP breach reporting is in addition to the CERT-In Directions of April 2022, which require cyber incidents to be reported to CERT-In within 6 hours of noticing them. One incident can trigger both clocks.

---

## 4. How to become compliant, step by step

Most companies fail at DPDP for one reason: they write a privacy policy before they know where their data is. Do it in this order.

### Step 1: Decide who owns it

- Name an executive sponsor and a privacy lead (DPO if you are an SDF).
- Form a small working group: IT, security, legal, HR, product, customer support.
- Decide whether you are likely to be named an SDF. If yes, budget for an independent auditor now.

### Step 2: Find the data (discovery)

- List every system that touches personal data: cloud, SaaS, on-premises, endpoints, paper that gets scanned.
- Run automated scans for Indian personal data (Aadhaar, PAN, phone numbers, addresses, bank details, health data) across all of them.
- Interview owners for systems scanners cannot reach.

Section 5 covers how to do this.

### Step 3: Build the Record of Processing

For each processing activity, record:

| Field | Example |
|---|---|
| Activity | Customer onboarding |
| Data categories | Name, phone, email, PAN, address |
| Data Principals | Customers, including minors? |
| Lawful basis | Consent / legitimate use (which one) |
| Purpose | Account creation, KYC |
| Systems | Salesforce, Azure SQL, S3 bucket `kyc-docs` |
| Processors | KYC vendor, cloud provider |
| Location | AWS ap-south-1, Azure Central India |
| Retention | 5 years after account closure (state the legal reason) |
| Security controls | Encryption, RBAC, logging |

DPDP does not use the GDPR term "Record of Processing Activities", but you cannot answer a rights request, a breach report or an audit without it.

### Step 4: Gap assessment

Compare what you found against Section 3 of this guide. Score every requirement:

- **Met:** a control exists and there is evidence.
- **Partly met:** a control exists but has gaps or no evidence.
- **Not met:** no control.

Rank gaps by risk: start with security safeguards and breach reporting (the ₹250 crore and ₹200 crore items), then children's data, then rights and retention.

### Step 5: Fix notices and consent

- Rewrite notices per Rule 3. Make them standalone and itemised.
- Build consent capture that records who consented, to what, when, and which notice version.
- Make withdrawal work end to end. Test that the systems actually stop processing.
- Decide whether to integrate with a registered Consent Manager.

### Step 6: Put the technical controls in place

- Classify and label personal data.
- Encrypt at rest and in transit. Use customer-managed keys for sensitive stores.
- Enforce least-privilege access, MFA and privileged access management.
- Turn on logging everywhere personal data lives, and keep logs for at least one year.
- Deploy DLP for email, endpoints, file shares and cloud storage.
- Set retention and deletion policies per data type.

Section 6 maps each control to Microsoft, AWS and Google tools.

### Step 7: Build the rights request process

- One intake channel (web form, email, app) that logs every request.
- Identity verification for the requester.
- A search process that covers every system in the Record of Processing.
- A tracker that proves you answered within the time limit (90 days at most for grievances).

### Step 8: Prepare for breaches

- Write the breach runbook (Section 10).
- Pre-draft notice templates for individuals, the Board and CERT-In.
- Run a tabletop exercise before May 2027.

### Step 9: Fix vendor contracts

- List every processor.
- Add DPDP clauses: security, breach notice to you, deletion or return of data, log retention, audit rights.
- Remove vendors who cannot comply.

### Step 10: Train people and keep monitoring

- Train staff who handle personal data, especially support and HR.
- Monitor controls continuously, not once a year.
- Re-audit at least yearly, and after any major change.

---

## 5. Finding personal data

You cannot protect data you have not found. Discovery has three parts.

### 5.1 Define what to look for

Build a list of Indian sensitive information types:

| Data | How to detect it |
|---|---|
| Aadhaar number | 12 digits, does not start with 0 or 1, Verhoeff checksum |
| PAN | 5 letters, 4 digits, 1 letter (for example `ABCDE1234F`) |
| Indian mobile number | 10 digits starting 6 to 9, often with +91 |
| Passport, voter ID, driving licence | Pattern plus nearby keywords |
| Bank account and IFSC | IFSC is 4 letters, 0, then 6 characters |
| UPI ID | `name@bank` style handles |
| Health records | Keywords, document templates, trainable classifiers |
| Children's data | Date of birth fields, school records, age fields |

Microsoft Purview and Google Sensitive Data Protection already include built-in detectors for some Indian identifiers such as Aadhaar and PAN. Check each tool's current list, and add custom patterns for the rest.

### 5.2 Scan every place data lives

- **Structured data:** databases, data warehouses, CRMs.
- **Unstructured data:** file shares, SharePoint, OneDrive, Google Drive, S3, email.
- **Logs and backups:** personal data often hides in application logs and old backups.
- **Endpoints:** downloads folders and local Excel exports.
- **Shadow IT:** personal Google Drives, WhatsApp exports, unknown SaaS. Use a cloud access security broker (Microsoft Defender for Cloud Apps, for example) to find them.

### 5.3 Turn the findings into decisions

For every location found:

1. Is there a lawful basis and a purpose? If not, delete it.
2. Is it past its retention period? If yes, delete it.
3. Is it protected? If not, encrypt, restrict access and label it.
4. Is it recorded in the Record of Processing? If not, add it.

---

## 6. Tools by cloud: Microsoft, AWS and Google

This section only covers native tools from the three main cloud providers. Third-party privacy platforms exist, but most companies can cover a large part of DPDP with what they already pay for.

### 6.1 Requirement to tool map

| DPDP need | Microsoft | AWS | Google Cloud and Workspace |
|---|---|---|---|
| **Find personal data** | Purview Data Map, Purview Information Protection (sensitive info types, auto-labelling), Purview content explorer | Amazon Macie (S3) | Sensitive Data Protection (discovery and inspection for BigQuery, Cloud SQL, Cloud Storage) |
| **Classify and label** | Purview sensitivity labels | Resource tags, Macie findings | Data Catalog / Dataplex tags, Workspace Drive labels |
| **Prevent leaks (DLP)** | Purview DLP for Exchange, SharePoint, OneDrive, Teams, endpoints | Macie alerts, S3 Block Public Access, VPC endpoints and policies | Sensitive Data Protection de-identification, Workspace DLP for Gmail and Drive |
| **Encryption** | Azure Key Vault, customer-managed keys, Purview Customer Key | AWS KMS, CloudHSM | Cloud KMS, Cloud HSM, Cloud External Key Manager |
| **Masking and tokenisation** | Azure SQL Dynamic Data Masking, Always Encrypted | Macie plus Glue or Lambda transforms | Sensitive Data Protection de-identification (masking, tokenisation, format-preserving encryption) |
| **Access control** | Entra ID, Conditional Access, Privileged Identity Management | IAM, IAM Identity Center, IAM Access Analyzer | Cloud IAM, IAM Recommender, Workspace admin roles |
| **Logging (1 year minimum)** | Purview Audit, Azure Monitor, Log Analytics retention settings | CloudTrail (with S3 archive), CloudWatch Logs | Cloud Audit Logs, Log buckets with custom retention |
| **Monitoring and detection** | Microsoft Sentinel, Defender XDR, Defender for Cloud | GuardDuty, Security Hub, Detective | Security Command Center, Google Security Operations |
| **Retention and deletion** | Purview Data Lifecycle Management, retention labels | S3 Lifecycle rules, AWS Backup retention | Object Lifecycle Management, Google Vault retention rules |
| **Rights requests (find a person's data)** | Microsoft Priva Subject Rights Requests, Purview eDiscovery | Macie and Athena queries across S3; custom search | Google Vault search, BigQuery queries with SDP |
| **Compliance posture and audit evidence** | Purview Compliance Manager (has an *India Digital Personal Data Protection Act* regulation template), Defender for Cloud regulatory compliance | AWS Audit Manager (custom DPDP framework), AWS Config conformance packs, AWS Artifact | Security Command Center compliance view, Assured Workloads, Compliance Reports Manager |
| **Breach investigation** | Sentinel, Defender XDR, Purview Audit (Premium) | Detective, CloudTrail Lake, GuardDuty | Security Operations, Security Command Center |
| **Data residency** | Azure India regions (Central, South, West India) | Mumbai and Hyderabad regions | Mumbai and Delhi regions |

### 6.2 Microsoft (Microsoft 365 and Azure)

**Strongest area:** unstructured data in Microsoft 365 and day-to-day DLP.

- **Purview Compliance Manager** includes an *India Digital Personal Data Protection Act* template. It is a premium template. E5 customers can use three premium templates at no extra cost. Use it to track controls, assign improvement actions and store evidence.
- **Purview Information Protection** finds Aadhaar, PAN and other sensitive types, then applies sensitivity labels automatically.
- **Purview DLP** stops personal data leaving by email, Teams, SharePoint sharing, USB or upload from endpoints.
- **Purview Data Map** scans Azure SQL, Azure Storage and other sources, and can also scan some AWS and on-premises sources.
- **Purview Data Lifecycle Management** applies retention and deletion rules.
- **Microsoft Priva Subject Rights Requests** helps find one person's data across Microsoft 365 and manage the request through review and export.
- **Defender for Cloud** gives security posture across Azure, AWS and GCP, with regulatory compliance dashboards.
- **Microsoft Sentinel** collects logs from all three clouds and on-premises, and can keep them for a year or more.

### 6.3 AWS

**Strongest area:** infrastructure controls and logging. Weaker on unstructured personal data outside S3.

- **Amazon Macie** discovers personal data in S3 buckets. It does not scan databases directly. For RDS or DynamoDB, export samples to S3 for scanning or use custom queries.
- **AWS Config** with conformance packs checks encryption, public access, logging and backup settings continuously.
- **AWS Audit Manager** collects evidence automatically. I could not find a ready-made DPDP framework, so build a custom framework from Section 3 of this guide and map AWS Config rules to it.
- **AWS CloudTrail** records API activity. Send it to an S3 bucket with Object Lock and a lifecycle rule of at least one year.
- **AWS Security Hub** brings findings from GuardDuty, Macie, Inspector and Config into one place.
- **AWS KMS** handles encryption keys. Use customer-managed keys for buckets and databases with personal data.
- **AWS Artifact** gives you AWS's own audit reports, which you need as evidence for the infrastructure layer.

### 6.4 Google Cloud and Google Workspace

**Strongest area:** de-identification and data warehouse scanning.

- **Sensitive Data Protection** (formerly Cloud DLP) discovers and profiles personal data in BigQuery, Cloud SQL and Cloud Storage. It can mask, tokenise or pseudonymise data before it is used for analytics or AI.
- **Security Command Center** gives posture, misconfiguration and threat findings, with compliance mapping to common frameworks.
- **Cloud Audit Logs** with log buckets set to keep data for at least 365 days.
- **Cloud KMS** for encryption keys, with Cloud External Key Manager if you need to hold keys outside Google.
- **Google Workspace DLP** scans Gmail and Drive for Aadhaar, PAN and custom patterns.
- **Google Vault** handles retention and search across Workspace, useful for rights requests.

### 6.5 If you run more than one cloud

Pick one place for the overall picture. Common options:

- **Microsoft-heavy companies:** Purview Compliance Manager for control tracking, Defender for Cloud for multicloud posture, Sentinel for all logs.
- **AWS-heavy companies:** Security Hub and Audit Manager as the centre, with Macie for S3.
- **Google-heavy companies:** Security Command Center and Security Operations as the centre.

Whatever you pick, keep **one** Record of Processing and **one** rights request tracker. Splitting those across tools is how requests get missed.

---

## 7. On-premises data

The DPDP Act does not care where data sits. A file server in your office has the same duties as an S3 bucket. On-premises is often the weakest area because nobody has scanned it in years.

### 7.1 Where to look

- Windows file servers and NAS shares
- SharePoint Server
- On-premises SQL Server, Oracle, MySQL and SAP
- Exchange Server mailboxes and PST files
- HR and payroll systems
- CCTV footage and visitor logs (these are personal data too)
- Backup tapes and disk backups
- Scanned paper records

### 7.2 Using cloud tools on on-premises data

All three providers can reach on-premises systems.

| Need | Microsoft | AWS | Google |
|---|---|---|---|
| Scan file shares | **Purview Information Protection scanner** (installed on a Windows server; scans SMB shares and SharePoint Server, applies labels) | No native on-premises file scanner. Copy samples to S3 and use Macie, or use DataSync for a migration-and-scan approach. | **Sensitive Data Protection hybrid jobs** (send content from on-premises systems to the API for inspection) |
| Scan databases | **Purview Data Map** with a self-hosted integration runtime (SQL Server, Oracle, SAP and others) | Export to S3 and scan with Macie, or use Glue with custom classifiers | Sensitive Data Protection hybrid jobs |
| Protect endpoints | **Purview Endpoint DLP** on Windows and macOS devices | Not native | Chrome Enterprise data controls |
| Manage and patch servers | **Azure Arc** with Azure Update Manager and Machine Configuration | **AWS Systems Manager** hybrid nodes | Google Distributed Cloud (for some setups) |
| Server security | **Defender for Servers** through Azure Arc | Systems Manager Patch Manager and Compliance for hybrid nodes | Security Command Center with partner agents |
| Collect logs centrally | **Microsoft Sentinel** with the Azure Monitor Agent | CloudWatch agent to CloudWatch Logs | Google Security Operations forwarders |

### 7.3 How to run compliance and audit on-premises

1. **Inventory:** list every server, database and share. Azure Arc or Systems Manager makes this easier because the servers show up next to your cloud resources.
2. **Scan:** run the Purview scanner on file shares in discovery mode first (report only). Run Data Map scans on databases. Review results with each data owner.
3. **Label and protect:** move from discovery to enforcement. Apply labels, remove "Everyone" and "Domain Users" permissions from shares that hold personal data, and encrypt databases (SQL Server TDE, Oracle TDE).
4. **Log:** turn on file access auditing on Windows (Object Access auditing) and database auditing (SQL Server Audit). Forward to your SIEM. Keep for at least one year.
5. **Retain and delete:** set retention on file shares and databases. Old HR files and ex-customer records are usually the biggest risk.
6. **Back up safely:** encrypt backups and record where they are. Deletion requests must reach backups within your retention cycle, and you must be able to explain how.
7. **Physical security:** lock server rooms, control CCTV access and shred paper. Rule 6 security covers this.
8. **Audit:** use the same checklist as cloud (Section 8). Take evidence as screenshots, exported scan reports, permission reports and log samples.

---

## 8. How to audit DPDP compliance

An audit answers one question: can you **prove** each requirement is met? Saying "we have a policy" is not proof.

### 8.1 Audit approach

1. **Scope:** list the systems, business units and processing activities in scope.
2. **Criteria:** use Section 3 as the control list. Microsoft Compliance Manager's DPDP template, or a custom AWS Audit Manager framework, can hold it.
3. **Evidence:** collect it automatically where possible (Config rules, Compliance Manager actions, Security Hub findings), and manually for the rest.
4. **Testing:** test controls, don't just read documents. Submit a test rights request. Withdraw a test consent. Check a sample of deleted records.
5. **Report:** rate each control Met, Partly met or Not met, with a risk rating and an owner for each gap.

### 8.2 Control tests and evidence

| Area | Test | Evidence to collect |
|---|---|---|
| Notice | Read every live notice. Check it against Rule 3 contents. | Screenshots and versions of each notice |
| Consent | Create a test user. Give and withdraw consent. Check downstream systems stop processing. | Consent log entries, system logs showing processing stopped |
| Discovery | Compare scan results with the Record of Processing. Look for data in places not on the list. | Scan reports (Purview, Macie, SDP), Record of Processing |
| Encryption | Check every store of personal data is encrypted at rest and in transit. | Config or Policy compliance report, Key Vault or KMS key list |
| Access | Review who can read personal data stores. Check for stale accounts and broad groups. | Access review exports, PIM or IAM Access Analyzer reports |
| Logging | Check logging is on and retention is at least 365 days. Pull a log from 11 months ago. | Log settings, a sample old log record |
| Monitoring | Trigger a test alert (for example a mass download). Check it reaches the SOC. | Alert ticket and timestamps |
| Breach readiness | Run a tabletop. Time how long it takes to get the 72-hour report ready. | Tabletop report, draft notices |
| Rights requests | Submit a test access and erasure request. Check every system is covered. | Request ticket, search results, deletion proof |
| Grievances | Check the published grievance route works. Check the response time. | Grievance log with dates |
| Retention | Sample records past their retention date. They should not exist. | Query results, lifecycle policy settings |
| Children | Test sign-up as a minor. Check parental verification and that ad tracking is off. | Test account flow screenshots, tracking configuration |
| Processors | Sample vendor contracts for DPDP clauses. | Contract extracts, vendor list |
| Cross-border | Check where each dataset is stored. Check against any restricted countries. | Region reports from each cloud |
| SDF only | Check the DPIA is less than 12 months old and the independent audit happened. | DPIA, audit report, Board submission |

### 8.3 How often

- **Continuous:** encryption, logging, public access and access drift, through Config, Policy and Security Hub or Defender for Cloud.
- **Quarterly:** access reviews, sample rights requests, DLP incident review.
- **Yearly:** full audit and, for SDFs, DPIA plus independent audit.
- **After any major change:** a new product, a new vendor, a migration or a breach.

---

## 9. How to fix what the audit finds

Common findings and how to fix them:

| Finding | Fix | Tool examples |
|---|---|---|
| Personal data found where nobody expected it | Delete it if not needed. Otherwise move it to a protected store, label it and add it to the Record of Processing. | Purview content explorer, Macie, SDP |
| Public or over-shared storage | Remove public access. Replace "everyone" links with named access. | S3 Block Public Access, SharePoint sharing settings, GCS uniform access |
| Unencrypted database or bucket | Turn on encryption with managed or customer-managed keys. | TDE, KMS, Cloud KMS |
| Logs kept for less than a year | Change retention settings. Archive to low-cost storage. | Log Analytics archive, S3 Glacier, GCS Archive |
| No retention rules | Define retention per data type, then apply lifecycle policies. | Purview retention, S3 Lifecycle, GCS Lifecycle |
| Rights requests take too long | Use one tracker and pre-built searches across systems. | Priva SRR, Vault, saved queries |
| Withdrawal does not stop processing | Connect the consent store to marketing, analytics and CRM through an API or event. | Event Grid, EventBridge, Pub/Sub |
| Vendor contracts missing DPDP terms | Add an addendum. Replace vendors who refuse. | Contract process |
| Personal data in logs and test environments | Mask or tokenise before data leaves production. | Dynamic Data Masking, SDP de-identification |
| Too many admins | Move to just-in-time access and review monthly. | Entra PIM, IAM Identity Center, IAM Recommender |
| No breach runbook | Write it (Section 10) and test it. | Sentinel, Security Hub, SecOps playbooks |

Fix in risk order: security and breach items first, then children's data, then rights, retention and notices.

---

## 10. Breach response runbook

One incident can start two clocks: **6 hours for CERT-In** and **72 hours for the detailed report to the Data Protection Board**, plus telling affected people without delay.

| Time | Action |
|---|---|
| 0 hours | Detect and confirm. Open an incident. Start the timeline log. |
| Within 1 hour | Contain: disable accounts, rotate keys, block access, isolate systems. Preserve logs and evidence. |
| Within 6 hours | Report to CERT-In if it is a reportable cyber incident. |
| As soon as possible | Initial notice to the Data Protection Board. Begin notices to affected people. |
| Within 72 hours | Detailed report to the Board: nature, extent, timing, location, likely impact, steps taken, cause findings so far. |
| After | Root cause analysis. Fix gaps. Update the runbook. Brief leadership. |

**What makes this possible:** logs kept for a year, a Record of Processing that tells you whose data sat in the affected system, and pre-written notice templates. Without those, 72 hours is not enough.

---

## 11. A plan for the months left

As of December 2026 there are about five months until 13 May 2027.

| Month | Focus |
|---|---|
| December | Assign owners. Start discovery scans in report-only mode. List all processors. |
| January | Finish the Record of Processing. Run the gap assessment. Set up Compliance Manager or Audit Manager tracking. |
| February | Encryption, access cleanup and logging retention. Fix public and over-shared data. |
| March | New notices and consent flows. Rights request process and tracker. Vendor contract addenda. |
| April | DLP in enforcement mode. Retention and deletion policies live. Breach tabletop. Internal audit. |
| May (before the 13th) | Close the remaining high-risk gaps. Record what is still open, with a dated plan. |

Five months is tight. Companies that have not started should focus on the items with the biggest penalties first: security safeguards, breach reporting and children's data.

---

## 12. Sources

- [PIB: DPDP Rules, 2025 notified (backgrounder)](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf)
- [Bar and Bench: MeitY notifies final DPDP Rules 2025](https://www.barandbench.com/view-point/meity-notifies-final-digital-personal-data-protection-rules-2025)
- [The Leaflet: A detailed reading of the DPDP Rules 2025](https://theleaflet.in/amp/story/explainer/indias-new-digital-personal-data-protection-rules-2025-a-detailed-reading)
- [Cyril Amarchand Mangaldas: client alert on the DPDP Rules](https://www.cyrilshroff.com/wp-content/uploads/2025/11/Client-Alert-DPDP-Rules-Nov-2025.pdf)
- [Legal500: The privacy timer starts now, the 18 month countdown](https://www.legal500.com/firms/237811-saga-legal/c-india/news-and-developments/the-privacy-timer-starts-now-analysing-the-dpdp-rules-and-its-18-month-countdown)
- [Microsoft Learn: Compliance Manager regulations list](https://learn.microsoft.com/purview/compliance-manager-regulations-list)
- [Microsoft Priva Subject Rights Requests](https://microsoft.com/security/business/privacy/microsoft-priva-subject-rights-requests)
- [AWS: India data protection](https://aws.amazon.com/compliance/india-data-protection/)
- [Google Cloud: Sensitive Data Protection hybrid jobs](https://docs.cloud.google.com/sensitive-data-protection/docs/concepts-hybrid-jobs)
---

*Feedback and corrections are welcome. Open an issue or a pull request.*
