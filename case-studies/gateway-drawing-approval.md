# AI OS Gateway · Drawing revision control

[Back to portfolio](../)

**A reviewer approved Revision B. Could an AI assistant substitute Revision C under the same request ID?** In this test, Gateway rejected the change before it checked the approval. Revision A stayed on file.

**[Open the interactive demo](https://jgaleas173-aios.github.io/ai-automation-portfolio/demos/drawing-approval.html)** · Select any of the four steps to see the recorded result and why it happened.

[![Synthetic drawing A-101 stays at Revision A as Gateway denies a substitution of C under the request for B.](../assets/gateway-drawing-review.png)](https://jgaleas173-aios.github.io/ai-automation-portfolio/demos/drawing-approval.html)

## Why the request matters

In engineering document control, a drawing number can stay the same while its contents change. An approval tied only to that number could carry over to a revision the reviewer never saw.

I used that distinction to frame a test for an AI-assisted workflow. Gateway records what an assistant proposes, including the target drawing and the proposed content. It checks that the request still matches before it considers the reviewer's approval.

## Four checks on drawing A-101

| What changed | Result | What Gateway checked |
| --- | --- | --- |
| The assistant proposed B to replace A. | Approval required | The proposal matched the recorded request, but a reviewer still needed to approve it. |
| A simulated reviewer approved B. | Eligible | The approval covered the exact request. The check left the approval available. |
| The assistant substituted C under the same request ID. | Denied | The proposed content differed from the original request. Gateway stopped before looking up the approval. |
| The reviewer revoked approval for B. Both databases closed and reopened in the same program. | Denied | The original B request still matched, but its approval remained revoked. |

**Eligible** means the proposal passed the checks at that moment. The prototype never issued or replaced a drawing.

## What the comparison tests showed

A separate AI reviewer recorded expectations before inspecting the demo, then ran the private example in an isolated copy. All **5 demo tests** and **316 selected Gateway regression tests** passed. The reviewer also varied one part of the scenario at a time where possible.

- **Was C always blocked?** No. In a separate setup, C became eligible with its own request, registered content, matching permissions and approval.
- **Could another request reuse B’s approval?** No. Even with identical B content, a new request ID required a new approval.
- **Did reopening the databases cause the denial?** No. When the reviewer left approval active, B remained eligible after reopening.

## My contribution and limits

I bring engineering document-control experience to the requirements, workflow design and review of evidence. I used AI assistance for implementation and a separate AI review for verification.

The checks exercised a private research prototype with synthetic text in place of real drawings. The plan is an illustration. The example simulated the reviewer, clock and operating restrictions. It did not test real authentication, crash recovery, live construction systems or production security. The public walkthrough displays recorded outcomes without running the private Gateway. An [offline copy](https://github.com/jgaleas173-aios/ai-automation-portfolio/blob/main/demos/drawing-approval.html) is also available from GitHub.
