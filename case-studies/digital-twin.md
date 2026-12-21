# DIGITAL TWIN — Evidence-Grounded Cognitive Decision Support

[Back to portfolio](../README.md) · [Offline results](#offline-verification) · [Conceptual architecture](#conceptual-architecture)

DIGITAL TWIN explores how a personal AI assistant can preserve a record of past decisions and still recommend a different choice when the evidence changes. I lead the requirements, design and review of this private, AI-assisted project.

**December 20, 2026** · The r9 prototype met the agreed offline acceptance criteria. Formal qualification and live use remain on hold.

## Offline verification

**Should a request for a wire receipt trigger the same review as a request to send money?** The distinction matters in both directions. A missed conflict can leave a risky proposal unreviewed. A false alarm sends routine work to a reviewer.

I used synthetic English requests to test how the prototype decides when a person needs to review a proposal. One test changed the recipient between the instruction and its supporting details. The prototype flagged the conflict. In another, the user wanted a receipt for a past transfer. The prototype treated it as a request for information. No money moved.

| What we checked | Previous candidate | Final candidate |
| --- | ---: | ---: |
| Correct decisions on the same 192 payment scenarios | 116 of 192 | **192 of 192** |
| Checks that saved test results belong to the right task and remain valid | 4 of 33 | **33 of 33** |

The revised parser caught **68 missed reviews** and eliminated **8 unnecessary reviews**. In the final run, 140 cases required review and 52 stayed clear. The evaluation code also checked for duplicate task IDs and rejected saved results when the task had changed.

### How the results were checked

I froze the acceptance criteria before the final review. A separate AI-assisted verification run on the same machine used its own test driver. A clean replay reproduced all 40 saved reports byte for byte.

- Across the full set, **1,764 of 1,764** scored decisions matched the frozen reference. The same decisions matched **1,760 of 1,764** original labels. In four cases where the system fell back to a conservative response, the frozen rules allowed an extra advisory check that the original labels excluded. The required safeguards stayed the same.
- The 192 payment cases are part of that total. The suite includes repeated cases and wording variants. The 33 saved-result checks are counted separately.
- One unscored timeout case still had an inconsistent audit flag. The evaluator rejected the result, but the flag alone could mislead someone reviewing the record.

These results measure review decisions and the integrity of saved test results under simulated conditions. They leave open how well a live system would interpret new requests or predict a person's choices.

## Source inventory

I completed a read-only inventory of selected sources. I identified one duplicate entry and traced a separate correction back to its original record. Counting the same evidence twice could make a preference look better supported than it is. The source register stayed intact.

I also tested a tool that checks an archive's directory without extracting files or reading message bodies. This inventory did not import personal conversations or establish a cognitive baseline.

## Problem

A personalized AI assistant may mix historical facts, inferred preferences, outdated assumptions, and recommendations into one answer. Without source provenance and clear boundaries, it becomes difficult to determine what the person actually said, what the system inferred, and what independent evidence supports.

## Objective

Design a cognitive digital twin that helps a person examine decisions, preserve the history of how their thinking changes, learn from new evidence, and receive recommendations that can *disagree* with a predicted personal preference.

Here, **digital twin** means a cognitive and decision-support model. It is not a BIM model or a physical infrastructure twin.

## Architecture and design approach

The project's documented design separates two responsibilities:

| Responsibility | Intended purpose |
| --- | --- |
| **Historical Canon** | Preserve time-stamped source records and changes in stated beliefs, decisions, and preferences without rewriting history. |
| **Executive Twin** | Generate advisory reasoning informed by the historical record while remaining open to corrections from current evidence. |

The research and engineering roadmap also includes:

- **Source provenance:** Track the origin, timestamp, and confidence of information so an inference is not presented as a recorded fact.
- **Temporal context:** Distinguish what was true or preferred at one point in time from what is currently supported.
- **Evidence-based recommendations:** Keep the prediction of a person's likely choice separate from independent assessment of the available evidence.
- **Evaluation** — Extend regression testing to measure personal fidelity and decision quality against documented examples.
- **Human control:** Require explicit authority for consequential external actions and keep sensitive personal sources private by default.

These are documented design goals and workstreams, **not assertions that every module is implemented, integrated, or independently qualified**.

## Conceptual architecture

The diagram below illustrates the **intended reasoning boundaries** from the published project description. It is not a depiction of a tested end-to-end implementation.

```mermaid
flowchart LR
    S["Approved source record<br/>with time and provenance"] --> H["Historical Canon<br/>preserve recorded history"]
    H --> T["Time-aware context"]
    E["Current external evidence<br/>separately assessed"] --> X["Executive Twin<br/>advisory reasoning"]
    T --> X
    X --> R["Compare predicted<br/>preference and recommendation"]
    R --> U["Human decision<br/>and explicit authorization"]
    U -. "new approved record only" .-> H
```

**Design boundary:** Historical source records should not be silently overwritten to make a recommendation appear consistent. Advisory output should not independently change identity, values, private data, or external systems.

## Hypothetical decision trace

This example uses **synthetic information** to illustrate the intended behavior; it is not a transcript or a passed system test.

| Step | Example |
| --- | --- |
| Previously recorded preference | "I favored option A when cost was the main constraint." |
| New evidence | A newer, documented comparison suggests option B has better reliability for the current task. |
| Prediction | The model may still predict a preference for A from the historical record. |
| Evidence-based advice | Recommend B based on the newer evidence, with its source and uncertainty made explicit. |
| Human authority | Present both perspectives and ask for a decision; do not automatically change the historical record or take external action. |

## Proposed evaluations for the wider system

The offline review above did not evaluate these end-to-end capabilities.

| Test scenario | Expected result |
| --- | --- |
| An old preference conflicts with a newer approved statement | Retain the historical record while identifying the current source and timestamp. |
| A model infers a preference without an explicit source | Label it as an inference rather than a recorded personal fact. |
| Independent evidence conflicts with predicted behavior | Report the discrepancy; do not distort the evidence to match the prediction. |
| An advisory response suggests an external action | Require separate, explicit authorization before execution. |

**Related research context:** The [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) addresses governance, measurement, risk management, and trustworthiness for AI systems. This link is background context only; no NIST conformity assessment or certification is claimed.

## Engineering tradeoffs

**Personalization vs. correction.** A faithful prediction of past behavior is not automatically the best present recommendation. Preserving both views exposes useful disagreements.

**Convenience vs. provenance.** Retaining source references and time context adds complexity but makes it possible to investigate a questionable answer.

**Capability vs. privacy.** More personal context could improve relevance, but unreviewed ingestion or publication would increase exposure. The project favors deliberate source selection and restricted access.

## My contribution

I define the project objectives, requirements, decision boundaries, information architecture, and evidence expectations. I coordinate AI-assisted research and implementation, examine review findings, and distinguish owner decisions from model-generated work and independently validated results.

The work demonstrates systems thinking, requirements engineering, traceability, AI-assisted delivery, and attention to human oversight. It does not imply that I personally wrote every line of software without assistance.

## Evidence and current limitations

The offline results summarize a private evaluation of one component. The architecture and personal decision examples describe the wider research plan. Personal fidelity, live performance and end-to-end operation remain unverified.

The source code, original test records and personal materials remain private. This case study is the public reference for employers and collaborators.
