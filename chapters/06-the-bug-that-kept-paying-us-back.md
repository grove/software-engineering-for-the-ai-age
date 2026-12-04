# Chapter 6 — The bug that kept paying us back

"Still doing that by hand?" Maya asked.

Priya had two browser windows open. One showed the shop's orders, the other the payment provider's records. A customer wanted to know whether it was safe to try paying again.

Maya remembered Priya's request from her first month at the shop: could the shop look up an uncertain payment for her? At the time, even the engineers had been struggling to understand what a payment timeout meant. The idea had gone no further.

This time Maya thought they had somewhere to start.

*The shop and its people are fictional. The payment histories below are simplified; the outcomes and effort comparisons are illustrative.*

## An old test has another good day

In her first payment investigation, Maya had learned that a lost request and a lost reply looked identical to the shop. Both produced a timeout. The team kept the two histories: the starting conditions, how to reproduce them and the expected number of charges.

Weeks later, a checkout change generated a new payment identifier on a retry. One of those tests failed, and the team corrected the mistake before release.

Priya's problem was different. She didn't need to retry a payment; she needed to discover what had already happened, even after the original checkout process had gone away.

Establishing trustworthy test conditions for a support tool had looked expensive. Now Maya could point to two of them, ready to run.

"Could we stop the simulator just before the retry?" she asked.

## Two histories, a new question

Maya ran the saved examples. The agent helped her separate the setup of each history from the retry that the original tests performed.

The shop stored the payment identifier before sending the request. In both experiments, its stored record showed an uncertain payment. The simulator had a confirmed charge in only one of them.

The agent adapted the setup to discard checkout's in-memory state and start a different process using the stored records. They could recreate Priya's situation without involving a real customer.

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

They compared candidates. An order-based lookup failed the fourth case. A lookup failure interpreted as proof of no payment failed the third. A candidate had to meet all four expectations without attempting a write.

The agent hadn't had to invent what a lost reply looked like. The team had already worked that out. Combined with the new setup, the old examples gave them a way to rehearse recovery, not just catch a retry bug.

## Something the shop couldn't do before

Before release, the team checked the provider's documented lookup guarantees, then exercised payment identity, amounts and currencies, concurrent changes and restarts in an approved integration environment. The tool used credentials that permitted lookups but not payment operations; only authorized support staff could use it.

After the usual review, Priya tried it with a small group of uncertain payments, checking its answers against her existing procedure.

One customer's payment had succeeded but the checkout hadn't recorded the reply. Priya could see the provider's confirmed charge without switching between the two systems and searching for it. She followed the shop's existing reconciliation procedure and could tell the customer not to pay again. Another case was marked as needing investigation; she took that one through the manual route.

## The green dashboard

During a later checkout interruption, Priya called Maya. Nearly every lookup now said "Needs investigation." The support tool's dashboard was green: its requests were returning successfully. It didn't show whether any of those responses were useful.

Maya joined Jon, who was on call. Using the approved incident access, they checked a sample of provider responses. The provider was refusing many reads because the request limit had been reached. The agent helped group the sanitized timings and response codes, but the team checked its explanation against the provider's limit and the service's actual behavior.

Jon used a rehearsed switch to pause the tool's lookups. Priya and the support team prioritized the unresolved cases, using the manual procedure when the provider made records available. The rest remained on the list for follow-up. Nobody treated a failed lookup as permission to charge again. After provider capacity recovered, operations verified a few lookups and gradually restored the tool within the allowed request rate.

"The page worked. The work didn't," Priya said.

Afterward they added separate counts of successful matching lookups, successful lookups without a match, and unavailable lookups. They also tracked how long the oldest payment had remained unresolved. Those numbers answered questions the original dashboard couldn't. The agent extended the rehearsal to simulate a rejected read; the team inspected the emitted metrics and tried the pause procedure again. The metrics used only a few result categories, not card details or customer identifiers.

The incident had taught them something their tests hadn't. The next operator would inherit a better way to see what was happening, as well as a tool for doing something about it.

## Was it worth keeping?

"How much did those old examples actually save us?" Jon asked.

Imagine the team's notes: 40 extra minutes to make the examples reusable, three hours to build the new rehearsal and 30 minutes of extra upkeep. Four hours and ten minutes altogether. They estimated that an equally good rehearsal built without the saved examples would have taken four hours. Maybe keeping the cases had helped; perhaps their extra cost was still greater than the time they had saved. The cases had also caught a regression. They needed a fair comparison before claiming a saving.

Catching another retry bug was a repeated benefit of the original test. Making it easier to build a way to investigate recovery would be something different. If earlier work makes developing a new ability cheaper or better, after accounting for adaptation and upkeep, we call that *compounding*. Combining useful pieces is a clue, not proof. Even if a test saves an hour and the team spends that hour elsewhere, it needn't have made the new work itself easier.

Maya asked another engineer to run the rehearsal without her help. He found a deliberate fault, but couldn't explain why a timeout mustn't be treated as an unpaid payment. They moved the reason from the original pull request to the examples. He tried a changed scenario and explained the result.

They kept the setup small, alongside the payment code. If the provider's contract changed, they'd revisit the expectations.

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
