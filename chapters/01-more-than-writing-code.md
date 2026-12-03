# Chapter 1 — The bug that passed every test

Maya had been on the online shop team for three weeks when she received a ticket marked urgent.

> Disable automatic payment retries. Customer charged twice.

She asked her coding agent to investigate. It found the retry logic, removed it, and ran the tests. Everything was green. The patch was small enough to review before her coffee got cold.

Maya was halfway through writing the pull request description when a detail bothered her. If retrying was such a bad idea, why had someone added it?

She searched the Git history. An old commit mentioned unreliable connections to the payment provider. Its author was on holiday. The code, as usual, did not know it was supposed to explain itself.

*This is a fictional story. The payment examples are simplified; real payment integrations require provider-specific guarantees, independent checks and authorized review.*

## What does a timeout actually tell you?

Maya opened the shop's payment simulator. It was a local program that pretended to be the payment provider, so she could try things without charging anybody's card.

The shop sends a request to the provider and waits for a reply. If no reply comes within a certain time, it reports a *timeout*. The old code tried the request again. Engineers call this a *retry*.

Maya asked the simulator to lose the first request. The provider never received it. With the agent's fix, the payment stopped there. No money had been collected.

Then she tried a different failure. This time the provider received the request and recorded the charge. Only the reply was lost.

From the shop's point of view, both failures looked exactly the same.

![Two payment histories. In the first, the request is lost before it reaches the provider; zero charges. In the second, the provider charges once but its reply is lost. The shop observes a timeout in both.](../assets/illustrations/payment-timeout.svg)

**What happens next?** Imagine that the shop sends the original payment request again in each history. Assume the provider treats each request as a separate charge. Predict the number of charges in both cases, then compare your answer.

<details>
<summary>Reveal the prediction</summary>

In the first history, the retry could produce the first and only charge. In the second, it could produce a second charge. If the shop never retries, the first customer might not be able to pay, while the second customer's payment might still be missing from the shop's records.

The same error message can describe two very different things that happened in the world.

</details>

Maya took the simulator results to Jon, a teammate who had worked on payments before.

"I can stop the duplicate charge," she said, "but I can also stop someone paying. Which behavior are we supposed to preserve?"

Jon suggested checking the provider's records whenever a request timed out. Maya asked what would happen if the provider could not yet say whether the original charge had succeeded.

They looked up the payment contract. Jon's suggestion might help in some circumstances, but it wasn't enough on its own.

The team needed a clearer rule.

## A problem hidden inside a solution

Look back at the ticket: *Disable automatic payment retries.*

That is an instruction about the code. It does not say what the customer needs. Somebody, probably in a hurry, had already guessed how to solve the problem.

Maya asked Priya, who handled payment-related support cases, what should happen if a customer needed to pay twice. Priya pointed out that a customer might be making two completely different purchases. Some orders could even involve more than one legitimate payment.

"One charge per customer" was certainly wrong. "One charge per order" wasn't quite right either.

They agreed on a more useful statement:

> Repeating an attempt to collect the same authorized payment must not create another charge. A different legitimate payment must still be possible.

This kind of rule is called an *invariant*: a property you require to hold across the relevant situations. How you preserve it is an engineering decision, but you first need to know what the rule means.

Maya changed the question she was asking the agent. Instead of asking it to remove retries, she asked it to find how the shop identified payments, what the provider guaranteed, and where the two timeout histories could be reproduced.

That left room for a better solution.

For example, some payment providers allow you to send a stable identifier with a payment request. Send the same identifier for another attempt at the same payment, under the provider's documented conditions, and it can recognize the repeated request instead of collecting the money again. Repeating an operation without repeating its intended effect is called *idempotency*.

The details matter. An identifier generated afresh on every retry wouldn't help. A guarantee that expires after a day might not cover a retry next week. A restarted application must still know which payment it was attempting. Maya and Jon would have to check those conditions before choosing an implementation.

Notice the difference between this investigation and her original patch. They were no longer looking for a line of code to remove. They were working out what the shop should promise its customers.

## The green tests

Maya went back to the tests. They covered a successful payment and an ordinary payment failure. Neither exercised the two histories she'd tried in the simulator.

The agent hadn't lied when it reported that all the tests passed. The tests just hadn't asked the important question.

Before asking for another implementation, Maya wrote down the expected results:

| Case | What should happen? |
|---|---|
| The first payment request succeeds. | One charge. |
| The request is lost before reaching the provider. | A permitted retry can complete the payment. |
| The provider charges once, but the reply is lost. | No extra charge for that payment; the shop can resolve the uncertain result. |
| The customer makes a separate, legitimate payment. | It is not blocked by the earlier payment. |

Her team could turn those expectations into checks and see whether they rejected the original buggy behavior as well as the proposed removal of retries. Chapter 3 will explore how to make checks convincing.

Maya kept the new cases with her pull request. They gave her reviewer something rather more useful than the words "all tests pass."

In this story, the team eventually finds a suitable fix, verifies it with independent evidence and releases it using the shop's normal payment and operational safeguards. Priya continues to handle affected customers. The people monitoring the service watch for both repeated charges and legitimate payments failing.

It will take real observations to know whether the customer problem has improved. Fewer complaints alone would not establish that; there might simply have been fewer purchases. A tested implementation and a good outcome are different things.

Maya also keeps the two timeout histories as a small reviewed example for future work. In later chapters, we'll find out what it can help the team do.

Her first patch had been quick. Asking why retries existed took longer. It was still a good use of a morning.

## Try a different ticket

The following week a report arrives from the warehouse:

> Duplicate shipping instructions. Ignore any instruction received within five minutes of the previous one.

Two customers place legitimate orders a minute apart. A failed delivery acknowledgment causes an earlier instruction to be resent six minutes later.

Before revealing the answer, decide what is wrong with the proposed fix. What would you want to know about the warehouse's obligations and what would you test? Could a shipping instruction legitimately be repeated for a reason other than a lost acknowledgment?

<details>
<summary>One possible answer</summary>

The proposed five-minute rule could suppress the second customer's legitimate shipment and still allow the delayed duplicate through. Time alone doesn't tell us whether two instructions represent the same intended shipment.

Find out what identifies a shipment and whether the business permits split shipments, corrections or replacements. Test a repeat of the same intended shipment, two legitimate shipments close together, and a delayed repeat. The actual recovery behavior depends on the warehouse's contract. Don't simply copy the payment solution into shipping; the relevant identity and guarantees may differ.

</details>

## Try it at work

On your next ticket, find the sentence that describes what the user needs and the sentence that describes how to change the software. They may be the same sentence. If the proposed change is clear but the desired behavior isn't, ask your teammate one specific question before writing or delegating the code.

Sometimes the answer will confirm the original plan. Sometimes, as Maya found, it will change it.

**The ticket is not necessarily the problem.**

## Down the rabbit hole

- [What would we organize engineering around?](https://grove.github.io/reimagining-software-engineering/essays/what-would-we-organize-engineering-around.html) — When a feature is just one of several possible answers.
- [How Self-Steering Software Engineering Works](https://github.com/grove/self-steering-software-engineering/blob/main/how-it-works.md) — How agents can reconsider a technical approach and prove a better one.
- [How Adaptive Value Creation Works](https://github.com/grove/adaptive-value-creation/blob/main/how-it-works.md) — How discovery, engineering and other disciplines connect a problem to an observed outcome.

[Back to the learning path](../learning-path.md) · [Home](../README.md)

Next: Chapter 2, *The code you didn't write* (planned).
