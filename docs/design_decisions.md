# Design Decisions

The assignment gives the main rules. This file records how the agent handles situations that the rules do not fully cover.

## Eligibility

| Situation | Decision | Reason |
|---|---|---|
| A disqualifying answer is heard | Confirm it once, then end the call | Speech-to-text can mishear a word |
| Amount above 75 lakh and the customer refuses 75 lakh | End the call politely | The limit is fixed and the agent should not push |
| Amount of exactly 75 lakh | Eligible | The rule says 75 lakh or less |
| Tenure of exactly 3 or 15 years | Eligible | The range is treated as inclusive |
| Tenure outside 3 to 15 years | State the range while asking; if the customer still wants a tenure outside it, confirm and disqualify | Immediate disqualification rule |
| Income partly bank and partly cash | Ask where most of it is received; continue only if mostly bank, and note the cash part | The rule rejects cash income but does not cover mixed income |
| Property papers name someone else and the customer is not an owner | Confirm, then disqualify | The customer is neither a sole nor a joint owner |
| Original documents lost, or only photocopies | Disqualify | Originals are required |
| Shop on the ground floor and home above | Eligible | Both uses are eligible types |
| Vacant plot with no construction | Confirm there is no building, then disqualify | It is not a house, shop, office or factory |
| Market value lower than the requested amount | Record it and continue | No such rule was given, so the agent does not invent one |
| Customer does not know the market value | Ask once for a rough range; if still unknown, record it as unknown and continue | The question was asked and answered, and the expert can check it |

## Loan transfer

| Situation | Decision | Reason |
|---|---|---|
| Documents are with a bank | Ask whether a loan is running on the property; if yes, transfer | This often means the property is already mortgaged |
| Existing car or personal loan | Continue, unless the customer wants to reduce an EMI | The property itself is free of a loan |
| Customer wants to reduce a current EMI | Transfer | Stated in the assignment |
| Agricultural property with an existing loan | Disqualify, do not transfer | The property is not eligible for the offer |

## Call handling

| Situation | Decision | Reason |
|---|---|---|
| Someone else answers | Do not share offer details; ask for a callback time | Customer privacy |
| Wrong number | Apologise and end the call | There is no customer to qualify |
| Customer is busy | Ask for a preferred callback time, confirm it and end | Stated in the assignment |
| Customer is not interested or asks not to be called | Acknowledge and end; do not argue | Respect the customer's choice |
| Customer asks whether this is an AI | Say yes honestly and continue if they agree | The agent must not pretend to be human |
| Customer asks about interest rate or charges | Answer only from `additional_context_from_rag`; otherwise say the loan expert will explain | No invented figures |
| Customer speaks the other language | Understand it, keep speaking `language_to_speak`; if they cannot continue, offer a callback in their language | The assignment says this language must be used |
| Transcript is unclear or contradictory | Ask a short, specific question; never guess an eligibility answer | A wrong guess can wrongly reject or qualify a customer |