# Task 2 — Values Audit

**Student:** Luo Xinzhi | G2505990J | xinzhi001@e.ntu.edu.sg

---

## Preliminary Note

This values audit is completed before any design work on the tool. The four questions below are answered in the context of ArcLight Compliance Technologies Pte. Ltd., the hypothetical RegTech company framing Task 3. There are no correct answers to these questions. The aim is to be specific and honest about the tensions inherent in building a commercial compliance product, rather than to perform virtue.

---

## Q1. Company Mission Statement and Profile

**Mission statement:** *"To provide cross-border financial institutions with AML/CFT compliance infrastructure whose logic is transparent, whose regulatory parameters are auditable, and whose failure modes are named — so that jurisdictional complexity becomes a manageable engineering problem rather than a source of concealed exposure."*

**Company:** ArcLight Compliance Technologies Pte. Ltd.

**Stage and size:** Early-stage, pre-Series A. Founded in Singapore approximately 18 months ago. Current headcount is approximately 25 people: 12 engineers, 7 compliance and regulatory specialists, 6 business development and operations staff. Total funding to date is approximately SGD 3 million in angel and seed capital from family offices with financial services backgrounds.

**What the company is good at:** ArcLight's genuine competence lies in three areas. First, structuring regulatory rules as versioned configuration data rather than hard-coded logic — this makes rule changes deployable without system rebuilds. Second, building reliable API connectors to core banking systems (Temenos, Finacle, Mambu) that allow compliance data to flow without requiring the bank to expose its core to external databases. Third, translating dense regulatory text into structured parameter sets — the team includes former compliance officers from MAS-regulated institutions who have read Notice 626 and its predecessors in practice, not just as documents.

**What the company is not good at:** ArcLight does not have strong front-end product design capability. Its user interfaces are functional but not polished. It does not have an established US sales presence or a network of relationships with US bank compliance officers. It does not have the engineering depth to build large-scale real-time stream processing (it depends on vendor infrastructure for this). It has not yet achieved a production deployment with a bank of any material size.

**Revenue and geographic aspirations:** The target for year three is annual recurring revenue (ARR) of SGD 15 million, sourced primarily from subscription licensing to mid-sized financial institutions (asset base SGD 10–100 billion) in Singapore and Hong Kong, with US-facing institutions as a secondary market accessed through partnerships with US compliance consulting firms rather than direct sales. The cost base is expected to remain Singapore-weighted, preserving margin. Geographic expansion to Malaysia and Thailand is contemplated for year four, contingent on reaching product-market fit in Singapore first.

**Core values in practice:** ArcLight operates under a principle it calls "named failure" — the belief that a compliance tool which does not document its own failure modes in accessible language is not a compliance tool but a liability generator. This informs both product design (failure mode analysis is a required component of every deployment package) and commercial conduct (the company will decline an engagement if the client's expectation is that the tool will be used primarily for documentation rather than risk detection).

---

## Q2. Whose Perspective Does the Tool Serve?

**Primary client:** The tool is designed to serve the Chief Compliance Officer (CCO) and the compliance operations team of a regulated financial institution. This is the paying client, and the decision to orient toward this stakeholder was made deliberately and with an acknowledgment of what it forecloses.

**Rationale for this choice:** The CCO is the stakeholder with both the authority to procure a compliance tool and the accountability to regulators for the outcomes it produces. Designing for the CCO also means designing for someone who has a professional and legal interest in the tool actually working — unlike a general management buyer, the CCO cannot easily distance themselves from a tool failure when MAS or FinCEN arrives. This alignment of interests between vendor and client makes the CCO the most defensible anchor stakeholder.

The market sizing supports this orientation. The global AML compliance technology market was approximately USD 4.5 billion in 2024 and is projected to exceed USD 10 billion by 2028. Within Singapore, the mid-tier bank segment (asset base SGD 10–100 billion) represents an addressable market of approximately 15–20 institutions that face genuine cross-jurisdictional AML complexity but lack the engineering resources to build bespoke systems. This segment has demonstrated willingness to pay for compliance infrastructure: MAS's record enforcement penalties in recent years (SGD 2.5 million imposed on Swiss-Asia Financial Services in May 2024 for AML/CFT breaches; the broader pattern of escalating enforcement documented in MAS enforcement reports) have created a tangible commercial motivation.

**Stakeholder tensions that are real and not resolved:**

*CCO vs regulator:* A CCO's primary incentive is to minimise regulatory penalty risk and pass examination. This is largely aligned with effective AML compliance, but not perfectly. A CCO may prefer a tool that generates comprehensive documentation of process adherence even when that documentation obscures gaps in substantive detection. Regulators want the latter. ArcLight's "named failure" principle is an attempt to resist the documentation orientation, but there is no guarantee that clients will use the tool in the spirit in which it was designed.

*CCO vs consumer:* Customers who are incorrectly flagged as suspicious — generating false positive alerts — bear real costs: account freezes, delayed transactions, requests for intrusive documentation, and in some cases exit from banking services. These harms are not distributed evenly. Empirically, AML systems generate disproportionate false positives against customers with complex cross-border transaction patterns, cash-intensive businesses, or origins in jurisdictions classified as higher-risk. Many of these customers are legitimate — migrants sending remittances, small trading companies, diaspora-connected family businesses. The CCO's incentive is to minimise regulatory exposure from missed suspicious activity; the incentive to minimise false positive harm to customers is much weaker because those customers bear the cost while the bank bears the reputational exposure only in aggregate, slowly, and indirectly. ArcLight has no satisfactory solution to this tension at the product level. It is acknowledged here because to not acknowledge it would be to pretend the tool is neutral.

*Regulator (MAS) vs regulator (FinCEN):* The two regulators have different and sometimes incompatible assumptions about what good AML compliance looks like. MAS's risk-based STR framework places more weight on analyst judgment; FinCEN's rule-based CTR/SAR framework places more weight on procedural certainty. A tool optimised for one framework will not perform optimally in the other. ArcLight's architecture attempts to hold both, but the tradeoffs are real and are documented in the failure mode analysis (Task 3).

---

## Q3. Is the Tool Measuring Genuine Risk or Documenting Compliance?

The honest answer is: primarily the latter, with specific features designed to push toward the former.

This is not evasion. Any single-institution compliance tool operates under a structural constraint: it can only see the transactions and customers of the institution that deploys it. The vast majority of money laundering of material scale involves layering across multiple institutions and jurisdictions. No tool that sits inside one bank's compliance stack can detect the full typology. The pretence that it can is a category error that the industry has not sufficiently confronted.

Given this constraint, the most a single-institution tool can honestly claim to do is: ensure that the transactions it can see are evaluated against the correct rules, that the rules being applied are current, and that the output of that evaluation is reliable and auditable. This is valuable. It is not the same as detecting money laundering.

**A specific design choice that pushes toward genuine risk detection:**

JurisGuard includes a jurisdiction rule versioning feature with an automated retroactive re-scoring function. When a regulatory rule changes — for example, when MAS added proliferation financing to Notice 626 in July 2025 — the system generates a list of existing customer accounts and transaction records that would have been evaluated differently under the new rule, and flags them for review. This feature is not required by any regulatory mandate. It was included because the alternative — simply applying the new rule to future transactions while leaving the historical population unreviewed — creates a systematic gap between what the rules say and what the institution has actually done. The cost of the feature is operational: it generates review queues that compliance teams must work through, and a poorly resourced team may find the volume unmanageable. It was included anyway, because the purpose of a rule change is to change how the institution assesses risk, not just how it processes new transactions.

**A feature deliberately excluded because it would serve documentation over substance:**

JurisGuard does not include a compliance rate dashboard — a summary view showing the percentage of alerts resolved, cases closed, or SARs/STRs filed within target timeframes, displayed as a high-level metric for management reporting. This type of feature is standard in many compliance software products. It was excluded because a high compliance rate on a dashboard can reflect either (a) effective risk management or (b) rules calibrated loosely enough that most transactions pass without alert, or (c) analysts closing cases quickly to manage queue volume rather than investigate thoroughly. The metric cannot distinguish between these explanations, and displaying it prominently creates an incentive to optimise the number rather than the underlying activity. Clients who require this feature for board reporting can generate it from the underlying audit log data; ArcLight will not surface it as a primary interface element.

---

## Q4. Who Bears the Cost if the Tool Gets It Wrong?

The tool can fail in four distinct modes, each with a different primary victim.

**False positives — legitimate transactions or customers incorrectly flagged**

When the tool incorrectly identifies a legitimate transaction as suspicious, the immediate cost falls on the customer: account access may be restricted, a transaction may be delayed or refused, and the customer may be required to provide documentation explaining the origin of funds. For retail and SME customers, these delays can be materially disruptive — a small business waiting for a cross-border payment to clear, a migrant worker whose remittance is frozen. For the bank, the cost is operational (analyst time to review and close the case) and, at scale, reputational. For ArcLight, false positives that reach the customer are a commercial liability if the bank attributes them to the tool configuration.

The distributional dimension of this failure mode deserves specific acknowledgment. AML monitoring systems systematically generate higher false positive rates against customer segments whose transaction patterns differ most from those used to calibrate the system's rules and models. Customers with frequent cross-border transfers, cash-intensive business activity, or account addresses in jurisdictions classified as elevated-risk will be flagged at higher rates than customers with simpler, more conventional profiles. This is a feature of any rule-based or model-based system applied to heterogeneous data, not a bug that can be eliminated through better calibration. The customers who bear the cost are disproportionately not the ones the system is most likely to accurately identify as suspicious. ArcLight has no complete solution to this problem.

**False negatives — genuine suspicious activity not detected**

When the tool fails to flag a transaction that should have been reported, the harm is to the public: illicit funds flow through the financial system, potentially funding criminal enterprises or sanction evasion. The bank faces regulatory penalty exposure when the failure is discovered through examination or external investigation. For ArcLight, a systematic false negative failure that contributes to a significant enforcement action against a client bank would likely be commercially terminal regardless of contractual liability limitations.

False negatives are harder to observe than false positives because the transaction that was not flagged generates no visible record of non-detection. This asymmetry means that institutions have a stronger commercial incentive to minimise false positives (which generate visible operational costs) than false negatives (which generate no visible cost until an examination or an enforcement action). ArcLight's design attempts to counteract this by building in threshold sensitivity monitoring and flagging when alert rates fall below expected baselines, which may indicate rules that are too permissive rather than an environment with fewer suspicious transactions.

**Model drift — performance decay over time**

If the transaction monitoring component's statistical models are trained on historical data and transaction patterns shift materially (new product launches, seasonal volume changes, changes in the customer base's geographic profile), the model's performance degrades without any visible error. False positive rates may surge as the model encounters pattern distributions it was not calibrated for, or false negative rates may rise as typologies evolve beyond the model's training distribution. The primary cost of this failure is borne by the compliance operations team, who face a sudden increase in alert volumes without additional resources. Customers whose accounts are incorrectly flagged during a drift period also bear cost.

**Jurisdiction misconfiguration — wrong rules applied to the wrong customer**

If a customer's jurisdiction tag is incorrectly assigned — either through data entry error at onboarding or an API mapping failure — the customer will be evaluated against the wrong rule set. A Singapore-resident customer assessed under US rules might face a CTR filing requirement that does not apply, or vice versa, a transaction threshold that should trigger an STR under MAS rules is compared against the higher US SAR floor and not flagged. The primary cost of this failure falls on the bank (regulatory exposure for incorrect or missing filings) and on ArcLight (reputational and contractual liability for a system error that produced an incorrect compliance output). This is the failure mode that ArcLight is most directly responsible for, and the one where mitigation investment is most clearly the vendor's obligation to provide.

**When two jurisdictions conflict and the tool is asked to resolve it**

A distinct and under-discussed failure mode is when the legal requirements of the US and Singapore genuinely cannot be simultaneously satisfied. If a US court issues a subpoena for customer records that Singapore's data residency obligations prohibit from being transferred, no compliance tool can resolve that conflict. JurisGuard's design explicitly does not attempt to resolve jurisdictional conflicts — when a conflict is detected, it flags the matter for escalation to the bank's legal team and documents the conflict in the audit log. A tool that purported to resolve such conflicts by picking a jurisdiction would be producing a legal opinion it has no authority to give. The cost of the underlying conflict is borne by the bank's general counsel; the tool's responsibility is to make the conflict visible rather than to hide it.
