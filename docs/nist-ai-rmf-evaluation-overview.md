# NIST AI RMF evaluation overview — S02 Variant 1

> This is a business-facing summary of a self-directed portfolio assessment using a voluntary NIST framework. It is not a NIST determination, legal assessment, maturity rating, certification, independent audit, compliance conclusion, or approval to deploy. The linked retrospective contains the full outcome analysis, evidence limitations, and source traceability.

## 1. Document and assessment details

| Field | Record |
|---|---|
| Project / system | S02 CRM Data Quality & Freshness Auditor — Variant 1 |
| Assessment boundary | Retrospective application of NIST AI RMF 1.0 to the documented synthetic-data MVP; no organization or hosted-provider control assessment |
| Document status | Accepted by portfolio owner for stated portfolio purpose; underlying detailed retrospective remains draft for review |
| Assessment owner | Portfolio author |
| Assessment date | 24 November 2026 |
| Overview format updated | 11 December 2026; assessment facts not independently refreshed |
| Shared intake record | No standalone shared intake is present; case context is drawn from the linked NIST project record and retrospective |
| Detailed assessment records | [NIST AI RMF retrospective](nist-ai-rmf-retrospective-assessment.md); [NIST project assessment record](nist-ai-rmf-project-assessment-record.md) |
| Framework baseline | NIST AI RMF 1.0, NIST AI 100-1 (2023) |
| Profile input | NIST AI 600-1, Generative AI Profile, used only as partial input for the explanation component |

## 2. Executive summary — one page

This page summarizes the decision-relevant findings in §5. It is the quick read; §5 provides the supporting detail.

### Headline / Recommendation

**Retain Variant 1 as a synthetic-data portfolio demonstration only; require evidence and accountable organizational review before any expansion.**

### Context

S02 demonstrates CRM data-quality checks with deterministic Python rules and AI-assisted explanations. The NIST assessment covers the documented Variant 1 MVP, not an organizational deployment or the hosted model provider’s controls. The detailed retrospective remains draft for review.

### Key Evidence (3–5 points)

- All **72 Core subcategories** have a disposition: **6 Main focus, 8 Sub-focus, 41 not selected for this MVP stage with rationale, and 17 unable to assess** because relevant evidence was unavailable.
- The reported synthetic run used **202 contacts and 121 deals** and produced **92 provisional missing-owner review flags**; these are not confirmed errors or evidence of real-CRM performance.
- Python determines findings; the hosted model explains report content. Explanation faithfulness and completeness have not been independently evaluated.
- The project reports **11 passing regression tests** from a user-run local test; the assessment did not rerun them. SEC-001 sensitivity tagging, fail-closed handling, and manual approval are planned but not implemented or tested.
- Target Profile entries are proposed portfolio targets. No company-agreed target or organizational risk acceptance is recorded.

### Risks & Trade-Offs

Evidence supports only the bounded synthetic demonstration. Real-data privacy and provider handling, production security, operational monitoring, and formal human review have not been assessed. The 17 unable-to-assess outcomes are evidence gaps, not negative findings; the 41 not selected outcomes reflect this MVP’s scope, not absence of risk.

### Decision / Next Steps

**Decision recorded:** Retain the synthetic-only, read-only demonstration; do not use real or sensitive data, deploy for customers or in production, write back to CRM, or treat AI explanations as verified findings.  
**What to do now:** Maintain this boundary and evaluate explanation quality; define and test SEC-001 before considering real data.  
**Owners:** Portfolio owner for project actions; any prospective deploying organization for operational roles, privacy/provider review, and accountable risk decisions.  
**Timing:** Before real-data or organizational use; no calendar deadline is recorded.  
**Entry gate:** Conduct a new context-specific assessment with relevant company representatives and an accountable decision-maker.
## 3. System and use at a glance

| Item | Documented assessment context |
|---|---|
| Purpose | Demonstrate selected CRM data-quality checks and AI-assisted explanations while keeping finding generation deterministic. |
| Inputs | Synthetic contact, deal, and optional association CSV exports. |
| Processing | Python rules produce structured findings and report artifacts. A FastAPI service and Open WebUI Workspace Tool connect report content to a configured hosted model for explanation. |
| Outputs | Review flags and explanatory text. A documented run on 202 contacts and 121 deals generated 92 provisional medium-severity missing-owner review flags; these are not confirmed errors. |
| Human role | Service is read-only. Documentation expects users to review output, but a formal approval/override workflow is not implemented or evaluated. |
| Data boundary | Synthetic data only. Real or sensitive customer CRM data is not approved for this configuration. |
| Verification state | The repository reports 11 passing regression tests from a user-run local test; they were not independently rerun for this assessment. Explanation fidelity has not been independently evaluated. |
| Key limitations | No production/customer deployment, real-data privacy/provider review, production security evidence, formal human review/override, operational monitoring, or incident-feedback evidence. |

## 4. NIST AI RMF assessment overview

The AI RMF is voluntary. The outcome dispositions and focus labels below are repository-created aids for this case; they are not NIST ratings, maturity levels, or achievement scores.

### Assessment focus and disposition

| Disposition | Count | Business interpretation |
|---|---:|---|
| Selected — Main focus | 6 | Outcomes emphasized as central to the documented MVP. |
| Selected — Sub-focus | 8 | Supporting outcomes assessed alongside the main focus. |
| Not selected for this MVP stage, with rationale | 41 | Reviewed and individually dispositioned; revisit if scope expands. |
| Unable to assess because evidence was unavailable | 17 | Individual information gaps are recorded; do not infer risk or control absence. |
| **Total Core subcategories dispositioned** | **72** | Full outcome-level rationale is in the detailed retrospective. |

### Main assessment focus

The six Main focus points are **MAP 1.1** (purpose and scope), **MAP 2.1** (task and methods), **MAP 2.2** (knowledge limits and human use of output), **MAP 3.3** (system boundary), **MEASURE 2.9** (evaluation), and **MANAGE 1.1** (bounded proceed decision).

The eight Sub-focus points are **MAP 1.6, MAP 2.3, MAP 4.2, MEASURE 1.1, MEASURE 2.1, MEASURE 2.5, MEASURE 2.7, and MEASURE 2.10**. These support the primary review, including data, evaluation, and hosted-model boundary considerations.

NIST AI 600-1 was used as **partial input** for the generative explanation component; it was not treated as a profile for the full CRM workflow or a source of automatic project targets. The dated search found no published NIST profile for the full bounded CRM scenario.

### Result interpretation

“Not selected” records a stage-specific tailoring choice and rationale, not absence of risk. “Unable to assess” records missing evidence. Target Profile statements are proposed portfolio targets; no company representatives developed or approved them.

## 5. Key findings and evidence limits

| Finding | Evidence / review state | Business implication and limit |
|---|---|---|
| Deterministic audit logic is distinct from AI explanation | Project documents and architecture describe Python as determining findings and the hosted model as explaining supplied report content. | Project-authored documentation; not independent assurance that explanations are accurate. |
| Synthetic demonstration exists | Reported run covered 202 contacts and 121 deals and generated 92 provisional review flags. | Flags are not confirmed errors; this does not demonstrate real-CRM performance. |
| Test evidence is bounded | Project records 11 passing regression tests from a user-reported local run. | Not independently rerun; no clean-environment or CI verification is claimed here. |
| Explanation quality remains unverified | No independent evaluation establishes that explanations are faithful, complete, or free of unsupported statements. | Do not rely on AI explanations as verified audit findings or as the sole basis for business action. |
| Data/security gate is incomplete | SEC-001 sensitivity tagging, fail-closed handling, and manual approval are planned but not implemented or tested. | Real or sensitive data is not approved for this configuration. |
| Organizational operation is outside scope | No company representatives, organizational risk owner, production deployment, real-data privacy review, or operational monitoring evidence is included. | This is not an organizational risk assessment or acceptance decision. |

## 6. Priority actions and decision gates

These are portfolio follow-up actions and gates for future use. They are not NIST-mandated tasks or company-approved remediation items.

| Priority | Action / question | Why it matters | Type | Owner / timing |
|---|---|---|---|---|
| Maintain current boundary | Keep synthetic-only, read-only restrictions prominent; do not use real or sensitive CRM data in this configuration. | Current evidence supports only a bounded demonstration; SEC-001 is incomplete. | Portfolio condition | Portfolio owner; ongoing. |
| Evaluate explanations | Compare generated explanations against deterministic findings, including unsupported claims and omitted coverage caveats. | Explanation faithfulness is not independently evaluated. | Recommended evaluation | Portfolio owner; before relying on explanations beyond the demonstration. |
| Implement data gate before real-data consideration | Define and test sensitivity tagging, fail-closed handling, and manual approval. | The planned gate is absent. | Prerequisite for considering real-data use | Portfolio owner; before any real-data path. |
| Review provider and data handling | Identify exact model/provider and review processing, retention, access, security, and version changes. | Current configuration and hosted-service terms are not established. | Evidence / privacy follow-up | Portfolio owner and relevant provider; before organizational use. |
| Define operational human review | If adopted by an organization, define responsible roles, review/override, incident, and feedback processes. | No organization or operational process was assessed. | Deployment decision gate | Prospective deploying organization; before pilot or production. |

## 7. Decision, reassessment triggers, and traceability

**Bounded portfolio decision:** Retain Variant 1 as a synthetic-data portfolio demonstration only. Do not use real or sensitive CRM data, deploy for customers or in production, write back to CRM, or rely on AI explanations as verified audit findings or as the sole basis for business action.

**Decision-maker and date:** Portfolio owner; documented 24 November 2026. This is not organizational risk acceptance.

**Organizational risk acceptance / Target Profile approval:** Not recorded. Target Profile entries are proposed portfolio targets, not company-agreed commitments.

**Reassess if:** purpose, data, model/provider, integration, user group, system capability, deployment setting, or lifecycle stage changes; real data, customer use, or production is proposed; new impact or test evidence appears; organizational operation is considered; or NIST revises the framework/profile sources used.

| Source / record | Link | What it supports |
|---|---|---|
| NIST AI RMF retrospective assessment | [Detailed outcome analysis](nist-ai-rmf-retrospective-assessment.md) | 72-outcome dispositions, row-level rationale, evidence register, actions, and limitations; remains marked draft for review. |
| NIST AI RMF project assessment record | [Structured project record](nist-ai-rmf-project-assessment-record.md) | Profile search, assessment scope, decisions, focus references, and sign-off status. |
| Project context | [README](../README.md) · [PROJECT-STATUS](../PROJECT-STATUS.md) | Purpose, MVP status, synthetic-only restriction, and limitations. |
| Technical / validation evidence | [Architecture](architecture.md) · [Security](security.md) · [Validation](validation.md) | Component boundaries, security gate status, and reported test/demo evidence. |
| NIST sources | NIST AI RMF 1.0 (NIST AI 100-1, 2023); NIST AI 600-1 (partial input only) | Framework baseline and generative-AI context; source details are in the retrospective. |

**Review statement:** The overview and structured project assessment record were accepted by the portfolio owner for the stated portfolio purpose on 24 November 2026. The detailed retrospective remains draft for review. No company review, independent audit, or control-effectiveness verification is claimed.

## Use limitation

This overview summarizes a bounded retrospective application of a voluntary framework. It does not establish organizational risk acceptance, a company-agreed Target Profile, legal compliance, certification, model reliability, control effectiveness, privacy/security readiness, or production readiness.
