# Research Proposal

## Title
**A Human-Governed Multi-Agent AI System for Data-Driven Institutional Analytics and Decision Intelligence at ICRI-HEE**

**Institutional setting:** International Council for Research & Innovation in Healthcare, Energy & Environment (ICRI-HEE)  
**Research approach:** Design Science Research and socio-technical evaluation  
**Governance:** Principal Human Authority (PHA) and five advisory AI agents  
**Status:** Proposed research programme; not an approved institutional deployment

## Abstract
Research and innovation institutions coordinate research portfolios, scientific communities, partnerships, financial resources, strategic priorities and institutional assurance. These activities produce heterogeneous records and reports with different definitions, owners and update cycles. This project proposes the design and evaluation of a human-governed multi-agent AI system that supports institutional analytics and decision intelligence through five bounded specialist agents coordinated by an orchestration layer. The Principal Human Authority (PHA) is the sole human authority, chairs team and individual agent meetings, approves governed system changes and retains all institutional decision rights.

The study will follow a Design Science Research approach comprising requirements analysis, architecture and governance design, prototype development using synthetic or explicitly approved data, controlled pilot evaluation and iterative refinement. Evaluation will examine analytical validity, data quality, traceability, task performance, human review burden, usability, reliability, privacy/security controls and governance compliance. The study will compare the multi-agent approach with conventional analytics and single-assistant baselines where feasible; it will not presume that multi-agent orchestration is superior. Expected contributions include a validated institutional reference architecture, five agent specifications, reusable governance controls, an evaluation framework and a phased implementation roadmap for ICRI-HEE.

**Keywords:** institutional decision intelligence; multi-agent AI; business analytics; human-AI collaboration; institutional governance; data provenance; responsible AI; Design Science Research.

## 1. Background and rationale
ICRI-HEE operates across healthcare, energy and environment research and innovation. Effective institutional coordination requires timely, consistent and traceable information about research projects, scientific communities, partnerships, resources, strategic objectives and institutional performance. Fragmented data, inconsistent KPI definitions, manual reporting and weak provenance can reduce the quality and timeliness of management information. Generative AI may assist with synthesis and analysis, but only when role boundaries, evidence standards, privacy controls and human decision rights are explicit.

## 2. Problem statement
The research problem is how to design and evaluate a multi-agent decision-support architecture that improves the quality, completeness, timeliness and traceability of institutional analytics while preserving human authority, accountability, data protection and auditability. The system must avoid unsupported claims, automation bias, data leakage, unauthorized commitments and unclear responsibility.

## 3. Aim
To design, implement as a controlled prototype and evaluate a human-governed five-agent AI architecture supporting data-driven institutional analytics and decision intelligence across ICRI-HEE.

## 4. Objectives
1. Elicit and prioritize institutional decision-support requirements across the five agent domains.
2. Define an institutional data model, KPI dictionary, evidence taxonomy and provenance standard.
3. Design a modular orchestration architecture with five bounded agents and a PHA-controlled approval layer.
4. Implement a provider-independent prototype with deterministic analytics and optional LLM backends.
5. Establish human review, approval, audit, privacy, security and incident-management procedures.
6. Evaluate analytical correctness, traceability, usability, operational performance, risk controls and human workload.
7. Produce a validated reference architecture, implementation roadmap and scale-up criteria.

## 5. Research questions
- **RQ1:** What institutional information needs, decision workflows and governance constraints should shape the five-agent architecture?
- **RQ2:** How can specialist agents coordinate around shared evidence while preserving role boundaries, data lineage and accountability?
- **RQ3:** To what extent does the system improve accuracy, completeness, timeliness and traceability compared with baseline workflows?
- **RQ4:** How do human reviewers assess the usefulness, explainability, trustworthiness and workload implications of agent-generated recommendations?
- **RQ5:** Which technical, organizational, privacy, security and governance controls are necessary for safe staged adoption?

## 6. Research propositions
These propositions will be tested rather than treated as established findings.
- **P1:** A shared KPI dictionary and provenance layer will reduce definitional ambiguity and improve reporting reproducibility.
- **P2:** Bounded specialist agents with explicit handoff contracts will improve task coverage compared with an unstructured single-assistant workflow.
- **P3:** Independent evidence review and mandatory PHA approval will improve traceability and reduce unsupported recommendations reaching decision-makers.
- **P4:** The value of multi-agent orchestration will depend on data readiness, workflow complexity and review burden; conventional analytics may be more efficient for simple tasks.

## 7. System architecture and agent responsibilities
The system comprises an institutional data foundation, orchestration and evidence layer, five specialist agents, an assurance layer and PHA-controlled decision records. The agents are: **A1 Research Project Management** (portfolio, milestones, dependencies and project risks); **A2 Scientific Community and Partnership** (expertise, engagement and collaboration opportunities); **A3 Financial and Resource Management** (approved budget visibility, grants, expenditure and resource scenarios); **A4 Strategic Planning and Decision Intelligence** (strategy alignment, scenario analysis, options and trade-offs); and **A5 Institutional Audit and Reporting** (evidence completeness, consistency, control checks and reporting readiness). All five agents are advisory only.

## 8. Human governance and meeting protocol
PHA is the sole human authority and chairs every team meeting and every individual PHA–agent meeting. A team meeting includes PHA and A1–A5. An individual meeting includes PHA and exactly one selected agent. Team deliberation uses independent assessments, cross-agent critique, responses and synthesis. Individual meetings address a bounded role-specific task. Agent consensus, meeting completion or silence never constitutes approval. Recommendations remain drafts until PHA records an authenticated disposition. A5 provides independent assurance support but cannot formally certify its own work or issue a formal audit opinion.

PHA approval is required for agent activation, source access, data permissions, provider/model selection, prompt or tool changes, external communications, resource commitments, pilot initiation and deployment. The `PHA_NAME` environment variable supports a basic identity name-match only; it is not authentication, MFA or proof of institutional authorization. Production use requires an authenticated identity and controlled approval records.

## 9. Methodology — Design Science Research
### Phase 1: Requirements and baseline
Map stakeholders, decisions, data sources, workflows, current controls and baseline reporting time. Collect only authorized information.

### Phase 2: Design and governance
Develop process models, agent contracts, KPI/data dictionary, role-based access model, evidence taxonomy, threat model, approval matrix, evaluation protocol and architecture decision records.

### Phase 3: Prototype
Begin with synthetic data. Implement ingestion validation, deterministic KPI computation, provenance records, task routing, advisory agent interfaces, evidence checks and report generation. Add real data only after data-owner authorization and privacy/security review.

### Phase 4: Controlled pilot
Select low-risk use cases such as research portfolio milestone summaries or partnership activity reporting. Use read-only access, human verification and parallel comparison with existing workflows. Disable automated write-back and external actions.

### Phase 5: Evaluation
Use benchmark datasets and expert-reviewed reference outputs. Assess quantitative performance and qualitative human factors. Record negative results, disagreements and failure cases. Compare multi-agent workflows with conventional dashboards and single-assistant baselines where feasible.

### Phase 6: Refinement
Resolve critical findings, update controls and documentation, and submit a decision-ready report. Each additional data source, capability and action type requires separate PHA approval.

## 10. Evaluation framework
| Dimension | Measures | Evidence source |
|---|---|---|
| Analytical validity | Calculation error, agreement with reference totals, reproducibility | Test datasets and verified calculations |
| Data quality | Completeness, validity, duplication, freshness and reconciliation exceptions | Data quality reports |
| Traceability | Claims linked to source, timestamp and transformation | Provenance audit |
| Agent performance | Task completion, handoff quality and unsupported-claim rate | Scenario test suite |
| Decision usefulness | Usefulness, actionability and clarity | Structured human evaluation |
| Human factors | Review time, correction rate, workload and automation-bias indicators | Observations and surveys |
| Reliability | Latency, failure rate, retry rate and pilot availability | Run telemetry |
| Governance | Approval compliance, access violations and unresolved findings | Audit logs and control tests |
| Privacy/security | Data minimization, access-control tests and incident findings | Security assessment |

Thresholds will be defined before pilot evaluation. Uncertainty and confidence intervals will be reported where the design and sample size support them.

## 11. Scope and exclusions
**In scope:** institutional analytics; five agent domains; data quality and provenance; task orchestration; evidence review; PHA approvals; reporting; controlled forecasting and scenario analysis; evaluation and governance.

**Out of scope for the initial prototype:** autonomous institutional decisions; payments, transfers or procurement; legal determinations; staff selection or performance decisions; formal audit opinions; autonomous partnership commitments; unrestricted access to personal or confidential data; automated publication; unsupported causal claims; and replacement of existing finance, HR, research or governance systems.

## 12. Ethics, privacy and responsible AI
Obtain institutional review and any required ethics determination before collecting stakeholder data or processing personal information. Apply purpose limitation, data minimization, least privilege, retention limits, access logging, secure storage and incident response. Use synthetic or de-identified data for development where possible. Disclose AI assistance, retain human review, test for misleading outputs and disparate impact, and provide correction routes. External LLM providers must not receive protected institutional data without explicit PHA approval and contractual/security review.

## 13. Limitations
A prototype may not represent production data complexity, integration constraints or adoption conditions. Synthetic data cannot establish institutional impact. Small pilot samples may limit statistical inference. LLM outputs may vary by model version and prompt. Multi-agent coordination may increase latency, cost and review burden. These limitations will be measured and reported.

## 14. Expected contributions and deliverables
The project will produce: requirements and stakeholder map; institutional KPI/data dictionary; architecture and threat model; five agent specifications; a controlled prototype; test and benchmark suite; pilot evaluation; governance and operating handbook; and final research report with implementation roadmap.

## 15. Approval status
This proposal is a research planning document. It does not authorize access to institutional systems, collection of personal data, procurement, deployment, external model processing or operational use. Each such activity requires the relevant institutional approvals, with PHA retaining the system's final human decision authority.
