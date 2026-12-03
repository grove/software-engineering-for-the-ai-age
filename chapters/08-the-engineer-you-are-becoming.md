# Chapter 8 — The engineer you are becoming

It was nearly a year since Maya had joined the shop when a new ticket appeared.

> Automatically return expired pickup orders to available stock.

The person who had requested it was tired of seeing items unavailable for sale while uncollected orders occupied the shelves at the collection point.

Maya and Leo, an engineer who had recently joined the team, visited the collection point. They watched a member of staff unpack an expired order, inspect the items and put the undamaged ones back on a shelf from which new orders could be fulfilled.

Not all the items made it back to that shelf. Some packaging had been damaged. One order was still waiting for staff to investigate whether it had been collected. Expiry alone wasn't a reliable instruction to make stock available again.

The product manager and the people responsible for stock agreed to try something smaller: give authorized staff a way to confirm that an item had been returned to sellable stock, without having to enter a separate inventory adjustment.

Leo offered to prepare the change with his agent. Maya agreed to help him investigate the inventory side of it.

*This is a fictional story. The inventory examples use a simplified model of one-item returns and database updates.*

## Finding the edge of what you know

Maya had learned in Chapter 2 that a stock display could be out of date. They needed to change the actual inventory record, not the cached count shown on a product page.

She and Leo worked out what should happen when someone repeated a return confirmation for an item. The shop should make that unit available once, not once for each request. The payment cases from Chapter 1 had given Maya a reason to ask about repeated actions, but she and Leo still needed to understand how the inventory service worked.

For the first experiment, they used a single reservation of one coffee grinder. The shop had no other available grinders. An authorized member of staff had confirmed that this one had physically been returned in sellable condition. The inventory service had recorded that approval against the reservation.

The agent prepared a candidate. It checked that the approved return hadn't been applied, increased the available count by one and marked the return as applied.

Maya liked the simplicity. She and Leo tried running the request twice, one after the other. The second request left the count unchanged.

"What if two requests get there together?" Leo asked.

Maya wasn't sure. She looked at the code and found that the check, the stock increase and the status update were separate database operations.

Suppose two workers receive confirmation requests for the same approved return. Here is one possible order in which their operations could happen. Each stock increase adds one to the current count, and neither worker rechecks the return status after its initial read.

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

Maya remembered the separate operations in the payment system. She knew enough to recognize the danger, but not enough about the inventory service's database to choose a safe solution. She told Leo so.

## Choosing some work to do yourself

An agent could suggest a fix in seconds. Maya wanted to understand why it would work.

She and Leo spent a little time with a local database, synthetic inventory records and two small programs they could stop at particular steps. Maya wrote the first experiment herself. Leo predicted the results and tried a different sequence of operations. They checked the database documentation and discussed the results with Jon.

They learned that a database *transaction* can group changes so that either all of them take effect or none do. That alone doesn't ensure two concurrent requests can't both decide to apply a return. The decision about which request is allowed to change the count needs protection too.

In the simplified inventory model, they could make the transition from approved-but-not-applied to applied conditional on the current state, and increment the count only if that transition succeeded, in the same transaction.

The reservation and stock count belonged to the inventory service and could be updated in the same transactional store. They weren't trying to make a physical handover, a refund and several separate services participate in one database transaction.

Maya asked the agent to investigate whether the real database and access methods supported the required concurrency and failure behavior. She could now evaluate the proposed approach with more understanding than she'd had an hour earlier. The team would still need actual integration tests, including competing transactions and interrupted requests, plus the usual authorization checks and operational review.

Maya could have delegated the little experiment. Writing it gave her a chance to follow a piece of behavior she'd previously found hard to explain. She delegated other parts that she understood well enough to review.

There isn't time to do that on every ticket. During an urgent incident it may be better to let an experienced colleague lead the recovery and study the case afterward. The interesting choice is which parts of the work you need to experience yourself to become better at the decisions you'll face next.

## What should we leave behind?

The return investigation had required a surprising amount of setup. Before trying one stock update, they'd had to construct an order, reserve its stock and record an approved return in the test environment.

Maya wondered how many other inventory checks had been awkward for the same reason. She asked an agent to examine a few recent changes and point to where engineers had struggled to construct test states. It found several likely examples, including one that turned out to be about an unclear cancellation rule. A better fixture wouldn't have answered that question.

Maya watched Leo prepare another inventory test. He understood the expected result, but needed help creating a reservation. That supported a narrower idea: make the relevant test states easier to construct.

The team had previously put aside an investigation into changing its reservation logic because it was so difficult to verify the awkward cases. Perhaps reducing that difficulty would make the investigation worth trying again.

They discussed the work competing for their time. Product had deferred one of the pickup proposals from Chapter 7. The team agreed to use part of the available engineering time on a small experiment, rather than commission another feature or build a general simulator for the shop.

They allowed half a day to make it easier to create a few reviewed inventory situations and run checks against them. Leo would try the result on the next relevant change. The inventory team would maintain it only if people could use it without obscuring the underlying state or losing confidence in the checks.

They would compare setup effort, help needed and the quality of the checks, including the time spent building and maintaining the helper. If the next difficulty turned out to be unclear rules rather than setup, they would reconsider. They also agreed to revisit the experiment in a month even if no suitable ticket appeared.

That was a small investment in something they wanted to be able to do, with a limit on what they were willing to spend. It didn't commit them to rewriting inventory.

## Find out what has been learned

Maya asked Leo to try a variation they hadn't rehearsed together. Two different reservations of the same product had been approved for return. Both requests should increase available stock, once for each reservation.

Leo initially proposed preventing a second return for the same product. He tried his rule against the new case and found that it rejected a legitimate return. He revised it to distinguish the reservations and explained why the rule was different.

Maya was pleased to see him recognize the problem without being given the answer. She was equally pleased when he found an assumption in the setup that she had missed. The two reservations had been created using a helper that silently placed them under the same order. They checked that the behavior didn't depend on that accident of the test data.

For a useful learning exercise, changing the names of the variables is rarely enough. Change a condition that makes a familiar explanation insufficient. Ask for a prediction and the reason behind it. Then see whether the person can design a check that would reveal a wrong answer.

An agent can prepare variations, challenge an explanation and help set up experiments. It doesn't learn on your behalf. Make sure you can still investigate with the ordinary tools your team depends on when the agent is unavailable. Reading code, programming, debugging and understanding data remain useful skills.

## The next ticket

At the end of the week, Maya and Leo submitted the return change for review. The team had not yet decided whether its new test setup would justify revisiting the larger inventory project. They had a better way to find out.

Maya thought about how she would have approached the same ticket a year earlier. She probably would have asked an agent to find the expiry job, then added an inventory update and some tests.

Now she knew to look at the collection shelf, not just the repository. She could follow a surprising result into a database, and recognize when she needed help. There were still plenty of things she couldn't do. She was getting better at finding out what they were.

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
