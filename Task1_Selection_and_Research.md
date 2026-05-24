# Task 1 — Selection and Research

**Student:** Luo Xinzhi | G2505990J | xinzhi001@e.ntu.edu.sg

---

## Regulated Entity: Standard Chartered Bank

### Rationale for Selection

Standard Chartered Bank (StanChart) is a globally systemically important bank (G-SIB) headquartered in London with substantive, regulated operations in both the United States and Singapore. It was chosen for three reasons.

First, it operates full-service licensed banking entities in both jurisdictions, meaning it must simultaneously satisfy two distinct and materially different AML/CFT regulatory regimes — not merely maintain a representative office or correspondent relationship.

Second, StanChart has a well-documented AML enforcement history that makes the design problem concrete rather than hypothetical. In 2012, the bank paid $667 million to US and UK regulators to resolve sanctions-related money laundering allegations. In 2019, it paid a further $947 million across US and UK enforcement actions for AML control failures across multiple jurisdictions. In 2025, it faces a $2.7 billion civil lawsuit in Singapore related to alleged AML failures connected to the 1MDB scandal, specifically the claim that the bank permitted over 100 suspicious intra-bank transfers linked to shell companies controlled by individuals tied to 1MDB. These are not historical curiosities — they are live regulatory and litigation risks that give a compliance tool a clear commercial motivation.

Third, StanChart was one of six banks that co-developed MAS's COSMIC information-sharing platform (alongside DBS, OCBC, UOB, Citibank, and HSBC), which means it operates at the frontier of Singapore's public-private AML cooperation infrastructure. This makes it a meaningful reference entity for a tool designed around the Singapore regulatory environment.

### Jurisdictional Presence

**United States**
Standard Chartered Bank operates a New York Branch, supervised jointly by the New York State Department of Financial Services (NYDFS) and the Federal Reserve. It is subject to the full Bank Secrecy Act (BSA) / AML framework administered by FinCEN, including Currency Transaction Report (CTR) obligations, Suspicious Activity Report (SAR) filing requirements, and the FinCEN Customer Due Diligence (CDD) Final Rule (2016). Its US operations have been subject to NYDFS consent orders as recently as 2019.

- US regulatory authority: FinCEN, NYDFS, Federal Reserve
- Applicable framework: BSA 1970, USA PATRIOT Act 2001, AML Act 2020, FinCEN CDD Rule 2016, FFIEC BSA/AML Examination Manual (updated 2024)
- Reference: https://www.fincen.gov/resources/statutes-and-regulations/bank-secrecy-act

**Singapore**
Standard Chartered (Singapore) Limited holds a full banking licence from the Monetary Authority of Singapore (MAS). As of 2023, it reported total assets of approximately SGD 142 billion (USD 106 billion) and net income of SGD 1.67 billion. It is regulated under MAS Notice 626 (Prevention of Money Laundering and Countering the Financing of Terrorism — Banks), which was substantively revised in July 2025 to align with updated FATF standards and to formally incorporate proliferation financing (PF) into the scope of AML/CFT obligations.

- SG regulatory authority: Monetary Authority of Singapore (MAS)
- Applicable framework: Financial Services and Markets Act 2022 (FSMA), MAS Notice 626 (revised 1 July 2025), MAS 2024 AI Model Risk Management paper
- Reference: https://www.mas.gov.sg/regulation/notices/notice-626

---

## Domain: AML/KYC

### Rationale for Domain Selection

AML/KYC sits at the intersection of the two most significant regulatory divergence vectors between the US and Singapore: the structural difference in suspicious transaction reporting frameworks (rule-based vs risk-based), and the emerging divergence in how AI-driven compliance models are governed. Both dimensions involve genuine legislative choices that reflect different political priorities — the US system prioritises legal certainty and bright-line rules, while Singapore's system prioritises regulatory flexibility and supervisory judgment.

### Key Regulatory Frameworks and Their Divergence

**United States — BSA / FinCEN Framework**

The Bank Secrecy Act of 1970 and its implementing regulations form the foundation of US AML compliance. Key operative requirements for banks include:

- Currency Transaction Reports (CTRs): mandatory filing for any cash transaction exceeding $10,000 in a single business day, with no discretion for risk-based override.
- Suspicious Activity Reports (SARs): required when a transaction involves $5,000 or more and the bank knows, suspects, or has reason to suspect the transaction involves criminal activity; filing window is 30 days (extendable to 60 in certain circumstances), submitted via FinCEN BSA E-Filing System.
- Customer Due Diligence: FinCEN's 2016 CDD Final Rule requires identification of beneficial owners of legal entity customers at a 25% ownership threshold, plus a single "control prong" individual.
- Information sharing: Section 314(a) requires mandatory response to FinCEN information requests; Section 314(b) enables voluntary inter-institution information sharing.
- AI model governance: OCC Bulletin 2026-13 provides guidance on model risk management for AI tools used in compliance, but does not mandate GenAI-specific explainability requirements; considerable institutional discretion remains.

In April 2026, FinCEN issued a Notice of Proposed Rulemaking (NPRM) representing the most significant proposed overhaul of BSA AML program requirements in years, emphasising a risk-based approach and raising the threshold for enforcement action to "significant or systemic" failures. This NPRM is not yet final and its eventual shape will materially affect how the US framework evolves.

Reference: https://www.wilmerhale.com/en/insights/client-alerts/20260413-fincen-issues-proposed-rule-revising-the-aml-program-requirements-for-financial-institutions

**Singapore — MAS Notice 626 Framework**

Singapore's AML/CFT framework for banks is primarily governed by MAS Notice 626, with the most recent revision taking effect 1 July 2025 following a consultation paper issued in April 2025. Key features:

- Suspicious Transaction Reports (STRs): filed when a bank has "reasonable grounds to suspect" that a transaction or attempted transaction is connected to money laundering or terrorism financing. There is no minimum transaction amount. Reports are submitted via the Commercial Affairs Department's GoAML platform.
- Customer Due Diligence: 25% beneficial ownership threshold applies, consistent with FATF standards; however, MAS guidance requires more active penetration of complex layered structures than the US CDD rule.
- Proliferation Financing: the July 2025 revision to Notice 626 formally added proliferation financing (PF) to the scope of AML/CFT compliance obligations, requiring either standalone PF risk assessments or integration of PF into existing ML/TF frameworks. This is a substantive addition with no direct US parallel of equivalent regulatory force.
- COSMIC platform: MAS operates a voluntary information-sharing platform co-developed with six major commercial banks, focused on three financial crime typologies: misuse of legal persons, misuse of trade finance, and proliferation financing.
- AI model governance: MAS's 2024 paper on AI model risk management explicitly addresses explainability requirements for AI-driven compliance tools, including AML transaction monitoring models. Institutions are expected to document model assumptions, limitations, and the basis for automated decisions.

Reference: https://www.allenandgledhill.com/publication/articles/30884/mas-publishes-revised-amlcft-notices-and-guidelines-for-financial-institutions-and-variable-capital-companies

### Summary of Key Regulatory Divergence Points

| Dimension | United States (BSA/FinCEN) | Singapore (MAS Notice 626) |
|-----------|---------------------------|---------------------------|
| Suspicious transaction reporting | SAR; $5,000 floor; 30-day window; FinCEN E-Filing | STR; no amount floor; "reasonable grounds" standard; GoAML |
| Cash reporting | CTR mandatory at $10,000; no risk-based override | No direct equivalent; risk-based framework applies |
| Beneficial ownership threshold | 25% (FinCEN CDD Rule 2016) | 25% + active penetration of complex structures |
| Proliferation financing | No equivalent formal obligation at present | Formally added to Notice 626 scope, July 2025 |
| AI model explainability | OCC 2026-13 guidance; institutional discretion | MAS 2024 AI MRM paper; explainability expected for scoring models |
| Inter-institution information sharing | 314(b) voluntary; 314(a) mandatory response | COSMIC platform (voluntary, focused typologies) |
| Enforcement trend | FinCEN 2026 NPRM proposes risk-based, higher threshold for action | MAS enforcement priorities 2025-26 explicitly include AML/CFT; record penalties in recent years |

---

## References and URLs

1. Standard Chartered Singapore corporate profile: https://en.wikipedia.org/wiki/Standard_Chartered_Singapore
2. MAS Notice 626 (current): https://www.mas.gov.sg/regulation/notices/notice-626
3. MAS revised AML/CFT notices effective 1 July 2025: https://www.allenandgledhill.com/publication/articles/30884/mas-publishes-revised-amlcft-notices-and-guidelines-for-financial-institutions-and-variable-capital-companies
4. MAS enforcement report and 2025-26 priorities: https://www.sidley.com/en/insights/newsupdates/2025/07/singapore-investment-management-regulatory-update-july-2025
5. FinCEN BSA statutory framework: https://www.fincen.gov/resources/statutes-and-regulations/bank-secrecy-act
6. FinCEN April 2026 NPRM (AML program overhaul): https://www.wilmerhale.com/en/insights/client-alerts/20260413-fincen-issues-proposed-rule-revising-the-aml-program-requirements-for-financial-institutions
7. FFIEC BSA/AML Examination Manual (updated 2024): https://www.signzy.com/regulation-glossary/FFIEC-BSA-AML-examination-manual
8. Standard Chartered AML enforcement history and 1MDB lawsuit: https://www.comsuregroup.com/news/standard-chartered-bank-is-being-sued-for-us-27-billion-concerning-fraud-and-the-systematic-theft-of-funds/
9. COSMIC platform and Singapore AML/CFT cooperation: https://mco.mycomplianceoffice.com/blog/singapore-regulation-2024-mas-anti-money-laundering-updates
10. MAS AML/CFT compliance guide (including FSMA 2022 migration): https://amlwatcher.com/our-coverage/singapore/
