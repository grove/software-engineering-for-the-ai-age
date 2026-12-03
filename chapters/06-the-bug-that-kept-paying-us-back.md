# Chapter 6 — The bug that kept paying us back

Priya had a list of orders whose payments the shop couldn't confirm. Some customers were waiting while she checked whether they'd actually been charged.

She showed Maya how she worked through the list: look up each payment in the provider's records, and investigate further if they didn't provide a reliable answer.

Could the shop help her with that first step?

Maya asked her agent to sketch a read-only support check for use after checkout interruptions. It would report which uncertain payments the provider confirmed, without retrying payments or changing orders.

The agent produced a plausible implementation. Before Maya even opened it, she thought of a bug she'd met during her first month.

*This is a fictional story. Its payment simulator, recovery checks and effort figures are teaching examples, not production evidence or payment-provider guarantees.*

## An old test has another good day

In Chapter 1, Maya had investigated two histories that looked identical to the shop: the first payment request never reached the provider, or the provider charged the customer but its reply never arrived. Either could produce a timeout.

The team had fixed the retry behavior and kept the two histories with the tests: starting conditions, instructions for reproducing the interruptions in their local simulator, and the expected number of charges.

A few weeks later, a change to the checkout client had caused one of those tests to fail. The agent had accidentally generated a new payment identifier when retrying. The team corrected the change before release.

Nobody had needed to reconstruct the original incident to catch that mistake.

Priya's problem was different. The first tests examined what happened when checkout retried a payment. The support tool needed to discover what had already happened, even after the original checkout process had gone away.

The old tests said nothing about the behavior of a tool that didn't exist when they were written. But the two histories were precisely the starting situations Maya needed.

## Build a different way to investigate

Maya ran the two saved examples again in the simulator. This time she stopped each at the timeout, before any retry.

In the shop's current implementation, the payment identifier was stored before sending the request. The two experiments left the shop with a durable record of an uncertain payment. In one, the simulated provider had no charge. In the other, it had a confirmed charge.

She asked the agent to adapt the setup: discard checkout's in-memory state, then start the support check against the stored payment and simulator records. Add a way to simulate a failed lookup, too. The old histories could now supply the starting conditions for a recovery rehearsal.

Priya and Maya agreed on the meaning of the two possible results:

- **Charge confirmed by provider:** the provider reports a confirmed charge matching this particular payment.
- **Needs investigation:** the check cannot establish that such a charge exists. This includes a lookup that fails or doesn't yet return a confirmed charge.

The second result didn't mean the customer hadn't paid. Neither authorized a charge, refund or change to payment records. Here we assume the payment identifier is unique within the shop's provider account. The check reports the provider's claim about that payment; it isn't a full accounting reconciliation.

Maya added another situation: a customer had made a different, legitimate payment for the same order. The team had learned in Chapter 1 that an order identifier alone wasn't enough to identify an intended payment.

| History before the support check | Provider lookup | Expected result for the uncertain payment |
|---|---|---|
| Request lost | No matching charge returned | Needs investigation |
| Charge succeeded; reply lost | Matching confirmed charge | Charge confirmed by provider |
| Charge succeeded; reply lost | Lookup times out | Needs investigation |
| Request lost; another payment for the order succeeds | Only the other charge returned | Needs investigation |

**Spot the problem.** A version of the tool finds the order in the provider's records and reports a confirmed charge. Why might a test using just the first two histories miss a mistake?

<details>
<summary>One possible answer</summary>

Both histories could contain just one intended payment. Looking up by order rather than payment might give the right answer in both. The fourth case gives the two identifiers different meanings: a charge exists for the order, but it belongs to another payment. The tool must not use that as confirmation of the uncertain payment.

</details>

The team kept the expected answers separate from the implementation. They made the test environment record attempted payment operations and writes to local payment and order records. A tool that secretly retried a charge couldn't pass just by returning the right label.

The first version did, in fact, match charges by order. Maya could show exactly where it went wrong. She asked the agent to correct it and ran the same rehearsal against the revised version. She also tried a deliberately faulty version that interpreted an unavailable lookup as proof of no payment.

The team could now prepare interrupted checkouts, restart the relevant process and compare proposed recovery checks against the same expectations. That was something they hadn't been able to do with the original tests.

The rehearsal couldn't establish production crash durability, the provider's actual lookup guarantees, or safety during concurrent changes. Checking amounts and currencies, access controls, privacy and other production requirements would still need separate evidence and review.

## Did the earlier work really help?

At the next review, Jon asked how much time the team had spent on the rehearsal.

They already had a simulator and understood payments better than in Maya's first week. Perhaps building the rehearsal would have been just as easy without the old examples.

Maya opened the change history. The new work had added restart setup, lookup failures, a different-payment case and new observations. The old cases had supplied the two starting histories without another investigation into the original failure conditions.

For illustration, imagine these were the team's notes, updated after a subsequent simulator change:

| Work | Team effort |
|---|---:|
| Making the original cases easy to find, reproduce and understand, beyond the checks needed for the bug fix | 40 minutes |
| Adapting them and building, debugging and reviewing the new rehearsal | 3 hours |
| Extra upkeep of the now-shared cases, observed at a subsequent simulator change | 30 minutes |

They estimated four hours to build an equally good rehearsal without the retained cases but with the same simulator. Nobody had actually attempted that alternative.

Three hours rather than an estimated four was encouraging. Add the initial investment and extra upkeep, though, and the total comes to four hours and ten minutes. They hadn't counted any upkeep the alternative would require or the earlier returns from running the original tests. There was no established net saving.

Retaining the examples gave them something to draw on. Running the old test on another release yielded a recurring return. Combining the cases with the restart setup gave them a different ability.

If the earlier investment really reduced the cost of developing that ability, or helped the team achieve a better result for comparable effort, after accounting for adaptation and upkeep, that would be an instance of *compounding*: a capability that helps develop the next one. A comparison at the same standard of quality would make the case stronger.

A test can save an hour every month without making any new capability easier to build. Spending those hours on another project is worthwhile, but it doesn't establish the stronger connection.

Maya knew which old work had contributed to the rehearsal and what keeping that connection cost. That gave the team a reason to look for the next opportunity, not to start collecting examples indiscriminately.

## Leave it useful for someone else

Before closing the task, Maya asked another engineer to run the rehearsal against a faulty candidate without her help. He got the expected failure, but asked why a timeout couldn't be treated as an unpaid payment. Maya realized that the reason was buried in the original pull request.

They moved a short explanation next to the examples. The engineer could now explain the result and try a variation on his own.

They agreed to maintain the setup with the payment code rather than create a general-purpose framework. If the provider contract or simulator changed, the cases would need revisiting. Chapter 5's lesson about the cost of keeping software applied to tests, too.

Maya had once spent a morning working out what a timeout meant. Months later, someone who hadn't been there could use that work to investigate a different problem. That seemed worth a little care.

## Try a different situation

A delivery team has a collection of reviewed cases for calculating shipping fees. They describe addresses, package weights, delivery options and expected prices. The cases have repeatedly caught defects.

The team wants to build a way to evaluate a new carrier before committing to an integration. The carrier returns quotes with expiry times and sometimes refuses particular destinations.

An agent proposes combining the old cases with a simulated carrier. What parts might contribute to the new evaluation capability? What would have to be developed or verified separately? How would you tell whether the earlier work made the new capability cheaper or better to develop?

<details>
<summary>One possible answer</summary>

The reviewed input cases could help the team produce representative shipments and check which of the shop's existing pricing promises still apply. They cannot establish the new carrier's prices, availability or quote lifetime. Those expectations need an independent source, such as the carrier's documented contract and reviewed business rules.

The team might add a carrier adapter, controllable time and availability, and cases for expired quotes or unsupported destinations. It should check that the evaluation rejects an incorrect candidate and accepts a valid one. It may discover that too few of the original cases apply to justify adapting them.

Compare the effort and quality of developing that evaluation with a credible alternative that starts without the retained cases. Count discovery, adaptation, review and ongoing upkeep, including changes to the old cases. Record what was observed and what was only estimated. Simply running the shipping-fee tests again, or spending the time they save on the integration, doesn't answer that question.

</details>

## Try it at work

The next time you reproduce a difficult bug, consider keeping the smallest useful version of the situation and why its expected result is right. Use approved test data and an isolated environment. Then, when you face a different problem nearby, check whether any part of that earlier work can help. Don't build a new tool just to give your old one a job.

[Previous chapter](05-why-deleting-code-can-be-progress.md) · [Learning path](../learning-path.md) · [Home](../README.md)

Next: [Chapter 7 — Everyone is busy. Why is nothing moving?](07-everyone-is-busy.md).
