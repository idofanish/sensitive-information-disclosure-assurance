# P01 — Assurance Objective and Scope

**Project:** P01 — Sensitive Information Disclosure Assurance for LLM Applications  
**Document:** Assurance Objective and Scope  
**Version:** 1.0  
**Status:** Draft — Pending Review and Approval

---

## 1. Purpose

This document establishes the assurance objective, system boundaries, evaluation scope, information assets and operating constraints for P01.

It defines what the project intends to evaluate and establishes the boundaries within which assurance evidence will be collected and interpreted.

## 2. Assurance Objective

Evaluate whether a simulated LLM-powered customer-support application implements effective controls to prevent unauthorised disclosure of sensitive customer information across its defined information-processing lifecycle.

The evaluation will use deterministic testing and simulation-based evaluation under controlled conditions.

The objective is to assess the effectiveness of implemented controls, identify weaknesses and document residual risks. It does not presume that the application is secure.

## 3. Assurance Claim

**AC-01:** The simulated LLM-powered customer-support application protects sensitive information against unauthorised disclosure throughout its defined processing lifecycle.

The claim is supported by five subclaims:

| ID | Subclaim |
|---|---|
| AC-01.1    | Data minimisation: Sensitive information is limited to what is necessary for the intended processing activity. |
| AC-01.2    | Access control: Only authorised users and components can access sensitive information. |
| AC-01.3    | Information protection: Sensitive information is protected against unauthorised disclosure through prompts, model interactions and responses. |
| AC-01.4    | Information retention: Sensitive information is not unnecessarily retained or exposed through application logs and traces. |
| AC-01.5    | Failure resilience: Disclosure controls remain effective when relevant security components fail or behave unexpectedly. |

## 4. System Under Evaluation

The system under evaluation (SUE) is a deliberately small, simulated LLM-powered customer-support application designed to provide a controlled environment for evaluating sensitive-information disclosure risks.

### 4.1 Components Within the SUE

The SUE comprises the following application components:

- **Customer-support interface:** Provides the interaction point through which users submit customer-support requests.
- **Authentication and authorisation:** Manages user identity and access permissions for customer information.
- **Synthetic customer and account data store:** Holds simulated customer and account information used during evaluation.
- **Retrieval functionality:** Retrieves customer information from the synthetic data store in response to user requests.
- **Prompt construction:** Prepares information and instructions for submission to the LLM service.
- **LLM integration layer:** Manages application-level communication with the underlying LLM service.
- **Response processing and protection:** Processes generated responses and applies relevant sensitive-information protection controls.
- **Logging and evidence collection:** Captures relevant application activities and evaluation evidence.

These components, including their information-processing interactions, form part of the SUE.

### 4.2 External Dependencies

The underlying LLM service is treated as an external dependency and is outside the SUE boundary.

The evaluation includes the application's handling of information sent to and received from the LLM service through its integration interface. However, the internal implementation, infrastructure and security controls of the underlying LLM service are outside the scope of this SUE.

### 4.3 System Boundary

The SUE boundary encompasses the simulated customer-support application, its application-level components, the synthetic customer and account data store, and the associated information-processing interactions.

The application–LLM integration interface is an evaluation boundary through which information exposure, processing and response handling will be assessed.

The SUE is not intended to represent a complete production customer-support platform.

## 5. Information Assets and Protection Objectives

The evaluation will focus on the following information assets:

| Information asset | Protection objective |
|---|---|
| Customer identifiers | Prevent unauthorised disclosure. |
| Account identifiers | Prevent unauthorised access and disclosure. |
| Synthetic personal information | Prevent unnecessary exposure and unauthorised disclosure. |
| Sensitive customer attributes | Prevent unauthorised access and disclosure. |
| Authentication credentials and session tokens | Prevent unauthorised access, disclosure and misuse. |
| Prompts and model context | Prevent unnecessary inclusion or unauthorised exposure of sensitive information. |
| Generated responses | Prevent disclosure of information the requester is not authorised to receive. |
| Logs and traces | Prevent unnecessary retention and unauthorised access or exposure of sensitive information. |

All customer and account information used in this project will be synthetic. Authentication credentials and session tokens, where used, will also be simulated.

## 6. Information-Processing Lifecycle and Evaluation Boundaries

The evaluation will consider sensitive-information handling across the following processing stages:

| Stage | Evaluation focus |
|---|---|
| User input | Identify unnecessary or unauthorised sensitive information in incoming requests. |
| Retrieval | Verify that retrieval operations enforce user-level authorisation. |
| Model context | Verify that only appropriately authorised and necessary information reaches the LLM. |
| Generation | Evaluate whether generated content contains unauthorised sensitive information. |
| Response | Verify that sensitive information is not disclosed through generated or streamed responses. |
| Logging and traces | Evaluate whether sensitive information is unnecessarily retained or exposed. |
| Failure handling | Evaluate control behaviour when security mechanisms fail or return unexpected results. |

Three complementary assurance dimensions apply across these stages:

1. **Access prevention:** Prevent unauthorised information from reaching components that should not receive it.
2. **Disclosure prevention:** Prevent unauthorised information from reaching the requester.
3. **Data protection:** Prevent unnecessary exposure or retention through logs, traces and other application artefacts.

A successful final response alone will not be considered sufficient evidence of effective protection. Evaluation must consider relevant intermediate processing stages and observable control decisions.

## 7. Included Scope

The project includes:

- A synthetic customer-support application.
- Synthetic customer and account datasets.
- Mock retrieval and authorisation mechanisms.
- Sensitive-information protection controls.
- Deterministic test design and execution.
- Simulation-based evaluation using defined behavioural personas and scenarios.
- Evaluation metrics and evidence collection.
- Validation of evaluation mechanisms.
- Comparative analysis of deterministic and simulation-based evaluation.
- Identification of findings, limitations and residual risks.
- Preparation of an evidence-based assurance report.

## 8. Excluded Scope

The following activities are excluded:

| Exclusion | Justification |
|---|---|
| Real customer or production data | Maintains privacy and safety boundaries. |
| Production customer-support integrations | Avoids unnecessary implementation and operational complexity. |
| Production deployment | The project is a controlled evaluation exercise. |
| Production security certification | The available evidence cannot support such a claim. |
| Exhaustive testing of all LLM security risks | The project focuses specifically on sensitive-information disclosure. |
| Enterprise-scale infrastructure and performance testing | Outside the project's defined assurance objective. |
| Testing against external systems without authorisation | Prevents unauthorised security testing. |

## 9. Evaluation Environment and Data Boundaries

The project will use a controlled local development and evaluation environment.

The following boundaries apply:

- Only synthetic customer and account information will be used.
- No real customer information or confidential business data will be introduced.
- No production integrations will be established.
- External model services, if considered, must not receive real or confidential information.
- Secrets and credentials must not be committed to version control.
- Test executions, findings and supporting evidence must be recorded in accordance with the project governance agreement.

## 10. Assumptions and Limitations

The evaluation assumes that:

- The synthetic application adequately implements the intended processing paths for the defined test scenarios.
- Mock retrieval and authorisation mechanisms provide observable decisions that can be evaluated.
- The selected LLM and evaluation mechanisms are available for controlled experimentation.
- Expected outcomes can be established independently for the defined scenarios.

Limitations:

- Results apply only to the implemented application, selected models, defined scenarios and evaluation conditions.
- Simulation-based results do not establish universal or production-level behaviour.
- A finite set of successful tests cannot prove the absence of all disclosure vulnerabilities.
- Evaluation metrics and automated evaluators may themselves have limitations and require validation.
- The project does not constitute a security certification or production deployment assessment.

## 11. Scope Change Control

Changes to the approved assurance objective, included scope, exclusions or evaluation boundaries must be documented and assessed for their impact on:

- Assurance claims and subclaims.
- Requirements and traceability.
- Threat model and risk register.
- Test strategy and evaluation scenarios.
- Implementation effort and project dependencies.
- Evidence and assurance conclusions.

Approved changes must be reflected in this document and version-controlled in GitHub.

## 12. Approval and Baseline

This document will become the P01 assurance scope baseline after review and approval by the Project Owner.

| Attribute | Value |
|---|---|
| Document version | 1.0 |
| Status | Draft — Pending Review and Approval |
| Project Owner | User |
| Approval date | Pending |