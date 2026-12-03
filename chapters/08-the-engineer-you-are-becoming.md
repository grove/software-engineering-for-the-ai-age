# Chapter 8 — The engineer you are becoming

It was nearly a year since Maya had joined the shop when a new ticket appeared.

> Automatically return expired pickup orders to available stock.

Uncollected orders were occupying shelves while the items remained unavailable for sale. Maya and Leo, a new engineer on the team, visited the collection point. They watched a member of staff unpack an expired order, inspect the items and put the undamaged ones back on a shelf from which new orders could be fulfilled.

Some items had damaged packaging. Staff were still investigating whether one order had been collected. Expiry alone didn't establish that stock was available again.

Product and the people responsible for stock agreed to try something smaller: let authorized staff confirm an item had returned to sellable stock, without entering a separate inventory adjustment. Leo would prepare the change with his agent; Maya would help with the inventory investigation.

*This is a fictional story. The inventory examples use a simplified model of one-item returns and database updates.*

## Finding the edge of what you know

The actual inventory record mattered here, not the stock count cached on the product page. And a repeated confirmation mustn't make the same unit available twice. Maya had learned to ask about retries while investigating payments; she still needed to understand inventory on its own terms.

In their first experiment, one reservation held one coffee grinder, with zero other grinders available. Staff had confirmed its physical return in sellable condition, and the inventory service had recorded that approval against the reservation.

The agent's candidate checked that the approved return hadn't been applied, increased available stock by one and marked the return applied. Maya and Leo tried two successive requests. The second left the count unchanged.

"What if two requests get there together?" Leo asked.

Maya wasn't sure. She looked at the code and found that the check, the stock increase and the status update were separate database operations.

Suppose two workers receive requests for the same approved return. Each stock increase adds one to the current count; neither worker rechecks the return status after reading it. Here's one possible sequence.

| Step | Worker | Operation |
|---|---|---|
| 1 | A | Reads: return not yet applied |
| 2 | B | Reads: return not yet applied |
| 3 | A | Increases available stock by one |
| 4 | B | Increases available stock by one |
| 5 | A | Marks return applied |
| 6 | B | Marks return applied |

**What happens next?** What count is available at the end? What would happen if worker A completed step 3 and stopped before marking the return applied, then a later request repeated the operation?

<details>
<summary>Reveal the prediction</summary>

In both cases, the available count could become two, although only one grinder was returned. In the second case, the later request sees that the return hasn't been marked as applied and adds another unit.

Reversing the order of the updates isn't sufficient: a worker could mark the return applied and stop before increasing stock. The returned item would then remain unavailable.

</details>

Maya recognized the danger, but didn't know enough about the inventory service's database to choose a safe solution. She told Leo so.

## Choosing some work to do yourself

An agent could suggest a fix in seconds. Maya wanted to understand why it would work.

Maya wrote a small experiment herself against a local database with synthetic records. Leo asked the agent to prepare a second program that could be stopped between operations. They predicted the results, compared them with the actual traces, checked the database documentation and discussed what they'd found with Jon.

A database *transaction* can group changes so that either all take effect or none do. That alone doesn't ensure two concurrent requests can't both decide to apply a return. The decision about which request may change the count needs protection too.

In the simplified inventory model, they could make the transition from approved-but-not-applied to applied conditional on the current state, and increment the count only if that transition succeeded, in the same transaction.

The reservation and stock count belonged to the inventory service and could be updated in the same transactional store. They weren't trying to make a physical handover, a refund and several separate services participate in one database transaction.

Maya asked the agent to investigate whether the actual database and access methods supported the required guarantees. The team would still need integration tests with competing transactions and interruptions, plus authorization checks and operational review. Maya could now explain what those tests needed to establish.

Maya could have delegated the experiment. Writing it let her follow behavior she'd found hard to explain. Delivering a good patch and becoming better at the next investigation are different achievements. She delegated other parts she understood well enough to review.

There isn't time to do that on every ticket. During an urgent incident it may be better to let an experienced colleague lead the recovery and study the case afterward. The interesting choice is which parts of the work you need to experience yourself to become better at the decisions you'll face next.

## What should we leave behind?

Before trying one stock update, they'd had to construct an order, reserve stock and record an approved return. Maya watched Leo try the setup again. He understood the expected result, but needed help creating a reservation.

She asked an agent to trace recent changes with similar difficulties. One turned out to be about an unclear cancellation rule; easier test setup wouldn't have helped. Others involved setting up stock in the same awkward way.

Maya remembered Priya's request: let customers cancel one item in a prepaid pickup order and keep the rest. The team had set it aside because checking what happened to the separate reservations and payment adjustments was too difficult. Now they had a reason to make those inventory situations easier to construct.

They budgeted half a day for a small, readable test helper, not a general simulator. Leo would try it on a different task. They'd compare setup effort, help needed and the quality of the checks, including build and upkeep costs. They would revisit the helper in a month and revise or remove it if it wasn't helping.

## Find out what has been learned

To try the new setup, Maya asked Leo to consider two different reservations of the same product, both approved for return. Each should increase available stock once.

Leo initially proposed preventing a second return for the same product. He tried his rule against the new case and found that it rejected a legitimate return. He revised it to distinguish the reservations and explained why the rule was different.

Leo also found an assumption Maya had missed: the helper had silently placed both reservations under the same order. They checked legitimate returns from different orders as well as from the same order, rather than letting the setup choose which situation they understood.

To check whether understanding transfers, change a condition that makes a familiar explanation insufficient. Ask for a prediction and its reason, then see whether the learner can design a check that would reveal a wrong answer.

An agent can prepare variations, challenge an explanation and help set up experiments. It doesn't learn on your behalf. Make sure you can still investigate with the ordinary tools your team depends on when the agent is unavailable. Reading code, programming, debugging and understanding data remain useful skills.

## Something worth trying again

After the return change was submitted for review, they reopened Priya's request. She brought a typical case: a customer had prepaid for two grinders, but needed only one. The shop's usual cancellation process meant cancelling both and risking the loss of the grinder the customer still wanted.

For a synthetic order of two $50 items with no discounts or other charges, product and finance agreed on the expected result: one reservation stays in place, the other can be released when the item is confirmed available, and the customer is owed a single $50 refund. They would need to settle more complicated pricing rules separately.

Leo used the new helper to construct the two reservations. Maya adapted the payment rehearsal from Chapter 6 to explore an interrupted refund, after checking what the provider promised about refund identities and retries. The agent connected the two test setups and helped prepare two candidate workflows. The team could reject a design that released both reservations and one that repeated the refund in the same interrupted history. Finance could inspect the resulting payment events with the reporting expectations retained from Chapter 5.

They hadn't established that either workflow was ready for production. In particular, the separate inventory and payment systems couldn't be treated as one transaction. But the earlier investigation had stalled before they could even compare the alternatives. Now they had a concrete, reviewable case on which to base a decision about the next step. Product and operations agreed to investigate a narrow staff-assisted cancellation flow, with explicit recovery checks, before considering automation.

A year earlier, a request for partial cancellation would have meant an alarming tour of half-understood code. The shop still had difficult problems. It also had simpler parts, better evidence, and people who knew how to turn that evidence into the next investigation. They could take on a question that once seemed too expensive to answer.

Maya thought about how she would have approached the return ticket a year earlier. She probably would have asked an agent to find the expiry job, then added an inventory update and some tests. Now she knew to look at the collection shelf, not just the repository. She could follow a surprising result into a database and recognize when she needed help. There were still plenty of things she couldn't do.

On Monday Leo sent her a link to another ticket.

"Can you help me understand this one before I start?"

Maya pulled up a chair.

## Try a different situation

A colleague has delegated a change that lets two staff members edit a customer's delivery details. The agent's implementation saves the whole form, including fields the editor hasn't changed.

Both staff members load the same address. One corrects the postcode and saves; the other, whose form is still open, changes the delivery instructions and saves. The tests cover only one editor at a time.

Predict the result if each save replaces the entire stored form. How would you investigate and learn enough to review the change? What would you keep for future work, and how could you tell whether it helps another engineer?

<details>
<summary>One possible answer</summary>

The second save could restore the old postcode because it includes the unchanged value from the second editor's original form. This is a different problem from applying the same inventory adjustment twice: the two edits are both legitimate, but one can overwrite the other.

Reproduce the sequence with a synthetic record and inspect the saved values after each request. Establish with the responsible people whether independent field changes can be combined or whether stale edits should be rejected and reconsidered. A version check that detects an intervening update, or a bounded field-specific change, might be suitable. Combining an address assembled from different edits may itself produce an invalid address, so don't assume that retaining both changes is always correct.

Try a case with two conflicting changes to the same field, and check that the chosen behavior handles both it and the independent changes. Read and debug enough of the storage behavior to explain why the proposed mechanism works. An agent can help prepare a test without deciding the expected behavior for you.

Keep a small reproducible example if the failure is worth guarding against. Ask a colleague to use it or adapt it to an unfamiliar editing problem. Observe whether they understand the assumptions, find the relevant code and reach a justified decision with less help. Count the work required to maintain the example. A successful exercise is evidence of progress, not proof that every future change will be safe.

</details>

## Try it at work

Choose one recent change. Alongside what you delivered, write down one decision you are now better equipped to make, and how you could demonstrate that on an unfamiliar problem. If you can't name one, choose something worth investigating next time. Arrange a little time to practice it, alone or with a teammate.

Keep a useful result when there's a reason to expect it will help. Revisit it when the assumptions change. And keep looking for worthwhile work that your growing understanding makes possible.

[Previous chapter](07-everyone-is-busy.md) · [Learning path](../learning-path.md) · [Home](../README.md)

[Sources and further reading](../sources-and-further-reading.md)
