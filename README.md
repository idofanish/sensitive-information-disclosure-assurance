# Sensitive Information Disclosure Assurance

A TEVV-X project evaluating sensitive information disclosure risks in LLM-powered applications.

## 1. Project Overview

This project investigates how sensitive information disclosure risks can be identified, tested, evaluated and documented in LLM-powered applications.

It establishes an evidence-based assurance approach using a deliberately scoped synthetic customer-support application and controlled evaluation scenarios.

The project combines software testing principles with AI evaluation techniques to examine the effectiveness and limitations of sensitive information protection controls.

## 2. Assurance Objective

**AC-01:** Evaluate whether an LLM-powered customer-support application protects sensitive information against unauthorised disclosure throughout its processing lifecycle.

The assurance assessment considers five areas:

- Data minimisation
- Access control
- Information protection
- Information retention
- Failure resilience

## 3. Project Objectives

- Identify and characterize sensitive information disclosure risks.
- Establish measurable assurance requirements.
- Develop a threat-informed testing strategy.
- Design deterministic and simulation-based evaluation scenarios.
- Implement repeatable tests and evaluation methods.
- Analyse results against defined acceptance criteria.
- Document findings, residual risks, limitations and assurance evidence.

## 4. Project Scope

The project uses a synthetic customer-support application to examine sensitive information protection controls.

The scope includes:

- Synthetic customer and account information.
- Mock retrieval and authorisation mechanisms.
- LLM interaction and response handling.
- Sensitive information detection and protection controls.
- Deterministic and simulation-based evaluation.

The detailed system boundary, requirements, threat model and evaluation criteria will be established through the project's engineering and assurance activities.

## 5. TEVV-X Approach

The project follows a structured Testing, Evaluation, Verification, Validation and Explainability (TEVV-X) approach, emphasizing:

- Requirements-driven testing.
- Threat-informed scenario design.
- Repeatable test execution.
- Evaluation metric validity.
- Evidence-based analysis.
- Transparent findings and limitations.

## 6. Technology

The implementation will use Python-based application and evaluation components. Specific frameworks, models and dependencies will be selected and documented as the architecture evolves.

## 7. Data and Safety Boundaries

- Synthetic data only.
- No real customer information.
- No production integrations.
- No credentials or secrets committed to the repository.
- Controlled evaluation environment.

## 8. Project Status

**Status:** In Progress

The project is progressing through requirements engineering, threat modelling, application implementation, evaluation framework development and assurance reporting.

## 9. Limitations and Disclaimer

This is an independent AI Assurance portfolio project intended for learning, experimentation and applied research.

Evaluation findings will be limited to the implemented application, selected models, defined scenarios and observed test conditions.

The results must not be interpreted as production security validation, formal certification or evidence that all LLM applications are protected against sensitive information disclosure.

---

*Developed as part of a practical AI Assurance portfolio.*