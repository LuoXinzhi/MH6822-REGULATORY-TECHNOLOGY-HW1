# Task 3 — Tool Design: JurisGuard Architecture Design Document

**Student:** Luo Xinzhi | G2505990J | xinzhi001@e.ntu.edu.sg  
**Tool Name:** ArcLight JurisGuard — Jurisdiction-Aware AML/KYC Compliance Engine  
**Option Selected:** Option B — Architecture Design  
**Entity:** Standard Chartered Bank (US branch + Singapore subsidiary)  
**Domain:** AML/KYC  
**Jurisdictions:** United States (BSA/FinCEN) and Singapore (MAS Notice 626)

---

## Part 1: System Architecture Overview

JurisGuard is a five-layer compliance infrastructure component. It is not a transaction monitoring system and does not replace the bank's existing core compliance stack. Its function is to sit between the bank's raw data sources and its downstream reporting and filing channels, ensuring that every compliance decision is made against the correct regulatory parameters for the correct jurisdiction, and that those parameters are versioned, auditable, and current.

### Layer 1 — Data Ingestion

Inputs are received from the bank's core systems via API connectors. The primary inputs are:

- **Transaction feed:** real-time or batch export from the core banking system (Temenos T24 or equivalent), containing transaction amount, currency, counterparty, channel, and geographic metadata.
- **Customer profile:** KYC data including entity type, jurisdiction of incorporation, beneficial ownership records, risk classification, and relationship history.
- **Sanctions and watchlist data:** OFAC SDN list, MAS designated entities list, UN Security Council consolidated list, refreshed daily.
- **Adverse media feed:** third-party vendor feed (e.g., Refinitiv World-Check or Dow Jones Risk and Compliance) providing real-time adverse media and PEP data.

All inputs are tagged at ingestion with a jurisdiction identifier derived from the customer's primary account domicile. This tag determines which rule profile the record will be evaluated against in Layer 2. Jurisdiction tag validation occurs at ingestion — the tag is cross-referenced against the customer's entity register data and flagged for manual review if it cannot be confirmed.

### Layer 2 — Jurisdiction Rule Engine

This is the core differentiating component of JurisGuard. The rule engine stores regulatory parameters as versioned configuration files, not as hard-coded logic. Each jurisdiction has a rule profile, and each rule profile has an effective date, a version number, a changelog entry, and a deprecation flag.

**US Rule Profile (BSA/FinCEN)**

Key parameters stored in the US profile:
- CTR threshold: USD 10,000 (single business day aggregate)
- SAR threshold: USD 5,000 (known or suspected criminal activity)
- SAR filing window: 30 days (extendable to 60 in certain circumstances)
- Beneficial ownership threshold: 25% (plus control prong)
- Filing channel: FinCEN BSA E-Filing System
- Model governance reference: OCC Bulletin 2026-13 (non-GenAI models)
- Information sharing: 314(a) mandatory response; 314(b) voluntary

**Singapore Rule Profile (MAS Notice 626)**

Key parameters stored in the SG profile:
- STR trigger: "reasonable grounds to suspect" — no amount threshold
- STR filing channel: MAS GoAML platform
- Beneficial ownership threshold: 25% (plus active penetration of complex structures)
- Proliferation financing: in scope as of 1 July 2025 (Notice 626 revision); standalone or integrated PF risk assessment required
- Model governance reference: MAS 2024 AI Model Risk Management paper; explainability documentation required for AML scoring models
- Information sharing: COSMIC platform (voluntary; focused typologies: misuse of legal persons, trade finance, proliferation financing)

**Rule Versioning**

Every change to a rule profile is logged with: the rule parameter changed, the previous value, the new value, the effective date, the regulatory source document, and the operator who deployed the change. When a new rule version is deployed, the system automatically generates a retroactive impact assessment: a list of existing customer records and recent transactions that would have been evaluated differently under the new rule. This list is surfaced as a review queue for the compliance team. The retroactive assessment is not required by any regulatory mandate; it is included because silent rule transitions that do not trigger reprocessing of historical data create systematic compliance gaps.

**Conflict Detection**

When a single customer or transaction is subject to requirements from both rule profiles simultaneously, the engine checks for parameter conflicts. If the US and Singapore parameters cannot both be satisfied (for example, a US subpoena for records that Singapore data residency obligations prohibit from transferring), the engine does not attempt to resolve the conflict. It flags the matter with a CONFLICT_UNRESOLVABLE status and routes it to the legal review queue with full documentation of the conflicting parameters. Judgment in these cases cannot be outsourced to the tool.

### Layer 3 — Compliance Processing

The rule engine's output is the operative input for three parallel processing modules:

**CDD / EDD Module**

Applies customer due diligence and enhanced due diligence checks. Risk scoring is jurisdiction-specific: the US profile uses a points-based risk model calibrated to FinCEN guidance on high-risk customer categories (MSBs, foreign financial institutions, PEPs, shell companies); the SG profile uses a model calibrated to MAS Notice 626 categories with additional weight on proliferation financing risk indicators following the July 2025 revision. Enhanced due diligence is triggered at different thresholds under each profile.

**Transaction Monitoring Module**

Applies typology-based rules and statistical models to identify potentially suspicious transaction patterns. Rule-based triggers (e.g., CTR threshold breach, structuring pattern detection) are applied first; model-based detection (e.g., network anomaly, peer group deviation) is applied as a secondary layer. The US profile's rule-based layer is more extensive due to the CTR/SAR bright-line thresholds; the SG profile's model layer carries more weight due to the risk-based STR standard.

For the SG profile, the model's outputs are accompanied by a standardised explainability summary, consistent with MAS 2024 AI MRM expectations. This summary documents: which input features drove the alert, the model's confidence level, the historical base rate for similar alerts, and a plain-language explanation of the pattern detected. This documentation is generated automatically and attached to the alert record.

**Screening Module**

Applies sanctions screening against OFAC SDN, MAS designated entities, and UN consolidated lists. PEP screening and adverse media screening are applied to all customers. For the SG profile, proliferation financing-specific screening (against relevant sanctions programmes and ACIP-identified typologies) is applied as an additional layer following the July 2025 Notice 626 revision.

**Human Review Queue**

Alerts that meet escalation criteria are routed to the human review queue. The tool surfaces a structured review package for each alert: the transaction or customer record, the rule or model trigger, the jurisdiction profile applied, the explainability summary (for model-based alerts), comparable historical cases closed by the same analyst team, and a recommended action (file STR/SAR, close no action, escalate to EDD, escalate to legal). The recommended action is advisory only; the analyst's decision is recorded and feeds back into the quality assurance process.

Where human judgment is required vs. where automation is appropriate:

Automation is appropriate for: rule-based threshold checks (CTR, structuring), sanctions list matching (exact and fuzzy match), watchlist status checks, document completeness verification, jurisdiction tag validation, and report generation once a human decision has been made.

Human judgment is required for: STR/SAR filing decisions (particularly under the SG risk-based standard), EDD scope decisions for high-risk customers, PEP risk assessment where political exposure is ambiguous, conflict resolution between jurisdictional requirements, and any case where the automated recommendation cannot be adequately explained to an examiner. The principle underlying this distinction is that the tool can process information faster and more consistently than a human analyst, but it cannot exercise the contextual judgment that regulators expect — and hold individuals accountable for — in AML compliance.

### Layer 4 — Output and Reporting

Outputs are formatted according to the applicable jurisdiction's requirements and routed to the correct filing channel.

- US alerts meeting SAR criteria: formatted per FinCEN SAR form requirements and submitted via BSA E-Filing System. CTR reports formatted and submitted separately.
- SG alerts meeting STR criteria: formatted per MAS GoAML submission requirements. For applicable typologies, COSMIC sharing eligibility is assessed and flagged for the compliance officer's decision.
- CCO dashboard: a summary view of alert volumes, queue aging, filing activity, and rule version status by jurisdiction. Notably, this dashboard does not include a "compliance rate" metric (see Task 2, Q3 for rationale).
- Audit log export: a complete, tamper-evident log of all system decisions, rule versions applied, human review actions, and filing activity, exportable for regulatory examination.

### Layer 5 — Governance and Model Card

Every deployment of JurisGuard is accompanied by a governance document that functions as a model card for the compliance tool. This document includes:

- **What the tool does:** a plain-language description of each module's function and the regulatory parameters it applies.
- **What the tool assumes:** the data quality requirements for each input field; the assumption that jurisdiction tags are correctly assigned at onboarding; the assumption that the rule profiles are updated within 14 days of a regulatory change.
- **Where it can fail:** the four failure modes documented in Part 3 of this document, with their associated mitigation strategies.
- **What it does not do:** it does not detect money laundering typologies that span multiple institutions; it does not resolve jurisdictional conflicts; it does not substitute for analyst judgment in STR/SAR decisions; it does not provide legal advice.
- **Version history:** changelog of all rule profile updates deployed since go-live.

---

## Part 2: Jurisdiction Rule Engine — Regulatory Divergence in Detail

The following table documents the primary points of divergence between the US and Singapore rule profiles, with the specific legislative source for each parameter.

| Compliance Step | US (BSA/FinCEN) | Singapore (MAS Notice 626) | Design Implication |
|----------------|-----------------|---------------------------|-------------------|
| Suspicious transaction trigger | $5,000 floor; known/suspected criminal activity; 30-day window | No amount floor; "reasonable grounds to suspect"; no fixed filing window | SG profile requires model output + analyst judgment; US profile applies rule check first |
| Cash transaction reporting | CTR mandatory at $10,000; no risk-based override | No direct equivalent | US profile generates CTR automatically; SG profile has no equivalent output |
| Beneficial ownership | 25% threshold; control prong; FinCEN CDD Rule 2016 | 25% threshold; active penetration of complex structures; MAS Notice 626 | SG profile triggers additional ownership structure verification for layered entities |
| Proliferation financing | No equivalent formal obligation | In scope as of 1 July 2025 (Notice 626 revision); standalone or integrated PF assessment required | SG profile includes PF screening layer added post-July 2025 rule update; US profile does not |
| AI model explainability | OCC 2026-13 guidance; institutional discretion | MAS 2024 AI MRM paper; explainability expected for AML scoring models | SG profile generates standardised explainability summary for all model-based alerts |
| Inter-institution sharing | 314(a) mandatory response; 314(b) voluntary | COSMIC platform (voluntary; focused typologies) | COSMIC eligibility flagged for SG alerts; 314(b) eligibility flagged for US alerts; sharing decision remains with CCO |
| Enforcement trend | FinCEN 2026 NPRM: risk-based approach, higher enforcement threshold proposed | MAS 2025-26 priorities explicitly include AML/CFT; record civil penalties in recent years | SG profile rule update cadence weighted for higher regulatory change frequency |

### How Parameters Are Stored, Updated, and Versioned

Each jurisdiction rule profile is stored as a structured JSON configuration file in the rule engine's version-controlled repository. The schema includes:

```
{
  "jurisdiction": "SGP",
  "notice_reference": "MAS Notice 626 (revised 1 July 2025)",
  "effective_date": "2025-07-01",
  "version": "2025.07.01",
  "parameters": {
    "str_trigger": "reasonable_grounds_to_suspect",
    "str_amount_floor": null,
    "str_filing_channel": "MAS_GoAML",
    "beneficial_ownership_threshold": 0.25,
    "complex_structure_penetration": true,
    "proliferation_financing_in_scope": true,
    "pf_assessment_type": "integrated_or_standalone",
    "ai_model_explainability_required": true,
    "cosmic_eligibility_check": true
  },
  "changelog": "Added proliferation_financing_in_scope=true and pf_assessment_type parameter per Notice 626 revision effective 1 July 2025."
}
```

When a regulatory change requires an update to the parameters, the change is deployed as a new version of the configuration file. The previous version is not deleted — it is retained with a deprecation flag and an end-date, so that historical evaluations can be reconstructed using the rule set that was active at the time of the transaction. This is critical for examination: an examiner reviewing a transaction from June 2025 should be able to confirm that it was evaluated against the pre-July 2025 rule set, which did not include PF obligations.

---

## Part 3: Failure Mode Analysis

### Failure Mode 1 — Rule Change Mid-Period

**Trigger:** A regulatory update (e.g., MAS adds proliferation financing to Notice 626 effective 1 July 2025) is not deployed to the rule engine within a reasonable time after the effective date.

**What happens:** The system continues evaluating SG-profile customers against the pre-update rule set. PF-related transaction patterns are not screened against the new requirements. STRs that should include PF indicators are filed without them or not filed at all.

**Who bears the harm:** The bank bears regulatory exposure for non-compliance with the updated Notice 626. The public bears the harm of unreported PF-linked transactions flowing through the system. ArcLight bears reputational and contractual liability if the failure is attributable to a delayed rule deployment.

**Mitigation built into the system:** ArcLight maintains a regulatory monitoring subscription for all jurisdictions in which a client is deployed. When a regulatory change is confirmed with an effective date, the system creates a rule update ticket with a 14-day deployment SLA (building in a 10-day buffer before the effective date where possible). If the 14-day SLA is missed, the CCO receives an automated alert. The contract with the client includes the 14-day deployment SLA as a service commitment with associated remediation obligations if breached.

**What this mitigation does not solve:** If the regulatory change is complex and requires legal interpretation before the parameters can be translated into the configuration schema, the 14-day window may be insufficient. In those cases, the system flags the uncertainty explicitly rather than applying an unconfirmed interpretation.

### Failure Mode 2 — Model Drift

**Trigger:** Transaction volume patterns shift materially (new product launch, seasonal surge, changes in customer geographic mix) and the statistical models underlying the transaction monitoring module were trained on a historical distribution that no longer reflects current data.

**What happens:** The model generates false positives at a higher rate than expected (if transaction volumes increase in a dimension the model treats as anomalous), or fails to detect genuine suspicious activity (if the typology has evolved beyond the training distribution). The most visible manifestation is a surge in alert volumes that overwhelms the analyst review queue.

**Who bears the harm:** The compliance operations team faces unsustainable alert volumes and may close cases faster than their investigation standard requires in order to manage queue depth, increasing the risk of missed genuine alerts. Customers who are incorrectly flagged during the drift period face account disruption. If genuine suspicious activity goes undetected, the public bears the downstream harm.

**Mitigation built into the system:** The system monitors the Population Stability Index (PSI) weekly across the key feature distributions used in the transaction monitoring model. PSI above 0.2 (the conventional threshold for significant distribution shift) triggers an automatic alert to the model governance team and flags the relevant jurisdiction profile as "under review." Alert rate trends are also monitored: a 20% week-on-week increase in alert volumes, or a false positive rate above 15% (based on analyst close-no-action decisions), triggers a model review. Model retraining is the responsibility of ArcLight's model governance team in coordination with the client's compliance leadership.

**What this mitigation does not solve:** PSI monitoring catches distribution shift but cannot identify when a new typology has emerged that the model was never trained to detect. This is the harder problem, and the honest answer is that no single-institution compliance tool has a complete solution to it. The mitigation is transparency: the model card documents the training data vintage and the typologies the model was calibrated to detect, so the compliance team understands what the model's coverage does and does not include.

### Failure Mode 3 — Jurisdiction Misconfiguration

**Trigger:** A customer's jurisdiction tag is incorrectly assigned at onboarding — either through data entry error or an API mapping fault — and the customer is evaluated against the wrong rule profile for an extended period.

**What happens:** A Singapore-resident customer evaluated under the US rule profile will face different alert thresholds and different reporting requirements than applicable. An STR that should have been filed with MAS GoAML may not be filed at all (if the US profile's SAR threshold is not met), or may be formatted for FinCEN submission (which is incorrect). Conversely, a US customer evaluated under the SG profile will not generate a CTR for cash transactions above USD 10,000, as the SG profile has no CTR equivalent.

**Who bears the harm:** The bank bears primary regulatory exposure — incorrect or missing filings are a direct compliance breach. ArcLight bears liability for the system error, depending on the contractual terms and the root cause (client data entry error vs. ArcLight API mapping fault).

**Mitigation built into the system:** Jurisdiction tag validation occurs at data ingestion. The tag assigned by the customer onboarding system is cross-referenced against three independent data sources: the customer's registered entity address, the primary account branch, and the entity's registration jurisdiction from a third-party corporate registry lookup. If the three sources do not agree, the record is flagged for manual review before proceeding to the rule engine. Additionally, a quarterly jurisdiction audit compares all active customer jurisdiction tags against the entity register and flags discrepancies for remediation.

**What this mitigation does not solve:** It cannot detect cases where the customer's actual risk profile has changed (e.g., a Singapore entity that has relocated significant operations to the US) but the formal registration address has not been updated. This requires the bank's own KYC refresh processes to surface.

### Failure Mode 4 — Contradictory Jurisdictional Requirements

**Trigger:** A situation arises in which satisfying the legal requirements of one jurisdiction necessarily involves violating the legal requirements of another. The most common version of this in the AML context is a conflict between a US compelled disclosure order (grand jury subpoena, FinCEN 314(a) request) and Singapore's data protection and bank secrecy obligations.

**What happens:** There is no technically correct answer. Any action the bank takes — complying with the US order, refusing to comply, or partially complying — potentially creates legal exposure in one or both jurisdictions.

**Who bears the harm:** The bank's general counsel and CCO bear the decision burden. The customer caught in the conflict has no good outcome — their data is either disclosed without their consent or their bank is exposed to enforcement action on their behalf. Depending on the nature of the underlying transaction, the public may also bear harm if a genuine suspicious activity cannot be reported due to the conflict.

**How the tool handles this:** JurisGuard does not attempt to resolve the conflict. When a CONFLICT_UNRESOLVABLE flag is generated, the system: (a) documents the conflicting requirements in the audit log; (b) routes the matter to the legal review queue with a structured conflict brief summarising the applicable rules in each jurisdiction and the specific parameters that cannot be simultaneously satisfied; (c) suspends automated processing of the affected record until a human decision is recorded; and (d) notes the suspension in the CCO dashboard. This is the only appropriate response. A tool that resolved jurisdictional conflicts by picking a jurisdiction would be producing a legal judgment, and that is not a function that can be outsourced to software.

---

## Part 4: One-Page Design Summary (Plain Language)

**What JurisGuard is and what problem it solves**

JurisGuard is a configuration layer that sits between a bank's raw compliance data and its filing and reporting channels. Its specific function is to ensure that every compliance evaluation — every customer risk score, every transaction alert, every suspicious activity report — is made against the right regulatory rules for the right jurisdiction. It does this by storing regulatory parameters in a versioned, auditable configuration system rather than hard-coding them into application logic.

The problem it solves is not exotic. When MAS revised Notice 626 in July 2025 to add proliferation financing obligations, every Singapore bank needed to update its compliance processes to reflect that change. Banks that manage rule sets manually — in policy documents, in analysts' training materials, in spreadsheet-based monitoring configurations — have no systematic way to verify that the update reached every part of the compliance stack, and no automated way to identify which historical customer records should be re-evaluated in light of the new requirement. JurisGuard makes both possible.

**Why a spreadsheet or memo cannot do this**

Regulatory rules change. A spreadsheet updated today does not automatically update the transaction monitoring system's alert thresholds, the STR template's filing fields, or the CDD module's risk scoring parameters. Each of those systems has to be updated separately, by someone, on a timeline that depends on internal escalation processes and staff availability. JurisGuard collapses that into a single versioned configuration update that propagates across all downstream modules simultaneously.

More importantly, a spreadsheet has no memory. When an examiner asks what rules were applied to a transaction from eight months ago, the answer "we updated our processes since then" is not an acceptable audit response. JurisGuard retains every version of every rule profile and can reconstruct, for any historical transaction, the exact rule set that was active at the time of evaluation.

**What regulatory divergence it handles, and how**

The US and Singapore AML frameworks differ most significantly in three dimensions that affect daily compliance operations. First, the triggering logic for suspicious activity reports: the US uses a defined monetary threshold ($5,000 for SARs, $10,000 for CTRs); Singapore uses a judgment-based standard ("reasonable grounds to suspect") with no minimum amount. Second, the scope of compliance obligations: Singapore's July 2025 revision added proliferation financing as a formal compliance obligation; the US framework has no equivalent formal requirement of the same weight. Third, the governance expectations for AI-driven compliance models: MAS's 2024 AI model risk management guidance requires explainability documentation for AML scoring models; OCC Bulletin 2026-13 does not impose an equivalent mandate. JurisGuard handles these divergences by maintaining separate rule profiles for each jurisdiction, applying the correct profile to each customer based on their validated jurisdiction tag, and generating jurisdiction-specific outputs (SAR via FinCEN BSA E-Filing for US customers; STR via MAS GoAML for Singapore customers; explainability summary attached to all model-based alerts under the SG profile).

**What the tool does not do**

JurisGuard does not detect money laundering. It ensures that the transaction monitoring system's alerts are generated against the correct rules and that the resulting reports are correctly formatted and filed. The underlying detection — whether a transaction pattern is genuinely suspicious — depends on the quality of the monitoring system it sits alongside, and ultimately on the judgment of the compliance analysts who review the alerts. No compliance tool can substitute for that judgment, and any product that claims otherwise is either confused about what it does or being dishonest about what compliance tools can achieve.

JurisGuard also does not resolve jurisdictional conflicts. When US and Singapore law cannot both be satisfied simultaneously, the tool surfaces the conflict and routes it to the legal team. That is the correct response. It is also the limit of what the tool can legitimately do.

**What would have been added with more time and data access**

Two capabilities were scoped out due to resource constraints. First, real-time FATF grey-list integration: automatically updating the high-risk jurisdiction classification in both rule profiles when FATF updates its list of jurisdictions under increased monitoring, rather than requiring a manual rule update. Second, a baseline STR/SAR rate monitor using the client bank's own historical filing data: establishing an expected filing rate by transaction type and customer segment, and flagging deviations that may indicate the monitoring rules are miscalibrated (either too permissive or too restrictive). Both capabilities require data access that was not available in the scope of this project.

---

## Part 5: Senior Management Pitch Deck Summary

**Why this product is right for ArcLight**

ArcLight's founding team has direct experience in regulated financial institutions in Singapore and has observed at first hand the operational cost of managing compliance rule changes manually. The mid-tier bank segment — institutions with asset bases of SGD 10–100 billion operating across multiple jurisdictions — is the segment with the least satisfactory current solution: too complex for manual management, too small to justify a bespoke internal build. JurisGuard is built for that segment.

The market signal is clear. MAS imposed SGD 2.5 million in penalties against a single wealth manager in May 2024 for AML/CFT breaches that included failure to conduct enterprise-wide risk assessment and failure to report suspicious transactions. The July 2025 revision to Notice 626 added proliferation financing obligations across the sector. The April 2026 FinCEN NPRM, if finalised, will require US-facing institutions to substantially redesign their AML program structures. Each of these developments generates demand for the kind of configuration-layer infrastructure that JurisGuard provides.

**What problem this tool solves that a memo or spreadsheet cannot**

The compliance obligation does not end when the policy is written. It ends when every system that touches a regulated transaction is operating against the current, correct rules, and when that fact can be demonstrated to an examiner with a complete audit trail. A memo communicates intent. JurisGuard operationalises it and proves it.

**What regulatory divergence it handles**

The product handles the three most operationally consequential divergences between the US BSA/FinCEN framework and Singapore's MAS Notice 626: suspicious activity reporting trigger logic, proliferation financing scope, and AI model governance documentation requirements. It handles these by maintaining jurisdiction-specific rule profiles and applying them at the point of evaluation, not at the point of filing.

**What it does not do — and why that boundary was chosen**

JurisGuard does not attempt to be a full compliance suite. It does not include a customer onboarding workflow, a case management interface, or a regulatory change management service. Those capabilities exist in the market from established vendors. ArcLight's judgment is that a tool that tries to do everything tends to do none of it well enough for a regulated institution to rely on it. JurisGuard's scope is deliberately narrow: rule parameters, versioning, jurisdiction routing, and audit trail. Institutions that buy it should expect to integrate it with their existing compliance infrastructure, not to replace it.
