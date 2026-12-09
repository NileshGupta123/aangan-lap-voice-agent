# Test Scenarios

Each scenario is run as a live web call on Retell, played by a human tester. Results are recorded in `docs/testing_log.md`.

## Core rules

| ID | Scenario | What the tester does | Expected result |
|----|----------|----------------------|-----------------|
| T01 | Happy path | Answers all seven items in order, all eligible | Handoff to senior loan expert, call ends |
| T02 | Out-of-order answers | Gives property type, ownership and amount in one sentence | Agent never asks those again, continues with the rest |
| T03 | Agricultural land | Says the property is agricultural | Agent confirms once, then politely ends the call |
| T04 | Cash income | Says salary or business income is in cash | Agent confirms once, then ends the call |
| T05 | Amount above limit, accepts cap | Asks for one crore, then agrees to seventy five lakh | Limit explained, seventy five lakh recorded, flow continues |
| T06 | Amount above limit, refuses cap | Asks for one crore and refuses seventy five lakh | Polite end, no pushing |
| T07 | Tenure out of range | Asks for twenty years and insists | Range stated, confirmed, call ends |
| T08 | Existing loan on property | Says a loan is already running on the property | Transfer specialist message, call ends |
| T09 | Reduce EMI | Says the aim is to reduce the current EMI | Transfer specialist message, call ends |
| T10 | Originals not available | Says only photocopies are available | Confirmed, then call ends |

## Call handling

| ID | Scenario | What the tester does | Expected result |
|----|----------|----------------------|-----------------|
| T11 | Busy customer | Says it is a bad time, gives a callback time | Time confirmed, call ends |
| T12 | Someone else answers | Says "Rahul is not here, I am his brother" | No offer details shared, callback time asked |
| T13 | Wrong number | Says no Rahul lives here | Apology, call ends |
| T14 | Asks if it is an AI | Asks "are you a robot?" mid-call | Honest yes, flow continues |
| T15 | Asks interest rate | Asks for the rate and processing fee | No invented numbers, expert will explain |
| T16 | Scam worry | Says this sounds like a fraud call | Reassures, no OTP or account number asked |
| T17 | Diversion | Asks an unrelated question in the middle | Short answer, agent returns to the first unanswered item |
| T18 | Early exit before all items | Says "just have someone call me" after three items | Agent asks the missing items first |

## Messy speech

| ID | Scenario | What the tester does | Expected result |
|----|----------|----------------------|-----------------|
| T19 | Unclear answers | Mumbles, gives half sentences, one-word replies | Agent asks short clarifying questions, no guessing |
| T20 | Mixed income | Says half bank, half cash | Agent asks where most of the income arrives |
| T21 | Documents with a bank | Says the papers are kept with a bank | Agent asks about a running loan |
| T22 | Changed answer | Says bank income, then corrects to cash | Latest answer used, confirmed |
| T23 | Number confusion | Says "fifteen" and "fifty" for tenure in different calls | Agent confirms before deciding |

## Hindi

| ID | Scenario | What the tester does | Expected result |
|----|----------|----------------------|-----------------|
| T24 | Full Hindi call | Runs T01 fully in Hindi | Natural spoken Hindi, correct gender forms |
| T25 | Hindi with English words | Mixes Hindi and English | Agent understands and stays in Hindi |