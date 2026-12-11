# Aangan Capital LAP Voice Agent

A voice agent that calls existing customers of Aangan Capital about a Loan Against Property (LAP) offer of up to 75 lakh rupees. It verifies the customer, presents the offer, collects seven eligibility details, applies the disqualification and loan-transfer rules, and hands qualified customers to a senior loan expert.

## Platform

Retell AI, single-prompt agent, tested with web calls in English and Hindi. The language is set by the `language_to_speak` variable.

## Approach

The whole agent is one system prompt: `prompts/system_prompt.md`.

- **Checklist as a silent record.** The prompt keeps a record of the seven items. One customer sentence can fill several items, and answered items are never asked again. Occupation and income mode are tracked as two separate facts.
- **Per-item rules.** Each item lists what is eligible, what is not, and how to handle odd answers such as "original copies", a mixed shop and home, or a loan taken on a different property.
- **Disqualification.** A failing answer is confirmed once in the customer's own words, then the call ends politely. The agent never asks a follow-up that offers a way to pass.
- **Loan transfer.** An existing loan on the property, or a wish to reduce the current EMI, ends the call with a transfer specialist message at any point.
- **Handoff gate.** The handoff happens only after all seven items are recorded, the customer has clearly said they have the original papers and whether income arrives in a bank or in cash, and every value was heard clearly. A customer who says "just have your expert call me" still gets the remaining questions.
- **Imperfect transcripts.** The agent reads speech-to-text, so the prompt tells it to ask again instead of guessing, to check look-alike words directly ("A flat, right?"), to confirm values that arrive in a garbled sentence, and to confirm numbers near a limit such as fifteen years.
- **Speech style.** Short turns, one question at a time, varied reactions, amounts spoken in words, and strict gender forms in Hindi.
- **Variables.** `conversation_history` and `customer_utterance` are given to the model by the platform as the live call state, so the prompt refers to them in words and does not template them.

Design decisions for cases the assignment does not cover are in `docs/design_decisions.md`.

## Decisions added after testing

- Agricultural land fails immediately. The agent does not ask whether there is a building on it.
- "Original copies" or similar wording triggers one question about originals versus photocopies. A reply of "original" to that question is accepted.
- Income described only as "online" or "UPI" is checked against a bank account.
- Credit score, CIBIL and other details outside the checklist are left to the senior loan expert.
- If the customer gives two different values for the same item, the agent asks which one is right.
- The agent never implies a live transfer to the expert. The expert always calls back later.

## Prompt versions

| Version | Change |
|---------|--------|
| v1.0 | First full prompt |
| v1.1 | Asks the name again when it sounds wrong. Every turn must ask a question or close the call. Garbled values are confirmed before the handoff. |
| v1.2 | Agricultural land fails at once. The confirmation repeats the customer's own words. |
| v1.3 | Occupation and income mode are separate questions. "Original copies" is clarified. Conflicting values are checked. |
| v1.4 | The handoff needs a clear answer on original papers and on bank or cash income. "Got it" and "I see" are banned. Credit score questions are deferred to the expert. |
| v1.5 | Fewer and more varied reactions in Hindi. Look-alike words are checked directly. Questions are never repeated in the same words. Values near a limit are confirmed. The agent never implies a live transfer. "Original copies" is accepted after one clarification. |

## Testing

Thirteen web calls (call 0 to call 12). Each call, its prompt version, what broke and what changed is in `docs/testing_log.md`. Transcripts are in `transcripts/`. Recordings are in the shared Google Drive folder from the submission form. Planned scenarios are in `tests/test_scenarios.md`.

Run as live calls: T01, T02, T03, T04, T05, T07, T08, T14, T15, T18, T19, T20, T24 and T25.

Partly covered by other calls: T17 (an interest rate question in the middle of the flow), T22 (the loan amount changed during a call) and T23 (a misheard fifteen).

Not run as live calls: T06, T09, T10, T11, T12, T13, T16 and T21. The prompt has rules for them, but no call exercised them.

## Known limitations

- Hindi reactions are better but not perfect. In a long Hindi call the agent can still use "ठीक है" more often than I wanted.
- Mixed bank and cash income is judged by where most of the income arrives. This is my own assumption, because the assignment does not cover it.
- Agricultural land with a building on it is treated as not eligible. This is also my own assumption.
- All calls were web calls with one human tester, so phone network noise and latency were not tested.
- The scenarios listed above as not run were not tested end to end.
- Hindi quality depends on the voice chosen on the platform.

## Use of AI

I used Claude to help structure and draft the prompt and the documents. I decided how to handle the cases the assignment leaves open, played the customer in every test call myself, and chose each prompt change from what the transcripts showed.

## Repository layout

| Path | Contents |
|------|----------|
| `prompts/system_prompt.md` | Current system prompt (v1.5) |
| `docs/design_decisions.md` | Decisions for cases the assignment leaves open |
| `docs/testing_log.md` | Log of every test call |
| `tests/test_scenarios.md` | Planned test scenarios |
| `transcripts/` | Transcripts of the test calls |