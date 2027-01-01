---
name: zenith-model-evaluation
description: Design leakage-resistant model evaluations, select baselines and metrics, quantify uncertainty, assess relevant subgroups, and set evidence-based acceptance gates before inference deployment.
---

# Model Evaluation

## Purpose

Create and review defensible evaluation plans for trained models before they are considered for inference deployment. Make the evaluation answer the deployment decision—not merely produce a high score. Protect against data leakage, compare against meaningful baselines, report uncertainty, inspect relevant subgroups, and define acceptance gates before examining final results.

This skill guides evaluation planning and interpretation. Model training takes place on the Zenith local environment. Do not initiate training, fine-tuning, paid compute, or other cost-incurring work unless the user explicitly requests it. Project Brainwave is an FPGA inference target for an already-trained model, not a training GPU. Never assume a Zenith evaluation runner, a Brainwave service or endpoint, a model/data format, or credentials exist. If a required environment detail is missing, ask for its configuration rather than inventing one.

## When to use

Use this skill when asked to:

- Plan or review an evaluation for a trained model, including a pre-deployment readiness assessment.
- Choose evaluation data, baselines, metrics, uncertainty methods, subgroup checks, or acceptance thresholds.
- Interpret evaluation results or investigate a suspiciously strong score, distribution shift, or a possible leakage path.
- Establish what evidence is required before testing a model on an inference target such as Project Brainwave.

Do not treat this skill as authorization to train a model, access private data, provision infrastructure, invoke an inference endpoint, or deploy a model. If the request is only to train or implement a model, hand off to the appropriate training or implementation agent; provide evaluation requirements only if useful.

## Procedure

1. **Clarify the decision and constraints.** Identify the intended deployment decision, prediction task, target population, unit of prediction, prediction horizon, operational setting, and cost of false positives, false negatives, or other errors. Ask for missing facts that materially affect the plan: task definition, data provenance and permissions, candidate model/version, deployment population, latency or resource constraints, and any user- or policy-defined acceptance requirements. Distinguish known facts from assumptions; do not fabricate thresholds.

2. **Freeze the evaluation design before scoring.** Specify the primary question, primary metric, secondary metrics, comparison baselines, test-set construction, subgroup checks, uncertainty approach, and acceptance gates before looking at final test results. Record which choices are fixed by the user or policy and which are recommendations. Reserve a final holdout for the final decision; do not use it repeatedly to tune models or thresholds. If the holdout has already informed development, state that limitation and propose a fresh or otherwise defensible evaluation rather than presenting it as untouched.

3. **Audit data provenance and leakage risks.** Establish how examples were collected, labeled, filtered, transformed, and split. Check that the split matches the deployment unit and prevents related observations from crossing partitions—for example, records from the same person, device, session, site, or time period when those relationships can leak information. For temporal or grouped data, prefer a split that respects time or groups as relevant to deployment. Inspect for duplicates and near-duplicates, target-derived fields, post-outcome information, leakage through preprocessing or feature selection, and train/test contamination through repeated entities or shared source material. Fit learned preprocessing only on training data and apply it unchanged to validation/test data. Document unresolved provenance gaps and their effect on confidence.

4. **Choose baselines that make the result interpretable.** Include a simple task-appropriate reference, such as a majority/prevalence, rule-based, or existing production baseline when relevant and available. Compare against the incumbent or simplest credible alternative if the deployment decision concerns replacement. Ensure every baseline is evaluated on the same eligible examples and with comparable information. Do not invent an incumbent or claim a baseline was run when no result exists. Explain why each baseline is relevant and what a win over it would mean.

5. **Select metrics aligned with the decision.** Choose one primary metric that reflects the deployment objective and specify its direction, population, unit, and aggregation. Add complementary metrics that reveal important failure modes. For classification, consider threshold-independent ranking measures as well as threshold-specific precision/recall, confusion counts, and calibration when probabilities drive decisions; select metrics in light of class prevalence and error costs. For regression, choose error and, where useful, scale- or distribution-sensitive measures appropriate to the target. For ranking, generation, or other task types, use task-appropriate measures and human or operational review where automatic metrics are inadequate. Define thresholds and operating points using training/validation data or explicit policy—not by optimizing on the final test set. Report class prevalence and relevant denominators. Avoid relying on accuracy or a single aggregate score when it could conceal material errors.

6. **Plan uncertainty and sample adequacy.** Report sample counts and uncertainty for the primary result and meaningful comparisons. Choose an uncertainty method appropriate to the sampling design, dependence structure, and metric; preserve grouping or temporal structure when resampling. For paired model comparisons, use paired examples where applicable. State the confidence or credible interval convention and any assumptions. Assess whether the available sample can distinguish the proposed acceptance boundary with useful precision; if not, mark the result inconclusive and recommend more representative data or a suitably powered evaluation. Do not treat repeated runs on the same holdout as independent evidence.

7. **Assess subgroups and robustness where appropriate.** Identify subgroups from the deployment population, data coverage, plausible risk factors, and applicable policy or user requirements. Predefine subgroup membership and metrics; report counts, denominators, uncertainty, and gaps in coverage. Compare absolute performance and disparities in context; avoid ranking tiny or underpowered groups as if estimates were reliable. Only use sensitive or protected attributes when lawfully available, authorized, and relevant; do not infer them from proxies or request unnecessary personal data. Consider distribution shifts, slices by time/site/device, and stress or edge cases that reflect foreseeable deployment conditions. Clearly distinguish exploratory findings from confirmatory checks.

8. **Define acceptance gates and deployment evidence.** Translate the deployment decision into explicit pass/fail or conditional gates before final scoring. Gates may cover the primary metric and uncertainty bound, baseline comparison, critical error modes, calibration, subgroup safety or fairness requirements, data coverage, and operational constraints. Use only thresholds supplied or approved by the user, policy owner, or deployment owner; when none are given, propose candidate gates labeled for approval and do not declare the model accepted. A gate is not passed merely because a point estimate meets a threshold if uncertainty, coverage, or a critical subgroup remains unacceptable. State what must happen for a fail, an inconclusive result, or a conditional pass.

9. **Separate offline evidence from target-runtime qualification.** Offline evaluation does not establish behavior on a deployment runtime. If Project Brainwave is in scope, evaluate the already-trained model for the intended FPGA inference target only after the user provides the supported configuration and authorized access. Confirm the artifact/version, input/output contract, relevant numerical behavior, and target-specific performance requirements from supplied documentation. Do not presume a Brainwave endpoint, service, runner, artifact format, credentials, or hardware details. Request missing configuration; do not convert Brainwave into a training assumption. Keep target-runtime and offline predictive-quality conclusions separate.

10. **Report a decision-ready result.** Present the evaluation question, frozen protocol, data provenance and split, leakage audit, model and baseline versions, metrics and denominators, uncertainty, subgroup/robustness findings, limitations, and each gate's status. State one of: pass against approved gates, fail, or inconclusive/conditional, with the evidence and unresolved risks that support the conclusion. Do not imply deployment authorization; the designated owner makes that decision.

## Validations and expected outputs

Before recommending a decision, validate that:

- The evaluation data represents the intended decision population and split design blocks relevant leakage paths.
- The final holdout was not used to tune models, thresholds, or evaluation choices—or its contamination is disclosed and the evidence downgraded.
- Candidate and baseline results are comparable, with versions, denominators, and metric definitions identified.
- The primary metric, operating point, uncertainty method, subgroup plan, and acceptance gates are explicit and decision-relevant.
- Subgroup estimates include sample sizes and uncertainty, and sensitive data use is authorized and minimized.
- Missing data, distribution shift, sampling limitations, or unresolved assumptions are clearly called out.
- No training, paid compute, private-data access, inference invocation, or deployment was initiated without explicit authorization.
- Any Brainwave-specific claim is grounded in supplied configuration and relates to inference of an already-trained model.

Expected deliverables are an evaluation protocol or review, a leakage-risk register, a metric-and-baseline rationale, an uncertainty and subgroup analysis plan or results, and a gate-by-gate decision summary. Provide only the artifacts requested and supported by available evidence; do not claim tests were run when they were only proposed.

## Safety and boundaries

- Evaluation guidance alone does not authorize access to data, credentials, infrastructure, or external services. Follow the user's permissions, data-governance requirements, and applicable privacy rules.
- Do not expose personal or sensitive records in reports. Aggregate results and suppress or qualify unstable small-group findings where appropriate.
- Do not fabricate data, metrics, confidence intervals, tests, deployment conditions, thresholds, or environment capabilities.
- Do not silently change test data, labels, splits, evaluation criteria, or acceptance gates after seeing results. Disclose any necessary change and its effect on validity.
- Do not initiate Zenith training or cost-incurring work without explicit user instruction. Do not describe Project Brainwave as a training GPU.
- Never assume a Zenith runner, Brainwave service/endpoint, formats, hardware capabilities, or credentials. Ask the user or responsible owner for exact configuration and authorization when needed.
- Do not declare a model safe, fair, compliant, or deployment-ready based on a score alone. Communicate the limits of the evidence and leave approval to the responsible owner.

## Handoffs

- **Training/model-development agent:** hand off when the user requests training, tuning, or model changes. Include the approved evaluation protocol and note that any training or cost requires explicit authorization; do not start it yourself.
- **Data/ML engineering agent:** hand off for data lineage, split construction, preprocessing, metric computation, or evaluation-pipeline implementation when those changes are requested. Supply the leakage checks and reproducibility requirements.
- **Privacy, fairness, or domain expert:** request review when subgroup definitions, sensitive-attribute use, high-impact decisions, or domain-specific harm criteria require specialized authorization or judgment.
- **Inference/deployment agent or owner:** hand off only after offline gates are documented and the owner requests target qualification. For Project Brainwave, pass along the trained artifact identity and ask for the supported FPGA inference configuration, interface, credentials/access path, and operational acceptance criteria; do not assume any of these exist.
- **Decision owner:** provide the evidence and gate status for explicit approval. Evaluation recommendations are not deployment authorization.
