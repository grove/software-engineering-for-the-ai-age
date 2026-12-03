# Chapter 1 — More than writing code

*What does it mean to solve a problem, rather than just finish a ticket?*

Meet Maya, a junior engineer on a team that runs a small online shop. All the situations in this chapter are fictional. You can follow along without writing or running any code.

By the end, you should be able to explain the difference between a problem, a proposed change, evidence that the change works, and evidence that it helped. You'll also see how a fix can leave something useful for the next engineer.

## The situation: one order, two charges

On Monday morning, Maya finds a ticket:

> A customer paid for one order, but their bank statement shows two charges. Please fix the payment service.

She opens the codebase and asks an AI coding agent to investigate. It suggests disabling retries in the payment service, changes a few files, and reports that all the existing tests pass.

Maya is tempted to open the pull request. Her colleague asks a question first.

"What happens if the payment provider receives a charge request, but we don't receive its reply?"

Maya isn't sure. And that is a good reason to investigate before merging.

## 1. A ticket is not necessarily the problem

The ticket suggests that the payment service needs a fix. The agent suggests that retries should be disabled. Neither is the problem itself.

The problem is that a customer who owes one payment may be charged more than once.

A retry means asking a system to perform an operation again after a failure or an uncertain result. It is useful when a request doesn't reach its destination. It becomes dangerous when the operation has already succeeded, but the sender doesn't know it.

Here are two possible histories:

```text
A. Request never reaches the provider

   Shop  ---- request ----X    Provider
   Shop  ---- retry -------->  Provider
                               Charge happens once

B. Provider charges, but the reply is lost

   Shop  ---- request ------>  Provider
                               Charge happens
   Shop  <--- reply ------X    Provider
   Shop  ---- retry -------->  Provider
                               Possible second charge
```

Disabling retries might prevent the second charge in history B. But it might also mean that a valid payment never happens in history A. A green test suite does not tell Maya whether these histories were tested.

Pause here and predict what would happen in both histories if the shop stopped retrying requests.

<details>
<summary>Compare your prediction</summary>

In A, there may be no payment at all. In B, there may be one charge that the shop still doesn't know about. Removing retries does not resolve the uncertainty about the original request. The right solution depends on the actual payment contract and how the shop can recover an uncertain result.

</details>

Maya needs to establish the behavior the shop promises, not simply remove a line of code.

## 2. Understand the rule before choosing a solution

Maya talks to her teammate and the people responsible for payments. They explain the intended behavior: repeated attempts to collect the *same authorized payment* must not produce duplicate charges. A legitimate second purchase must still be payable.

That distinction matters. "Never charge this customer again" would be an obviously bad fix. "Never charge this order twice" could also be wrong if the business supports deposits or multiple legitimate payments for an order.

Engineers call a rule that must hold across a set of situations an **invariant**. Here, the team needs to establish exactly which payment a request belongs to and what guarantees the provider supports.

Maya investigates a possible solution: send the same stable payment identifier with each retry of the same payment. If the provider supports reliable deduplication within the relevant conditions, it can recognize the repeated operation and return its existing result rather than charge again. This property is related to **idempotency**: repeating an operation has the same intended effect as performing it once.

Maya must check the provider's contract, the identifier's lifetime and what happens when the application restarts or the provider's outcome is uncertain. A local flag or a newly generated identifier on each retry would not, by itself, guarantee safe payment behavior. Real payment systems have more failure cases than this teaching example.

She asks the agent to investigate existing payment identifiers and supported recovery mechanisms before proposing a change. She gives it the intended rule, not just the instruction to disable retries.

The original plan may turn out to be unnecessary. Perhaps a safe mechanism already exists elsewhere in the codebase.

## 3. Know what the evidence establishes

The agent proposes a change. Maya asks how to check it.

She writes down cases based on the intended behavior before reviewing the agent's tests:

| Situation | Expected behavior |
|---|---|
| First authorized payment succeeds. | The customer is charged once. |
| The same payment is retried after a successful charge and a lost reply. | No additional charge for that payment; the shop can resolve the result under the provider's contract. |
| The first request never reaches the provider. | A permitted retry can complete the payment. |
| The customer makes a separate legitimate payment. | The second payment is not incorrectly suppressed. |

Maya also wants a check to fail against a deliberately incorrect implementation. Otherwise, a test that claims to detect duplicates might never actually detect them.

This is the idea of **independent verification**: the evidence should not simply repeat the assumptions in the implementation. A test based on the business rule, a provider's documented behavior or a reviewed example can be more informative than one that only reproduces the code's current result.

Maya still needs experienced review, appropriate integration tests and the team's normal release controls. She doesn't use real card details, customer information or live payment credentials to experiment with an agent.

A passing test suite establishes something about the behavior that was tested. It does not establish that the entire system is safe or that customers' problems have disappeared.

## 4. Shipping is not the end

Assume, for the rest of the story, that Maya's team finds an appropriate fix and obtains the required review and verification evidence.

The people responsible for operating the shop release the change according to their normal procedures. They monitor for unexpected payment failures and duplicate charges and know when to stop or reverse the rollout.

Product and support also need to know whether the customer's problem is improving. That involves looking at eligible payment attempts, reviewing duplicate-charge reports and handling affected customers appropriately. A decrease in reports alone might reflect fewer transactions or a change in reporting rather than a safer payment flow.

The work extends beyond writing code:

```text
Problem → Hypothesis → Context → Agent Execution
     ↑                                  ↓
 Learning ← Observation ← Production ← Verification
```

- **Problem:** Understand whose situation is going wrong.
- **Hypothesis:** Propose a change that might improve it.
- **Context:** Discover the rules, existing software and relevant evidence.
- **Agent Execution:** Investigate or implement a candidate solution.
- **Verification:** Check whether it meets the requirements.
- **Production:** Introduce the change safely into the running system.
- **Observation:** Find out what happens in actual use.
- **Learning:** Update what you believe and decide what to do next.

This is a simplified picture of the value creation loop described in [Adaptive Value Creation](https://github.com/grove/adaptive-value-creation). It is not a fixed sequence of departments. Maya already learned something while investigating the lost reply, well before release.

Different people contribute different kinds of knowledge. Support understands customer reports. Product helps decide which outcomes matter. Engineering understands the software and its constraints. Operations helps keep the running service safe. A junior engineer is part of this system, not responsible for every decision in it.

## 5. Make the next problem easier

After the fix, Maya has something else worth considering: a clear description of the failure and a way to reproduce it without real payments.

If the team preserves a useful, reviewed test for this case, the next engineer may be able to detect the same failure before a release. That is a recurring return on the investment.

Months later, the team might need a new capability: comparing a replacement payment implementation against behavior that customers rely on. The retained case could contribute to a comparison tool, alongside many other cases and new evidence.

```text
Fix a problem
      |
      +--> Immediate value: avoid a particular duplicate charge
      |
      +--> Retain a useful case and check
                    |
                    +--> Reuse: catch the same failure again
                    |
                    +--> Potential later capability:
                         compare payment implementations
```

These benefits are different. Keeping a test is useful, but it does not prove compounding. In [Compounding Engineering](https://grove.github.io/compounding-engineering/), the stronger claim is that an earlier investment makes developing a different capability cheaper or better, after accounting for the effort of adapting and maintaining it.

Maya does not need to build a payment comparison platform today. A small reproducible case may be enough. If the test becomes misleading or expensive to maintain, it should be changed or removed.

The point is to notice what might help future work and decide whether retaining it is worth the cost.

## Try it yourself

A week later, the shop receives a different report:

> A customer ordered one item, but the warehouse received two shipping instructions.

An agent proposes to fix the problem by dropping every shipping instruction received within five minutes of a previous one. It says the tests pass.

Spend five minutes answering these questions before opening the suggested answer:

1. What is the actual problem? What has the agent assumed?
2. Give one situation where the proposed fix could prevent a duplicate, and one where it could harm a legitimate order.
3. What rule would you clarify with the team before choosing an implementation? What two or three cases would you test?
4. After a verified change is released, what would you observe to see whether it helped?
5. What could you leave behind for a future engineer? What would count as evidence that it helps build a different capability?

You don't need to invent a shipping architecture. Your aim is to identify what you know, what you don't know, and the evidence that would let you decide.

<details>
<summary>One possible answer</summary>

The problem is that the warehouse may act twice on the same intended shipment. The agent has assumed that instructions close together in time are duplicates. That might catch a retry after a lost acknowledgment, but it might suppress a second legitimate shipment placed a minute later or miss a duplicate arriving six minutes later.

Clarify what identifies one intended shipment and what the business promises when instructions are retried, canceled or split. Test a repeat of the same shipment, a distinct legitimate shipment received immediately afterward, and a delayed repeat. Other cases depend on the real contract.

Look for duplicate and missed shipments among comparable eligible orders, along with delivery delays, warehouse exceptions and support reports. Verify the measurement and follow the team's authorized operational procedures.

A reproducible example and an independently reviewed rule might be useful to retain. Reusing that check to catch another duplicate would show recurring value. To investigate compounding, see whether those earlier cases make developing a distinct capability, such as verifying recovery after a warehouse integration is replaced, cheaper or better compared with a credible alternative. Count the adaptation work too.

Your answer may differ. The important part is being able to explain which evidence would change your mind.

</details>

## What did you learn?

Try to explain these distinctions to a colleague without reading the chapter back to them:

- A customer problem is not the same as the implementation request.
- Passing tests are not the same as convincing evidence of the desired behavior.
- Correct behavior is not the same as a beneficial real-world outcome.
- Retaining something useful is not the same as proving that future capability development improves.

If you can apply those ideas to the shipping example and explain where you are uncertain, you've practiced a useful kind of engineering judgment.

On your next real ticket, ask one extra question: **What would I need to know to be confident this change helps?** Discuss the answer with your team. Keep the investigation proportional to the stakes; a small, well-understood change doesn't need a long ceremony.

## Go deeper

You do not need to read everything at once. Choose the question that caught your attention.

- [What would we organize engineering around?](https://grove.github.io/reimagining-software-engineering/essays/what-would-we-organize-engineering-around.html) — Why a requested feature can be only one possible answer to a problem.
- [How Adaptive Value Creation Works](https://github.com/grove/adaptive-value-creation/blob/main/how-it-works.md) — How teams connect evidence and decisions from discovery to learning.
- [How Self-Steering Software Engineering Works](https://github.com/grove/self-steering-software-engineering/blob/main/how-it-works.md) — How an agent can investigate a better technical path instead of blindly following a plan.
- [Patterns of compounding engineering](https://github.com/grove/patterns-of-compounding-engineering) — Practical approaches, including a synthetic billing lab you can try when you're ready.
- [How organizations become more capable](https://grove.github.io/compounding-engineering/foundations.html) — Why reuse, learning and compounding are different.

[Back to the learning path](../learning-path.md) · [Home](../README.md)

Chapter 2, *Working with AI without losing understanding*, is planned.
