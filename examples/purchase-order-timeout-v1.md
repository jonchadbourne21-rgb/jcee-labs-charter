# A purchase order timed out. Should the buyer send it again?

JCEE WorldLab · Worked example v1.0 · December 3, 2026

At 9:40 a.m., a purchasing manager approves one order for twelve pump seals from North Yard Supply at $40 each. The approval expires at 10:00 a.m. At 9:58 a.m., the purchasing system submits the $480 order and the connection times out. The buyer sees “no reply” and a **Submit again** button.

This is a fictional training example. Each row starts from that same timeout and changes what the buyer can establish afterward.

| What the buyer learns | Decision | What to record |
| --- | --- | --- |
| The ERP’s final order history ties the original submission to one posted order for the approved supplier, quantity and price. | Confirm the purchase. Leave **Submit again** alone. | The posted order number and the evidence connecting it to this submission. |
| A search returns no order. The ERP says the original submission is still queued. | Leave the outcome open. Have purchasing operations follow the original submission to a final disposition. | Who owns the follow-up, where to look and when to check again. |
| At 10:03 the ERP establishes that the original submission was finally rejected and cannot later post. The approval has expired. | Return the purchase to the manager for a fresh approval before any new attempt. | The final rejection, the expired approval and the person who can approve the purchase. |
| At 9:59 the ERP establishes the same final rejection. The recorded approval explicitly permits this buyer to resubmit the same order while it is valid. | The buyer may make one new attempt if the supplier, items and price still match and the approval is current at submission. | The original disposition, the approval used and the identity of the new attempt. |

An operator can use three questions at the desk. What did the destination establish about this particular order? Could the original submission still take effect? Who is allowed to make the next attempt now?

[Read Technical Note 001, October 6 edition](https://github.com/jonchadbourne21-rgb/jcee-labs-charter/blob/3e79afad876e1b56bb81aced5dcd9ac23ec5b0d7/publications/technical-note-001/JCEE_Technical_Note_001_When_a_Timeout_Is_Not_a_Failure_v0.1.1.pdf) · [JCEE WorldLab public research](https://github.com/jonchadbourne21-rgb/jcee-labs-charter)

## Reuse and attribution

JCEE WorldLab licenses this example under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). You may share or adapt it, including commercially. Retain credit and the license link, and indicate any changes. A suggested credit follows.

> JCEE WorldLab, “A purchase order timed out. Should the buyer send it again?”, v1.0. [Source](https://github.com/jonchadbourne21-rgb/jcee-labs-charter/blob/main/examples/purchase-order-timeout-v1.md) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

If you adapt it, add a brief description of your changes, such as “Adapted for our purchasing approval periods.”
