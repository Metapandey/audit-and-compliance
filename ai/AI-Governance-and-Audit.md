# AI Governance and Audit: EU AI Act, NIST AI RMF and ISO 42001 in Practice

**Author:** Ayush Pandey
**Last updated:** 13 December 2026
**Regions:** European Union, United States, global
**Applies to:** Organisations deploying Microsoft 365 Copilot, Copilot agents, Azure AI Foundry apps, or other generative AI.

> Technical guide, not legal advice.

---

## 1. Three frameworks, three jobs

| Framework | Type | Use it for |
|---|---|---|
| **EU AI Act** | Law (binding in the EU, with reach outside it) | Knowing what is banned, what is high-risk, and what transparency is required |
| **NIST AI Risk Management Framework 1.0** plus the Generative AI Profile (NIST AI 600-1) | Voluntary US framework | Structuring AI risk work: Govern, Map, Measure, Manage |
| **ISO/IEC 42001:2023** | Certifiable management system standard | Proving to customers and auditors that you run AI responsibly |

A sensible approach: use ISO 42001 as the management system, NIST AI RMF as the risk method, and the EU AI Act as the legal checklist.

## 2. EU AI Act timeline (after the 2026 Digital Omnibus)

The AI Act entered into force on 1 August 2024. The Digital Omnibus on AI, in force since late July 2026, moved some dates.

| Date | What applies |
|---|---|
| 2 February 2025 | Banned AI practices; AI literacy duty (later softened to "support" literacy) |
| 2 August 2025 | General-purpose AI model obligations; governance and penalties |
| 2 August 2026 | Article 50 transparency duties (telling people they are talking to AI, labelling deepfakes, marking AI-generated content) |
| 2 December 2026 | End of grace period for Article 50(2) machine-readable marking for systems already on the market; new ban on AI that generates non-consensual intimate imagery or child sexual abuse material takes effect |
| **2 December 2027** | High-risk systems in Annex III (for example hiring, credit scoring, education, essential services) |
| 2 August 2028 | High-risk AI embedded in regulated products (Annex I) |

**Fines:** up to €35 million or 7% of global turnover for banned practices, up to €15 million or 3% for most other breaches.

### Risk tiers

| Tier | Examples | Duties |
|---|---|---|
| Prohibited | Social scoring, manipulative AI, untargeted facial image scraping, emotion recognition at work or school | Do not use |
| High-risk | CV screening, credit decisions, exam scoring | Risk management, data governance, technical documentation, logging, human oversight, accuracy and robustness, registration, conformity assessment |
| Limited risk (transparency) | Chatbots, generated content | Tell users; label content |
| Minimal risk | Spam filters, most productivity copilots | No specific duties beyond literacy and general law |

Most Microsoft 365 Copilot use is minimal or limited risk. It becomes high-risk when you use AI to make or support decisions in Annex III areas, for example ranking job applicants.

## 3. NIST AI RMF in practice

| Function | What to do | Example evidence |
|---|---|---|
| **Govern** | AI policy, roles, accountability, inventory of AI systems | AI policy, RACI, AI register |
| **Map** | For each AI use: purpose, users, data, impact, who could be harmed | Use case assessments |
| **Measure** | Test for accuracy, bias, security (prompt injection, data leakage), reliability | Evaluation results, red team reports |
| **Manage** | Treat risks, monitor in production, respond to incidents | Risk register, monitoring dashboards, incident log |

The Generative AI Profile adds specific risks such as confabulation (made-up answers), data privacy, information security, harmful content and intellectual property.

## 4. ISO/IEC 42001 in practice

ISO 42001 follows the same structure as ISO 27001, so organisations certified for 27001 can extend their existing system. Key parts:

- Scope and context of the AI management system
- AI policy and objectives
- AI risk assessment and AI system impact assessment
- Annex A controls (data for AI, life cycle, third parties, use of AI systems)
- Internal audit and management review
- Continual improvement

## 5. Technical controls for Microsoft AI

| Risk | Control | Tool |
|---|---|---|
| Copilot surfaces overshared data | Permission cleanup, restricted discovery, labels | SharePoint Advanced Management, Purview DSPM for AI |
| Sensitive data in prompts | DLP for Copilot and Copilot Chat; endpoint DLP for AI sites | Purview DLP |
| Use of unsanctioned AI apps | Discover and block | Defender for Cloud Apps, Purview DSPM for AI |
| Prompt injection and jailbreaks | Input and output filtering | Azure AI Content Safety, Prompt Shields |
| Harmful or ungrounded output | Groundedness detection, evaluations | Azure AI Foundry evaluations |
| Attacks on AI workloads | Threat detection for AI | Defender for Cloud AI threat protection |
| Agents with too much access | Identity and least privilege for agents | Microsoft Entra Agent ID, Conditional Access |
| Risky user behaviour with AI | Policy templates | Insider Risk Management "Risky AI usage", Communication Compliance |
| No record of what AI did | Audit and retention | Purview Audit, retention for Copilot experiences, eDiscovery |
| Compliance tracking | Control templates | Compliance Manager templates: EU AI Act, ISO/IEC 42001, NIST AI RMF |

AWS (Bedrock Guardrails) and Google Cloud (Vertex AI safety filters, Model Armor) offer similar controls for workloads on those clouds.

## 6. How to audit an AI deployment

| Area | Test | Evidence |
|---|---|---|
| Inventory | Is every AI system, agent and plugin listed with an owner? | AI register |
| Classification | Is each use classified by EU AI Act tier? | Assessment per use case |
| Data | What data can it reach? Is that justified? | Permission reports, DSPM for AI |
| Testing | Red team and evaluation results before go-live | Reports |
| Human oversight | Who reviews AI-assisted decisions? | Process documents, samples |
| Transparency | Are users told when content is AI-generated? | Screenshots, notices |
| Logging | Can you reconstruct a prompt, response and sources? | Audit log sample |
| Incidents | Is there an AI incident process? | Runbook, incident log |
| Vendors | Contract terms on data use and model training | Contracts, DPAs |
| Training | AI literacy training completed | Training records |

## 7. Common findings and fixes

| Finding | Fix |
|---|---|
| No list of AI tools in use | Build the AI register from Defender for Cloud Apps discovery and licence reports |
| Copilot rolled out before oversharing was fixed | Run DSPM for AI assessment, restrict discovery on sensitive sites, then clean up |
| Agents built by staff with broad access | Agent approval process, least privilege, regular review |
| No evaluation before production | Add Foundry evaluations and red teaming to the release checklist |
| HR or credit use of AI without high-risk controls | Classify, then apply EU AI Act high-risk controls ahead of December 2027 |

## 8. My work on this

My work includes Copilot and AI agent administration, AI security training, and AI adoption with Claude and Microsoft tools inside an organisation. Client and employer details are left out of this guide.

## Sources

- [Gibson Dunn: EU AI Act Omnibus agreement](https://www.gibsondunn.com/eu-ai-act-omnibus-agreement)
- [White and Case: EU AI Omnibus enters into force](https://www.whitecase.com/insight-alert/eu-ai-omnibus-enters-force-amending-ai-act)
- [European Parliament: Digital Omnibus on AI](https://www.europarl.europa.eu/legislative-train/package-digital-package/file-digital-omnibus-on-ai)
- [Microsoft Learn: Purview protections for generative AI apps](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview)
- [Microsoft Learn: Compliance Manager regulations list](https://learn.microsoft.com/purview/compliance-manager-regulations-list)
