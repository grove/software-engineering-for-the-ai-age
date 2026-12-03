# Chapter 6 — The bug that kept paying us back

Priya had a list of orders whose payments the shop couldn't confirm. Some customers had been asked to wait while she checked whether the payment provider had actually charged them.

She showed Maya how she worked through the list. For each uncertain payment, she looked up the provider's records. If she found a confirmed charge for that payment, she knew something the shop didn't. If she couldn't get a reliable answer, she had more investigating to do.

Could the shop help her with that first step?

Maya asked her agent to sketch a read-only check that support staff could use after an interruption to the checkout service. It would report which uncertain payments the provider confirmed, without retrying payments or changing orders.

The agent produced a plausible implementation. Before Maya even opened it, she thought of a bug she'd met during her first month.

*This is a fictional story. Its payment simulator, recovery checks and effort figures are teaching examples, not production evidence or payment-provider guarantees.*

## An old test has another good day

In Chapter 1, Maya had investigated two histories that looked identical to the shop: the first payment request never reached the provider, or the provider charged the customer but its reply never arrived. Either could produce a timeout.

She and her colleagues had fixed the payment retry behavior. They had also kept the two histories with the tests, including the starting conditions, the instructions for reproducing the interruptions in their local simulator and the expected number of charges. Anyone reading the examples could see why the same error message didn't justify the same conclusion.

A few weeks later, a change to the checkout client had caused one of those tests to fail. The agent had accidentally generated a new payment identifier when retrying. The team corrected the change before release.

Keeping the case had already been worthwhile. Nobody had needed to reconstruct the original incident to check that particular mistake.

Priya's problem was different. The first tests examined what happened when checkout tried a payment again. The proposed support tool wouldn't try a payment at all. It needed to help someone work out what had already happened, even after the original checkout process had gone away.

The old tests said nothing about the behavior of a tool that didn't exist when they were written. But the two histories were precisely the starting situations Maya needed.

## Build a different way to investigate

Maya ran the two saved examples again in the simulator. This time she stopped each at the timeout, before any retry.

In the shop's current implementation, the payment identifier was stored before sending the request. The two experiments left the shop with a durable record of an uncertain payment. In one, the simulated provider had no charge. In the other, it had a confirmed charge.

Maya asked the agent to adapt the setup. Instead of letting checkout continue, she wanted to discard the checkout process's in-memory state and start the support check against the stored payment record and the simulator's provider records. The team would need a way to simulate failures when looking up those records, too.

Now they could rehearse the situation Priya had described. The old examples supplied the two different histories; the new setup let the team ask a different question about each of them.

Priya and Maya agreed on the meaning of the two possible results:

- **Charge confirmed by provider:** the provider reports a confirmed charge matching this particular payment.
- **Needs investigation:** the check cannot establish that such a charge exists. This includes a lookup that fails or doesn't yet return a confirmed charge.

The second result didn't mean the customer hadn't paid. And neither result authorized the tool to issue a charge, refund money or alter the shop's records.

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

The team kept the expected answers separate from the agent's implementation. They also made the simulator record attempted writes, so a tool that secretly retried a charge couldn't pass by returning the right label. The check included the shop's local records as well as the provider's.

The first version did, in fact, match charges by order. Maya could show exactly where it went wrong. She asked the agent to correct it and ran the same rehearsal against the revised version. She also tried a deliberately faulty version that interpreted an unavailable lookup as proof of no payment.

This was a new verification capability: the team could prepare several kinds of interrupted checkout, restart the relevant process, and evaluate proposed support-check implementations against the same expectations. A future engineer could use it to reject a plausible but unsafe design before considering a release.

The local experiment couldn't establish that the production database really preserved the required state through a crash, that the provider's real lookup offered the same guarantees, or that the tool behaved safely under concurrent changes. Those needed separate evidence. The support tool would also require the usual access controls, privacy checks and review before real staff could use it.

## Did the earlier work really help?

At the next review, Jon asked how much time the team had spent on the rehearsal.

Maya could easily count the tests it contained. That wasn't what he was asking. They already had a simulator and knew more about payments than they had in her first week. Perhaps building the rehearsal would have been just as easy if they hadn't retained the old examples.

She opened the change history. The old cases had provided working instructions for producing two different states behind a timeout, along with reviewed expectations and the reasons for them. The new work had added the restart setup, lookup failures, a different-payment case and new observations. They hadn't needed to rediscover the original failure conditions.

For the sake of illustration, imagine these were their notes about the extra work:

| Work | Team effort |
|---|---:|
| Making the original cases easy to find, reproduce and understand, beyond the checks needed for the bug fix | 40 minutes |
| Adapting them and building, debugging and reviewing the new rehearsal | 3 hours |
| Extra upkeep of the now-shared cases, observed at a subsequent simulator change | 30 minutes |

The team estimated that building the same rehearsal without the retained cases, but with the simulator still available, would have taken four hours. They based that estimate on the setup and investigation they would have had to repeat. Nobody had actually attempted the alternative.

Three hours rather than an estimated four was encouraging. But the earlier investment and the additional upkeep belonged in the calculation. So did any support time and maintenance the alternative would have required. The team couldn't claim a net saving, much less say that its ability to build tools was improving at a predictable rate.

There was a more specific possibility worth examining. Retaining the examples had given them something to work with. Running the old check on another release had yielded a further return. And the cases and new restart setup now worked together to provide a different ability.

If the earlier investment really reduced the cost of developing that ability, or helped the team achieve a better result for comparable effort, after accounting for adaptation and upkeep, that would be an instance of *compounding*: a capability that helps develop the next one. A comparison at the same standard of quality would make the case stronger.

The distinction matters because a useful test can save an hour every month for years without making any new capability easier to build. Spending those saved hours on another project is a good use of time, but it doesn't establish that the first test helped build the second capability.

Maya didn't need to settle that larger question to make a reasonable choice. She could see exactly which old work had contributed to the new rehearsal, and the price of keeping that connection. It gave the team a reason to pay attention to the next such opportunity, rather than start collecting examples indiscriminately.

## Leave it useful for someone else

Before closing the task, Maya asked another engineer to run the rehearsal against a faulty candidate without her help. He got the expected failure, but asked why a timeout couldn't be treated as an unpaid payment. Maya realized that the reason was buried in the original pull request.

They moved a short explanation next to the examples. The engineer could now explain the result and try a variation on his own.

They agreed to maintain the shared setup with the payment code, not start a general-purpose testing framework. When a provider contract or the simulator changed, the cases would need revisiting. As with the old export in Chapter 5, things the team kept had an ongoing cost.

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

Next: Chapter 7, *Everyone is busy. Why is nothing moving?* (planned).
