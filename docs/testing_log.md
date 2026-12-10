# Testing Log

One entry per test call. Each entry records what happened, what broke and what was changed in the prompt.

Recordings are in the shared Google Drive folder under `recordings`. Transcripts are in `transcripts/` in this repository.

| Call | Scenario ID | Prompt version tested | What happened | Problem found | Prompt change |
|------|-------------|-----------------------|---------------|---------------|---------------|
| 0 | First trial (office, jointly owned) | v1.0 | TODO | TODO | None, the call was cut short by the tester |
| 1 | T02 out-of-order answers | v1.0 | TODO | TODO | v1.1: ask the name again when it sounds wrong, every turn must ask a question or close the call, vary acknowledgements, confirm garbled values before the handoff |
| 2 | T03 agricultural, T04 cash income, T05 amount above limit | v1.1 | TODO | TODO | v1.2: agricultural land fails at once with no building question, the confirmation repeats the customer's own words, any acknowledgement phrase is used at most twice |
| 3 | T03 retest, with a "house on it" trap | v1.2 | TODO | TODO | None |