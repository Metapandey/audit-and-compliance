# GLBA and US Financial Data Protection on Microsoft 365 and Azure

**Author:** Ayush Pandey
**Last updated:** 13 December 2026
**Region:** United States
**Applies to:** Banks, credit unions, lenders, brokers, insurers, tax preparers and other financial institutions, plus their IT service providers.

> Technical guide, not legal advice. Your regulator and counsel decide which rules apply to you.

---

## 1. Which rules apply

The Gramm-Leach-Bliley Act (GLBA) protects customers' nonpublic personal information (NPI). Different regulators enforce it:

| Organisation type | Security rule | Regulator |
|---|---|---|
| Non-bank financial institutions (lenders, mortgage brokers, tax preparers, auto dealers that finance, fintechs) | **FTC Safeguards Rule** (16 CFR Part 314) | FTC |
| Banks and credit unions | Interagency Guidelines for Safeguarding Customer Information | OCC, FDIC, Federal Reserve, NCUA |
| Broker-dealers, investment advisers | **Regulation S-P** | SEC |
| New York regulated entities | **23 NYCRR Part 500** (Cybersecurity Requirements) | NYDFS |

Most also need GLBA privacy notices (Regulation P) and often SOC 2 reports for their customers.

## 2. FTC Safeguards Rule: what has to be met

The amended rule requires a written information security programme with these elements:

| Element | What it means | Microsoft controls |
|---|---|---|
| **Qualified Individual** | One named person runs the programme | n/a (people) |
| **Written risk assessment** | Identify risks to customer information, with criteria | Compliance Manager, Defender for Cloud |
| **Access controls** | Least privilege, regular review | Entra ID, PIM, access reviews |
| **Data and system inventory** | Know where customer data and systems are | Purview Data Map, Defender for Cloud inventory |
| **Encryption** | In transit and at rest, or approved compensating controls | Key Vault, TDE, BitLocker, Purview Message Encryption |
| **Secure development** | Secure practices for in-house apps | GitHub Advanced Security, Defender for DevOps |
| **Multi-factor authentication** | For anyone accessing any information system | Conditional Access |
| **Secure disposal** | Dispose of customer information no later than 2 years after last use, unless needed or required | Purview retention and disposition |
| **Change management** | Controlled changes | Azure Policy, change tracking |
| **Monitoring and logging** | Monitor and log authorised user activity, detect unauthorised access | Purview Audit, Sentinel, Defender XDR |
| **Testing** | Continuous monitoring, or annual penetration test plus vulnerability assessments at least every 6 months | Defender Vulnerability Management |
| **Training** | Security awareness for staff | Attack simulation training |
| **Service provider oversight** | Select, contract and periodically assess vendors | Vendor risk process |
| **Incident response plan** | Written plan | Sentinel playbooks |
| **Report to the board** | Qualified Individual reports in writing at least yearly | Compliance Manager reports |

### Breach notice to the FTC

Since May 2024, non-bank financial institutions must notify the FTC **within 30 days** of discovering a "notification event" involving unencrypted information of **500 or more consumers**.

### Other notice rules to track

- **SEC Regulation S-P** (amended 2024): covered firms need an incident response programme and must notify affected customers within 30 days of becoming aware of unauthorised access to sensitive customer information. Compliance dates fell in December 2025 (larger entities) and June 2026 (smaller entities).
- **NYDFS Part 500:** notify NYDFS within 72 hours of a determination that a cybersecurity event has occurred, plus annual certification of compliance.
- **State breach laws:** every US state has one. Timelines and triggers differ.

## 3. Data protection with Microsoft Purview

### 3.1 Find NPI

- Use sensitive information types: US Social Security number, US bank account number, ABA routing number, credit card number, US driver's licence, ITIN.
- Add custom types for internal account formats and loan numbers.
- Run auto-labelling in simulation mode first to see volumes.

### 3.2 Label and protect

| Label | Use | Protection |
|---|---|---|
| Public | Marketing | None |
| Internal | General business | Visual marking |
| Confidential - Customer Data | NPI | Encryption, no external sharing |
| Highly Confidential - Regulated | Card data, SSNs in bulk | Encryption, restricted group, DLP block |

### 3.3 DLP policies

- Block external email with NPI unless encrypted.
- Block sharing NPI files with guests.
- Endpoint DLP: block copy to USB and personal cloud, warn on print.
- Teams DLP: block NPI in external chats.
- Copilot DLP location: stop Copilot processing highly confidential labels.

### 3.4 Retention

Financial firms usually have long, specific retention rules (for example, SEC 17a-4 for broker-dealer records). Map each record type to a retention label, and use disposition review so data is deleted when the period ends. Deleting on time is part of compliance: the Safeguards Rule's 2-year disposal rule only works if retention is defined.

## 4. How to audit

| Area | Test | Evidence |
|---|---|---|
| Programme | Is there a named Qualified Individual and a board report from the last 12 months? | Appointment letter, report |
| Risk assessment | Written, with criteria, covers cloud and AI tools | Risk assessment |
| Inventory | Does the Data Map match the systems list? | Data Map scan, CMDB |
| MFA | Any account able to reach customer data without MFA? | Conditional Access gap report |
| Encryption | Every store of NPI encrypted | Policy compliance report |
| DLP | Send test NPI externally; share with a guest | Block events |
| Logging | User activity logged and reviewed | Sentinel workbook, review tickets |
| Testing | Pen test within 12 months, vuln scans within 6 months | Reports |
| Disposal | Sample old records. Are they past retention? | Query results, disposition log |
| Vendors | Sample vendor files for assessments | Vendor reviews |
| Incident response | Plan exists and was tested. FTC 30-day path documented | Plan, tabletop notes |

## 5. Common findings and fixes

| Finding | Fix |
|---|---|
| Service accounts without MFA | Move to managed identities or workload identities with Conditional Access |
| NPI in personal OneDrive and email | Auto-label, DLP and retention, then user training |
| No disposal process | Retention labels with disposition review |
| Board report missing or informal | Use Compliance Manager scores and an incident summary as the base |
| Vendors never reassessed | Annual vendor review with SOC 2 report collection |

## 6. My work on this

I have implemented Microsoft Purview DLP and retention policies for banks and financial firms in the United States, along with compliance work aligned to GLBA, SOC 2 and NIST. Client names and tenant details are left out of this guide.

## Sources

- [FTC: Safeguards Rule guide for business](https://www.business.ftc.gov/system/files/ftc_gov/pdf/p145407_safeguards_rule.pdf)
- [Federal Register: Safeguards Rule notification amendment (Nov 2023)](https://www.federalregister.gov/documents/2023/11/13/2023-24412/standards-for-safeguarding-customer-information)
- [Microsoft Learn: Compliance Manager regulations list](https://learn.microsoft.com/purview/compliance-manager-regulations-list)
