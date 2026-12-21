# Jonathan Galeas | AI Systems & Automation Portfolio

**Technical operations · AI-assisted systems design · Controlled execution · Evidence-based delivery**

[GitHub profile](https://github.com/jgaleas173-aios) · [LinkedIn](https://www.linkedin.com/in/jonathan-galeas/) · [Conceptual project map](architecture-overview.md) · **[Try the Gateway demo](https://jgaleas173-aios.github.io/ai-automation-portfolio/demos/drawing-approval.html)**

I lead requirements, architectural decisions, workflow design, and evidence reconciliation in personal AI-assisted engineering projects. My background in engineering document control informs an approach built around **scope, provenance, revision integrity, and explicit human authority**.

This is a portfolio of **case studies**, not a source-code release or a claim of production-grade systems.

## Start here: DIGITAL TWIN

**[DIGITAL TWIN — Cognitive Decision Support](case-studies/digital-twin.md)**

A personal assistant should be able to explain why today's evidence points away from yesterday's preference. The DIGITAL TWIN design keeps the historical record separate from the recommendation and leaves the decision with the person.

I tested one part of that design. When should the assistant ask for human review? On **192 synthetic payment scenarios**, the revised prototype caught 68 missed reviews and removed eight false alarms. [See the before-and-after results and scoring limits](case-studies/digital-twin.md#offline-verification).

**Status** · The r9 offline review is complete. Personal prediction remains untested, and live use is on hold.

## Selected engineering work

| Case study | Problem addressed | Publicly documented evidence |
| --- | --- | --- |
| **[DIGITAL TWIN](case-studies/digital-twin.md)** | Personal AI can confuse historical memory, inference, and recommendation. | [Offline review results](case-studies/digital-twin.md#offline-verification), [source inventory](case-studies/digital-twin.md#source-inventory) and the [proposed architecture](case-studies/digital-twin.md#conceptual-architecture). |
| **[AI OS Gateway](case-studies/ai-os-gateway.md)** | Can an assistant substitute a different drawing revision after approval? | [Try the interactive demo](https://jgaleas173-aios.github.io/ai-automation-portfolio/demos/drawing-approval.html) or [read the four results and comparison tests](case-studies/gateway-drawing-approval.md). |
| **[AI OS Control Center](case-studies/ai-os-control-center.md)** | Project dashboards can be mistaken for approval or execution authority. | Private source and repository-level static checks were inspected; no live runtime validation claimed here. |
| **[WorkflowKits](case-studies/workflowkits.md)** | Multi-stage AI development can lose scope, review independence, or its evidence trail. | A private source archive and governing documents were inspected; no fresh CI run established. |

[**How the projects relate (conceptual architecture)**](architecture-overview.md)

## What I do

**Requirements and technical decisions.** Define outcomes, constraints, acceptance criteria, and the difference between a reversible experiment and an authorized change.

**AI-assisted implementation coordination.** Use coding models and development tools while maintaining separate planning, implementation, and review responsibilities. I do not represent generated code as unaided work.

**Document and evidence control.** Track the source revision, test context, review status, and unresolved blockers rather than treating an attractive demonstration as proof of reliability.

**Operational context.** Bring engineering document-control experience to technical systems, construction technology, and responsible automation.

## Evidence standards

A **documented design** is a statement of intent. An **inspected artifact** is evidence of what exists at a particular revision. A **passing check** applies only to the checks and version actually run. **Independent review** and **owner acceptance** are separate determinations.

Every case study names important limitations. The interactive Gateway demo displays recorded results from synthetic tests. It cannot issue drawings or run the private Gateway. No production security certification or universal correctness claim is implied.

## Scope and access

The operational source repositories are intentionally private to protect working artifacts, security controls, and personal data. The public materials are independently written summaries with selected, non-sensitive technical explanations. The projects are not necessarily integrated into a single deployed product.

For hiring teams, start with [DIGITAL TWIN](case-studies/digital-twin.md), then review the [project map](architecture-overview.md) and the other case studies based on the role.

*Original portfolio dated October 8, 2026. Updated December 20, 2026 with the DIGITAL TWIN offline results and Gateway drawing walkthrough.*
