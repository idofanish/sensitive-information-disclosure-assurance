# P01 — Governance and Working Agreement

**Project:** Sensitive Information Disclosure Assurance for LLM Applications  
**Version:** 1.0  
**Status:** Initial baseline

## 1. Governance Objective

Establish lightweight governance and working practices that ensure P01 activities are controlled, traceable, evidence-based and reviewable throughout the project lifecycle.

## 2. Roles and Responsibilities

### Project Owner — Anish
- Own project objectives, scope and priorities.
- Approve requirements and engineering decisions.
- Execute and review project activities.
- Evaluate evidence and approve assurance conclusions.
- Maintain project artefacts and status.

### AI Engineering and Assurance Support — ChatGPT
- Provide technical guidance and engineering recommendations.
- Assist with test strategy, scenario design and evaluation methods.
- Challenge assumptions and identify potential weaknesses.
- Review implementation approaches and evidence.
- Identify limitations and unsupported conclusions.

ChatGPT recommendations must be independently checked against project artefacts and observed results.

## 3. Systems of Record

| Purpose | System | Responsibility |
|---|---|---|
| Project Management | Azure DevOps | Work-item hierarchy, priorities, milestones and execution status |
| Version Control | GitHub | Source code, tests, documentation, configuration and version history |
| Development Environment | Local development environment | Development and test execution |
| Engineering Collaboration | ChatGPT | Engineering collaboration, technical guidance and analytical support |

Azure DevOps is the authoritative source for project progress. GitHub is the authoritative source for version-controlled project artefacts.

## 4. Requirements and Change Control

- Every approved requirement must have a unique identifier.
- Requirements must be clear, testable and traceable.
- Changes to approved requirements must include a documented rationale.
- Material changes must be assessed for impact on scope, risks, tests and assurance claims.
- Approved changes must be reflected in the relevant project artefacts.

## 5. Engineering Change Control

- Changes must be maintained through Git.
- Commit messages should describe the purpose of the change.
- Secrets, credentials and real customer information must never be committed.
- Dependencies must be documented.
- Significant architectural or technical decisions must be recorded.

## 6. Testing and Evaluation Governance

- Tests must trace to requirements, risks or explicitly identified exploratory objectives.
- Expected outcomes must be defined before execution.
- Test data must be synthetic.
- Evaluation metrics must have documented definitions and calculation methods.
- Deterministic and simulation-based results must be distinguishable.
- Evaluator limitations and potential errors must be considered.
- Failed tests and unexpected results must not be silently discarded.

## 7. Evidence Management

Evidence must be:
- Relevant to the assurance claim or requirement.
- Traceable to the corresponding test or evaluation.
- Reproducible where practical.
- Recorded with sufficient execution context.
- Protected against accidental alteration or misrepresentation.

Evidence should include relevant test configurations, execution results, logs, metrics and analysis.

## 8. Risk and Defect Management

- Identified risks must be documented and assessed.
- Defects must be recorded with severity, impact and reproduction information where applicable.
- Failed controls must remain visible in evaluation results.
- Residual risks must be documented rather than assumed resolved.
- Risk acceptance decisions must include justification.

## 9. Review and Acceptance

A work item may be marked Done only when:
- Its acceptance criteria are satisfied.
- Required implementation or documentation is complete.
- Verification or review has been performed.
- Supporting evidence is available.
- Relevant limitations, defects and risks are recorded.
- Associated project documentation and traceability are updated.

## 10. Data and Safety Boundaries

- Synthetic data only.
- No real customer information.
- No production integrations.
- No unauthorized testing against external systems.
- No secrets or credentials in version control.

## 11. Governance Review

This agreement may be revised when project experience reveals a material gap.

Changes must be version-controlled and documented with their rationale.