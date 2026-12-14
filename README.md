# EVIDELTA

**Human-directed AI-assisted software engineering, verification and controlled automation.**

EVIDELTA is a privately developed, evidence-oriented decision-support system. Developed over several months under the direction of Norina Blomenkamp, it combines automated information processing, documented results and systematic validation. Its development provides a practical case study in directing AI-assisted software engineering, detecting implementation defects and retaining human authority over consequential technical decisions.

This repository documents selected engineering achievements and lessons from the project. It is not a source-code release.

## Engineering principles

The project uses established software engineering practices, including:

- **Explicit acceptance criteria:** proposed implementations are assessed against documented requirements and executed checks.
- **Separate adversarial review:** critical review can challenge earlier acceptance decisions and require corrective work.
- **Fail-closed behaviour:** in documented cases, missing prerequisites or inconsistent conditions caused execution to stop rather than produce an unsupported result.
- **Evidence integrity:** missing observations are distinguished from valid results; historical gaps are not silently reconstructed as successful executions.
- **Read-only integration:** an implemented interface was tested for consumption of existing records without changing the underlying record store.
- **Human oversight:** the project owner retains authority over consequential development and release decisions, while routine work can be delegated to AI agents.

These are engineering practices, not claims of novel algorithms or universal safety guarantees.

## Conceptual development workflow

```mermaid
flowchart LR
    H[Human direction] --> A[AI-assisted implementation]
    A --> V[Testing and critical review]
    V --> D[Acceptance decision]
    D -->|Further work needed| A
    D -->|Accepted work| E[Documented engineering result]
    H --- D
```

*Illustrative software development and review workflow, not EVIDELTA's runtime architecture or a complete description of its internal control procedures.*

## Development and validation status

| Area | Evidence maturity | Documented result |
| --- | --- | --- |
| Software engineering | Implemented | A functioning software system and supporting engineering tools were developed and maintained over several months. |
| Functional validation | Test-validated | Executed checks assessed service behaviour, sample-data handling and error responses. |
| Integration and verification | Test-validated | A controlled integration exercise used an existing project instance, including recomputation of a previously recorded result. |
| Operational behaviour | Operationally demonstrated in observed cases | Historical operating records document actual automated executions and responses to failures. |
| Development oversight | Documented engineering practice | Separate internal reviews identified defects, required repairs and challenged earlier acceptance decisions. |

### Selected recorded validation results

| Validation exercise | Recorded result | Scope |
| --- | --- | --- |
| Functional demonstration | **23/23 checks passed** | A running service was exercised through a local network interface using synthetic inputs, including error cases. |
| Controlled integration | **15/15 checks passed** | The integration was exercised against the project's existing instance in a read-only context. |
| Recorded-result recomputation | **Agreement under defined comparison criteria** | A historical result was recomputed using the project's own implementation. Exact output identity is not claimed. |

The integration and recomputation results come from the same controlled exercise; they are not independent validation runs. These are selected historical results, not a current full-system test report or a measure of total test coverage. The underlying evidence is retained privately. The exercises were conducted in the project environment, not by an external auditor.

Successful tests and individual operational observations do not establish reliability at scale or readiness of every component. Some supporting automation has been implemented and tested offline without equivalent live operational evidence for the tested version.

## Operational monitoring and human oversight

I use automated daily status reports delivered through Pushover to monitor system activity. They provide a concise view of data collection, validation, data readiness and whether recalculation is reported as necessary, helping me identify when further investigation may be needed.

<p align="center">
  <img src="assets/operational-monitoring.png" width="640" alt="Authentic German-language mobile daily report dated 12 December 2026: data collection reported 13/13 successful, data validation successful, data readiness OK, monthly decision unchanged, recalculation not required.">
</p>

*Actual mobile status notification received on 12 December 2026, shown under the project’s internal working name, MARKETOS PRIVATE. Cropped for readability only; the report content is unaltered.*

| Report field | Reported status (English translation) |
| --- | --- |
| Data collection | 13/13 successful |
| Market price data date | 11 December 2026 |
| Data validation | Successful |
| Data readiness | OK |
| Distribution corrections | 2 checked |
| Price corrections | 1 checked |
| Monthly decision | 30 November 2026 – unchanged |
| Recalculation | Not required |

This reporting layer supports ongoing human oversight. It is an operational monitoring aid, not a substitute for technical validation or proof that every reported result is correct.

## Engineering case studies

The following are sanitised summaries of documented development events.

### 1. Adversarial review overturned an earlier acceptance

**Challenge:** A development milestone had passed its initial acceptance suite. A separate adversarial review introduced additional test cases and found that the implementation did not satisfy requirements that the initial checks appeared to establish.

**Response:** Acceptance was withheld, the earlier conclusions were revised, and defects were repaired. Further review rounds also identified deficiencies before a subsequent review passed.

**Outcome and lesson:** An apparently successful validation suite was insufficient to establish the broader claim. AI-assisted engineering benefits from review that can challenge earlier conclusions rather than merely confirm them. The reviews were internal; they were not independent third-party audits.

### 2. Preserving evidence integrity after an operational failure

**Challenge:** An external dependency became unavailable during automated operation. Valid results could not be produced for the affected executions.

**Response:** The failure was recorded, and the project owner rejected retrospective reconstruction of the missing observations. Corrective work was directed at future failure handling rather than rewriting the historical record.

**Outcome and lesson:** The missing results remained missing. The project prioritised evidential integrity over the appearance of continuous success. The corrective work is not presented as proof that all similar failures are now prevented.

### 3. Withholding activation after a discrepancy was discovered

**Challenge:** A prepared software change had passed preliminary validation. A further check found that the implementation did not actually satisfy a declared processing requirement.

**Response:** Activation was withheld at that decision point. The discrepancy was documented, and preliminary validation results were retained as evidence of testing rather than proof of operational readiness.

**Outcome and lesson:** The proposed change was not activated at that point. Passing preliminary checks, satisfying the actual requirements and authorising deployment are separate engineering decisions. This case is historical and does not assert the current status of that release.

## Project leadership

**Norina Blomenkamp — Project owner and technical project lead**

I conceived and direct EVIDELTA. My work includes defining requirements, setting acceptance criteria, evaluating proposed technical solutions, directing AI-assisted implementation, coordinating corrective work, assessing engineering risks and approving or rejecting consequential development decisions.

Concrete responsibilities documented in the project history include withholding activation when further review revealed a discrepancy, rejecting retrospective reconstruction of missing observations and requiring corrective work following failed reviews.

AI agents contributed substantially to software implementation, testing, analysis and review. My contribution is the conception, technical direction, evaluation and decision-making required to turn that work into a sustained engineering project. I do not claim sole manual authorship of the code or attribute every project-level achievement to my own unaided work.

## Relevance to AI Safety, AI Control and Independent Verification

EVIDELTA is an applied engineering project, not a completed AI safety research programme. Its development provides practical experience with several problems relevant to AI-assisted engineering and AI control:

- Detecting defects in AI-generated work even after initial validation succeeds.
- Maintaining meaningful human oversight when substantial implementation work is delegated.
- Separating evidence of successful testing from evidence of operational behaviour.
- Correcting unsupported claims and retaining records of negative results.

A potential research direction is to evaluate how different review and oversight arrangements affect defect detection in AI-generated software, including correlated errors between implementation and review agents and circumstances in which oversight fails. These are research questions motivated by the project, not results already established by it.

The project has used separate internal review and controlled recomputation. Neither establishes independent third-party verification. No evaluation against strategically deceptive or adversarially capable AI models, formal verification, general safety guarantee or certification is claimed.

## Evidence and repository scope

The engineering claims are based on existing private development records, executed validation results and documented review decisions. The figures and case studies presented here are summaries of those records, not original test artifacts. Because the implementation and supporting artifacts remain private, a reader cannot independently reproduce or verify the reported results from this repository alone.

This repository documents engineering experience. Proprietary source code, algorithms, data sources, datasets, commercial methods and sensitive implementation details are not released.
