# Chapter 6 — The bug that kept paying us back

"Still doing that by hand?" Maya asked.

Priya had two browser windows open. One showed the shop's orders, the other the payment provider's records. A customer wanted to know whether it was safe to try paying again.

Maya remembered Priya's request from her first month at the shop: could the shop look up an uncertain payment for her? At the time, even the engineers had been struggling to understand what a payment timeout meant. The idea had gone no further.

This time Maya thought they had somewhere to start.

*The shop and its people are fictional. The payment histories below are simplified; the outcomes and effort comparisons are illustrative.*

## An old test has another good day

In Chapter 1, Maya had investigated two failures that looked identical to the shop. Either the payment request never reached the provider, or the provider charged the customer but its reply never arrived. Both produced a timeout.

The team had kept the two histories with the tests: starting conditions, instructions for reproducing the interruptions in their simulator, and the expected number of charges.

A few weeks later, an agent-assisted change to the checkout client had accidentally generated a new payment identifier on a retry. One of those tests failed. The team corrected the change before release. Nobody had needed to reconstruct the original incident.

Priya's problem was different. She didn't need to retry a payment; she needed to discover what had already happened, even after the original checkout process had gone away.

Maya and Jon had previously been reluctant to investigate a support tool because establishing trustworthy test conditions would have taken so much work. Now Maya could point to two of them, ready to run.

"Could we stop the simulator just before the retry?" she asked.

## Two histories, a new question

Maya ran the saved examples. The agent helped her separate the setup of each history from the retry that the original tests performed.

The shop stored the payment identifier before sending the request. In both experiments, its stored record showed an uncertain payment. The simulator had a confirmed charge in only one of them.

The agent adapted the setup to discard checkout's in-memory state and start a different process against the stored payment and provider records. Maya could now reproduce the situation Priya encountered, without a real customer's payment being involved.

Priya and Maya agreed on two possible results for the new read-only support check:

- **Charge confirmed by provider:** the provider reports a confirmed charge matching this particular payment.
- **Needs investigation:** the check cannot establish that such a charge exists, including when a lookup fails.

The second answer didn't mean the customer hadn't paid. Neither answer authorized a charge, refund or change to payment records. For this example, assume the payment identifier is unique within the shop's provider account.

With the agent's help they added a failed lookup and another legitimate payment for the same order. The new cases weren't merely more examples of the old bug.

| History before the support check | Provider lookup | Expected result for the uncertain payment |
|---|---|---|
| Request lost | No matching charge returned | Needs investigation |
| Charge succeeded; reply lost | Matching confirmed charge | Charge confirmed by provider |
| Charge succeeded; reply lost | Lookup times out | Needs investigation |
| Request lost; another payment for the order succeeds | Only the other charge returned | Needs investigation |

**Spot the problem.** A version of the tool finds a charge for the order and reports it as confirmation. Why might a test using just the first two histories miss the mistake?

<details>
<summary>One possible answer</summary>

Both histories could contain just one intended payment. Looking up by order rather than payment might give the right answer in both. The fourth case exposes the difference: a charge exists for the order, but it belongs to another payment.

</details>

They made the test environment record attempted payment operations and writes to local payment and order records. A tool that silently retried a charge couldn't pass merely by returning the right label.

Maya and the agent could now try alternative implementations against the same situations. An order-based lookup failed the fourth case. A version that treated an unavailable lookup as evidence of no payment failed the third. The correct candidate was required to meet all four expectations without attempting a write.

What excited Maya was how little work it had taken to reach this point. The agent hadn't had to invent what a lost reply looked like. The team had already worked that out, and the examples could be combined with the new restart and lookup setup.

They now had a way to rehearse and compare proposed recovery behavior, rather than just a way to catch one retry bug.

## Something the shop couldn't do before

The local rehearsal wasn't enough to release the tool. The team checked the actual provider's lookup contract, payment identity, amounts and currencies, and tested its integration in the approved environment. They also investigated the effects of concurrent changes and restarted processes. They chose a read-only interface, with credentials that didn't authorize payment operations, and restricted access to authorized support staff.

After the usual review, Priya tried it with a small group of uncertain payments, checking its answers against her existing procedure.

One customer's payment had succeeded but the checkout hadn't recorded the reply. Priya could see the provider's confirmed charge without switching between the two systems and searching for it. She followed the shop's existing reconciliation procedure and could tell the customer not to pay again. Another case was marked as needing investigation; she took that one through the manual route.

The shop had made part of Priya's work easier. The team still needed to watch for mismatches, the time and support effort saved, and cases the tool couldn't handle. But an idea that had once been set aside had become useful enough to try safely.

And something else had changed. If the team wanted to investigate another way of recovering from checkout interruptions, it could start with the rehearsal they had just built.

## Was it worth keeping?

Jon wanted to know what the old tests had actually contributed. Maya showed him the new setup beside the original cases. They had supplied two meaningful starting states and their rationale; the team still had to add restarts, lookup failures, new expectations and checks for unwanted writes.

Suppose, in this story, they spent an extra 40 minutes making the original examples reusable, three hours adapting them and building the rehearsal, and another 30 minutes maintaining the shared setup at a later simulator change. That is four hours and ten minutes. They estimated that building an equally good rehearsal from scratch would have taken four hours, but hadn't tried it.

Three hours rather than an estimated four was encouraging. It wasn't a measured hour saved, and the additional investment and upkeep might outweigh any saving on this particular job. The original regression check had also been useful in its own right.

Keeping an example is one achievement. Getting repeated benefits from it is another. Here the examples also helped create a distinct new ability. If previous investments make the development of that ability cheaper or better, after accounting for adaptation and upkeep, that's what we mean by *compounding*. It is a stronger claim than simply combining things that work well together. You need a credible comparison, not just a collection of useful tests.

Saving time and spending it on something else can be worthwhile too. It is different from having the means to do something you couldn't do before.

Maya asked another engineer to run the rehearsal without her help. He found a deliberate fault, but couldn't explain why a timeout mustn't be treated as an unpaid payment. They moved the reason from the original pull request to the examples. He tried a changed scenario and explained the result.

They kept the setup small, with the payment code. If the provider's contract changed, its expectations would need revisiting. There was no reason to build a general-purpose simulator for the whole shop.

Maya had begun the year knowing a little less about payments than she thought she did. Now the shop had an engineer who understood them better, software that contained some of that understanding, and a way of answering a customer's question that the team hadn't had before.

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
