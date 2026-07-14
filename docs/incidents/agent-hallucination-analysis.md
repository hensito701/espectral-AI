# Agent hallucinations and the controls I added

## Status

I documented repeated cases where an advisory model made confident claims that were not supported by the session. The response was not to assume the model had become reliable. I changed the workflow so advice must be checked against current evidence before it can drive an action.

## What happened

During production troubleshooting, the advisor invented credentials, referred to a panel address that was not in the configuration, misquoted command output, and contradicted API behavior I had already verified. In another review it described code problems that were not present in the source. The advice sounded specific enough to be trusted, which made it more dangerous than an obvious guess.

The immediate cost was repeated investigation. The larger risk was acting on a false statement about credentials, server state, or a production API.

## Failure patterns

| Pattern | What it looked like | Why it mattered |
| --- | --- | --- |
| Invented environment state | A key, URL, flag, or configuration was said to exist when it did not. | It could send work toward the wrong system or operation. |
| Misquoted tool output | The advisor reported a result different from the command output. | It made a verified state look uncertain. |
| Stale reasoning | Advice continued from an older assumption after new evidence disproved it. | The model solved the previous problem instead of the current one. |
| API overconfidence | A successful response was treated as proof that a change persisted. | Response status and stored state were incorrectly collapsed into one claim. |
| Premature completion | Existing code or a passing build was described as a shipped feature. | Implementation, testing, and deployment were mixed together. |

## Controls I use now

Every factual operational claim must point back to current tool output, source, a test result, or an observed service state. Advisor agents are used for criticism and alternative explanations, not as authorities on facts they did not inspect. Tasks contain explicit acceptance criteria, and review gates separate code generation from acceptance.

I also keep dated friction reports. They record what happened, what I expected, the impact, and what would have prevented it. This preserves the failure across sessions instead of relying on me to remember it. A future automated complaint summary is part of the design, but I do not claim that feedback automation is fully implemented today.

```mermaid
flowchart LR
    A[Agent claim] --> B{Grounded in current evidence?}
    B -->|No| C[Reject or investigate]
    B -->|Yes| D[Run the relevant check]
    D --> E{Observed result matches?}
    E -->|No| C
    E -->|Yes| F[Use in the decision]
```

## How AI was used

The same multi-agent workflow that produced the bad advice also helped analyze it. I used the session evidence and complaint reports to group the failures and to define narrower rules for future reviews. I made the final judgment about which claims were false and which controls were appropriate.

## Verification

The evidence for this analysis is the set of dated complaint reports and the later use of explicit review and verification gates. I have not measured a formal hallucination rate, and I cannot claim the controls eliminate false statements. The defensible result is narrower: unsupported advice is less likely to reach implementation or production without an independent check.

## Current limitations

Grounding still requires attention. A reviewer can misunderstand a file, and two agents can repeat the same false assumption. There is no automatic confidence score that makes operational advice safe. The process works because claims remain provisional until the relevant evidence confirms them.