# EU AI Act evaluation overview — S02 Variant 1

**Record ID:** S02-EUAI-OVERVIEW-V1-2026-11-24  
**Document status:** Accepted by the portfolio owner for the documented MVP scope on 24 November 2026; reformatted to the new overview structure on 11 December 2026  
**Assessment status:** Retrospective preliminary screening  
**Assessment date:** 24 November 2026  
**Assessed system:** S02 CRM Data Quality & Freshness Auditor — Variant 1  
**Audience:** Managers, decision-makers, and reviewers  
**Shared use-case intake:** No separate completed Tier 1 intake is present in this solution repository. Case context below is drawn from the existing EU screening and assessment records.  
**Detailed assessment:** [EU AI Act retrospective assessment](eu-ai-act-retrospective-assessment.md) · [EU AI Act project screening record](eu-ai-act-project-screening-record.md)  
**Legal snapshot recorded in the assessment:** Regulation (EU) 2024/1689, consolidated EUR-Lex text dated 27 July 2026, including Regulation (EU) 2026/1744. This overview does not refresh that legal review.

> This is a concise, business-facing view of a self-directed portfolio assessment. It is not legal advice, an independent audit, a compliance determination, or approval to deploy. The linked records contain the provision-level rationale, evidence, open issues, and legal-source traceability.

## 1. Document and assessment details

| Field | Record |
|---|---|
| Project / system | S02 CRM Data Quality & Freshness Auditor — Variant 1 |
| Assessment boundary | Synthetic-data, read-only portfolio demonstration only |
| Document status | Accepted for the stated portfolio purpose; see limitations below |
| Assessment owner | Portfolio author |
| Assessment date | 24 November 2026 |
| Overview format updated | 11 December 2026; assessment facts and legal snapshot not independently refreshed |
| Audience | Managers, decision-makers, reviewers, and external readers |
| Shared intake record | No separate shared intake is present in this repository; context is drawn from the linked project records |
| Detailed assessment records | [EU AI Act retrospective assessment](eu-ai-act-retrospective-assessment.md); [project screening record](eu-ai-act-project-screening-record.md) |
| Legal text snapshot | Consolidated EUR-Lex text dated 27 July 2026, including Regulation (EU) 2026/1744, as cited in the assessment |

## 2. Executive summary — one page

### Headline / Recommendation

**Keep S02 Variant 1 within its synthetic-data, read-only portfolio demonstration boundary; do not expand to real data, customer use, or production based on this assessment.**

### Context

S02 demonstrates selected CRM data-quality checks using deterministic Python rules, with a hosted generative model explaining report content. The assessment covers the documented Variant 1 portfolio demonstration, not an organizational deployment. Broader use would change the data, actors, and operating context that underpin the current screening.

### Key Evidence (3–5 points)

- The reported synthetic run covered **202 contacts and 121 deals**, producing **92 provisional medium-severity missing-owner review flags**; these are not confirmed business errors.
- No Article 5 prohibited practice or Article 6 / Annex I or III high-risk use was identified for the documented purpose.
- Article 50(1) direct-interaction and Article 50(2) output-marking questions remain open; the exact hosted model/provider configuration and some operator roles are unresolved.
- The system is documented as **synthetic-data only and read-only**. The planned SEC-001 sensitivity/approval gate is not implemented or tested.
- No independent legal review, company decision, or external audit is recorded; no real-data privacy assessment is included.

### Risks & Trade-Offs

The current result depends on the stated purpose, synthetic data, and non-production boundary. Changes to intended use, organizational roles, data, model/provider, or deployment may change the analysis. The evidence does not establish privacy readiness for real data, provider compliance, output marking, or explanation quality.

### Decision / Next Steps

**Decision:** Retain the bounded portfolio demonstration; prohibit real/sensitive data and customer or production use on this assessment alone.  
**Decision owner:** Portfolio owner.  
**Next owners:** Portfolio owner to maintain scope and resolve system/model facts; any prospective deploying organization and qualified reviewers to reassess before broader use.  
**Deadline:** Before any real-data, customer, production, or organizational use.  
**Gate:** Reassess roles, Article 50 duties, model/data handling, privacy, and required controls before expansion.

## 3. System and use at a glance

| Item | Documented assessment context |
|---|---|
| Purpose | Demonstrate selected CRM data-quality checks with AI-assisted explanation while keeping finding generation deterministic. |
| Inputs | Synthetic contacts, deals, and optional association CSV exports. |
| Processing | Python rules calculate findings; a FastAPI service returns report artifacts; an Open WebUI Workspace Tool sends report content to a configured hosted model for explanation. |
| Outputs | Structured findings and report content. AI-generated explanations are not independently verified. |
| Human role | The tool does not write to CRM. Project documentation expects user review, but a formal approval or override workflow has not been implemented or evaluated. |
| Data boundary | Synthetic data only. Real or sensitive customer CRM data is not approved for this configuration. |
| Demonstration evidence | A reported synthetic run included 202 contacts, 121 deals, and 92 medium-severity missing-owner review flags under a provisional rule. These are review flags, not confirmed errors. |
| Material limitations | No production/customer deployment, no real-data privacy assessment, no independent explanation-fidelity evaluation, and no implemented SEC-001 sensitivity/approval gate. |

## 4. EU AI Act evaluation overview

Results are preliminary and provision-specific. “Not identified” for a particular provision does not mean that the EU AI Act as a whole is inapplicable.

| Area | Preliminary result | Evidence / review state | Business meaning |
|---|---|---|---|
| Article 5 — prohibited practices | **Not identified on documented purpose** | Based on the described CRM data-quality audit and synthetic demonstration; not a complete legal determination. | No prohibited-practice use is described. Re-screen if purpose, inputs, users, or deployment changes, especially if linked to decisions about people. |
| Article 6 / Annex I — product or safety-component route | **Not identified on documented purpose** | No regulated product or safety-component role is described. | Re-screen if the tool becomes part of a regulated product or safety function. |
| Article 6 / Annex III — listed high-risk use cases | **Not identified on documented purpose** | No recruiting/selection, employee evaluation, creditworthiness, essential-services decision, or other listed use is documented. No Annex III match was identified for the documented purpose, so the Article 6(3) exception was not assessed or relied upon. | Reassess before any adaptation to applicant filtering/ranking, employment decisions, or another Annex III purpose. |
| Article 50(1) — informing people of direct AI interaction | **Potentially relevant — needs review** | The demo uses a chat interface and hosted model; provider role, actual interface, and whether AI interaction is obvious in context remain unresolved. | Confirm the responsible actor and assess the interface and any applicable exception before broader use. |
| Article 50(2) — marking synthetic outputs | **Potentially relevant — needs review** | A hosted model generates explanatory text; model/provider details and evidence about marking, detectability, and any exception are not established. | Determine applicability and verify the actual output path before broader use and by the applicable date. |
| Article 50(3)–(4) — other covered functions | **Current functionality excludes these functions** | No emotion-recognition, biometric-categorisation, deepfake, or public-interest text-generation function is documented. | Reassess if functionality or the use of generated content changes. |
| Article 4 — AI literacy | **Not assessed — organizational workforce context excluded** | No deploying company, staff group, or persons acting on a company’s behalf were assessed. | Assess context-sensitive literacy measures if an organization uses the system. |
| Chapter V — GPAI model duties | **Not assessed — evidence unavailable; provider compliance outside scope** | Exact hosted model, version, and provider configuration are not fixed in the assessment. | Identify the model/provider and relevant value-chain roles; no provider-compliance finding is made here. |
| Registration duties | **Not identified on documented purpose; role-dependent questions remain open** | No high-risk use or Article 6(3) exception reliance is identified; operator roles are not fully assigned. | Recheck if the classification or roles change. |
| Article 27 — fundamental-rights impact assessment | **Not assessed — organizational deployer assessment excluded** | No deploying company or specified public-authority/public-service deployer context is in scope. | Reassess if a future deployment may meet an Article 27 trigger. |
| GDPR and other laws | **Not assessed — real personal-data processing and organizational deployment excluded** | The documented demonstration uses synthetic data; no real-data privacy assessment is included. | Obtain qualified privacy and sector review before real personal data or organizational deployment. |

### Roles and accountability

| Actor | Current assessment status |
|---|---|
| Portfolio author / project owner | Authorship and public source-code availability are documented. Provider or deployer status for the integrated system remains unresolved. |
| Person operating the local demo | Potential deployer role depends on authority and whether use is professional or personal/non-professional; facts are incomplete. |
| Hosted model provider | Provider and model-version details are not fixed; provider compliance was not assessed. |
| Open WebUI / hosting and integration suppliers | Components are documented; legal roles, terms, data location, and contractual allocation are not assessed. |
| Other operators / deploying company | No separate importer, distributor, authorised representative, or deploying company is identified in the portfolio scenario. |

### Conditional duties and separate reviews

| Review / duty | Case-specific status | Follow-up |
|---|---|---|
| High-risk system obligations | No Article 6 high-risk route identified for the documented purpose. | Reassess if the purpose, context, or role changes. |
| Article 27 FRIA | No trigger established; organizational deployer context is outside scope. | Assess for any future deployment if the relevant trigger may apply. |
| Article 50 transparency | Articles 50(1) and (2) potentially relevant; other listed functions are not in current functionality. | Resolve interface, actor, model/provider, and output-marking questions. |
| GDPR / privacy and data handling | Real-data privacy review not assessed; real data is excluded from current configuration. | Review data path, retention, access, transfers, and provider terms before considering real data. |
| AI literacy / GPAI and other duties | Not assessed or unresolved as described above. | Route to qualified owners if organizational use or exact model/provider details become known. |

## 5. Key findings and evidence limits

| Finding | Evidence / review state | Business implication and limit |
|---|---|---|
| Deterministic audit logic is separate from AI explanation | Project documents describe Python as calculating findings and the hosted model as explaining supplied report content. | This documents the design, not independent assurance that explanations are accurate. |
| The demonstration is synthetic-only and read-only | Project records and architecture describe synthetic CSV inputs and no CRM write-back. | Does not establish readiness for real data, customers, or production. |
| Article 5 and Article 6 routes were not identified for the stated purpose | The retrospective records a preliminary screen against the documented purpose and use. | This is not a determination that the Act as a whole is inapplicable; reassess changed contexts. |
| Article 50 and actor questions remain open | The interface, exact hosted model/provider, and some operator roles are unresolved. | The current record cannot support a complete determination of these duties. |
| Controls and independent review are limited | SEC-001 is not implemented or tested; explanation fidelity and real-data privacy are not assessed; no independent legal reviewer is recorded. | Keep the current scope restriction and obtain further review before expansion. |

## 6. Priority actions and decision gates

These are portfolio follow-up actions, not a statement that every item is a statutory requirement for the current synthetic demonstration.

| Priority | Action / question | Why it matters | Type | Owner / timing |
|---|---|---|---|---|
| Maintain current boundary | Keep synthetic-only and read-only restrictions prominent; do not use real or sensitive CRM data in this configuration. | SEC-001 sensitivity tagging, fail-closed handling, and manual approval are not implemented or tested. | Portfolio condition | Portfolio owner; ongoing and before any change. |
| Resolve system and operator roles | Define the integrated system boundary, who offers or operates each component, branding, professional context, and relevant dates. | Provider and deployer duties depend on activities and roles; facts remain unresolved. | Assessment follow-up | Portfolio owner and prospective deploying organization; before broader use. |
| Review Article 50(1) | Inspect the actual chat experience and determine whether direct-interaction information is needed and who is responsible. | Current materials do not establish the interface condition or provider role. | Legal applicability follow-up | Responsible actor once identified; before broader use. |
| Review Article 50(2) | Identify model/provider, determine applicability and exceptions, and obtain evidence on output marking and detectability. | No marking or test evidence is recorded. | Legal applicability / evidence follow-up | Relevant provider/system owner; before broader use and by applicable date. |
| Confirm model and data path | Record exact model/version, provider configuration, data handling, retention, and transfer terms. | These details are not established; real-data use is not approved. | Evidence / privacy follow-up | Portfolio owner and suppliers; before any real-data or organizational use. |
| Obtain specialist review for a real deployment | Reassess current law, roles, privacy, and sector obligations with qualified reviewers. | This portfolio screen is not legal advice or an organizational assessment. | Decision gate | Prospective deploying organization; before pilot or production. |

## 7. Decision, reassessment triggers, and traceability

**Bounded portfolio disposition:** Retain Variant 1 as a synthetic-data portfolio demonstration only. Do not use real or sensitive CRM data, deploy for customers or in production, write back to CRM, or treat AI explanations as verified audit findings or as the sole basis for business action.

**Decision-maker and date:** Portfolio owner; accepted for the documented MVP scope on 24 November 2026. This is not company risk acceptance, deployment authorization, or a legal-compliance conclusion.

**Reassess before:** real or sensitive data; customer or production use; a new model/provider; a new user group; changed intended purpose; write-back or decision automation; organizational deployment; adaptation to HR/applicant ranking or another Annex III use; or material change in law, guidance, or evidence.

| Source / record | Link | What it supports |
|---|---|---|
| EU AI Act retrospective assessment | [Detailed assessment](eu-ai-act-retrospective-assessment.md) | Provision-level rationale, evidence limits, open issues, and legal-source traceability. |
| EU AI Act project screening record | [Structured project record](eu-ai-act-project-screening-record.md) | Case facts, roles, screening, and project-level evidence links. |
| Project context | [README](../README.md) · [PROJECT-STATUS](../PROJECT-STATUS.md) | Purpose, MVP status, synthetic-only restriction, and limitations. |
| Technical evidence | [Architecture](architecture.md) · [Integration](integration.md) · [Security status](security.md) · [Validation](validation.md) | Components, data flow, security gate status, and reported demonstration evidence. |
| Legal source recorded in assessment | [EUR-Lex consolidated text snapshot](https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng) | Legal text cited in the source assessment; verify the current authentic text before real-world reliance. |

**Review statement:** Prepared by the portfolio author. No company representatives, independent legal reviewer, external auditor, or management approver are recorded. The assessment’s acceptance applies only to its stated portfolio purpose and scope.

## Use limitation

This overview summarizes a bounded, preliminary portfolio screen. It is not a substitute for the detailed assessment, the binding Regulation, an organizational decision, an independent audit, or qualified legal and data-protection advice. Its results are limited to the facts, source snapshot, and scope stated above.
