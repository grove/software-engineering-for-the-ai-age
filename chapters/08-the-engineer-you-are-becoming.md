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

Maya wrote a small experiment herself against a local database with synthetic records. Leo asked the agent to prepare a second program that could be stopped between operations. They predicted the results and compared them with the traces. When neither of them could explain one result, they brought the database documentation and the experiment to Jon. They asked about a particular behavior, rather than asking him to review the whole change.

A database *transaction* can group changes so that either all take effect or none do. But what if two transactions both read "not yet applied" before either commits? Grouping the updates doesn't by itself protect the decision about which request may change the count.

In their model they could attempt a conditional update: mark this approved return as applied only if it was still unapplied. Only a request that actually changed that record would add one to the count, in the same transaction. The database would need to prevent two concurrent requests from both succeeding at that conditional update.

The reservation and stock count belonged to the inventory service and could be updated in the same transactional store. They weren't trying to make a physical handover, a refund and several separate services participate in one database transaction.

Maya asked the agent to check what the actual database and access methods guaranteed. Before release they would need integration tests with competing transactions and interruptions, authorization checks and operational review. Maya knew what those tests needed to establish.

Writing the experiment herself gave Maya a chance to follow behavior she'd found hard to explain. She delegated parts she understood well enough to review. During an urgent incident she might have let an experienced colleague lead and studied the case afterward. Here she had a chance to learn something she'd need on future tickets, and could take it.

## What should we leave behind?

Before trying one stock update, they'd had to construct an order, reserve stock and record an approved return. Maya watched Leo try the setup again. He understood the expected result, but needed help creating a reservation.

She asked an agent to trace recent changes with similar difficulties. One turned out to be about an unclear cancellation rule; easier test setup wouldn't have helped. Others involved setting up stock in the same awkward way.

Maya remembered Priya's request: let customers cancel one item in a prepaid pickup order and keep the rest. The team had set it aside because checking what happened to the separate reservations and payment adjustments was too difficult. Now they had a reason to make those inventory situations easier to construct.

Maya proposed half a day for a small, readable test helper. Jon wanted to know what they would put aside to make time for it. The return feature still needed finishing; a cosmetic report change could wait, if its owner agreed. The report owner agreed to wait. Leo would try the helper on a different task, and they'd compare setup effort, help needed and the quality of the checks, including build and upkeep costs. They'd add the helper to the repository map, then revisit it in a month and revise or remove it if it wasn't helping.

## Find out what has been learned

To try the new setup, Maya asked Leo to consider two different reservations of the same product, both approved for return. Each should increase available stock once.

Leo initially proposed preventing a second return for the same product. He tried his rule against the new case and found that it rejected a legitimate return. He revised it to distinguish the reservations and explained why the rule was different.

Leo also found an assumption Maya had missed: the helper had silently placed both reservations under the same order. They checked legitimate returns from different orders as well as from the same order, rather than letting the setup choose which situation they understood.

To check whether understanding transfers, change a condition that makes a familiar explanation insufficient. Ask for a prediction and its reason, then see whether the learner can design a check that would reveal a wrong answer.

An agent can prepare variations and challenge explanations. It doesn't learn on your behalf. Keep practicing with the ordinary tools your team needs when the agent is unavailable.

## Something worth trying again

After the return change was submitted for review, they reopened Priya's request. She brought a typical case: a customer had prepaid for two grinders, but needed only one. The shop's usual cancellation process meant cancelling both and risking the loss of the grinder the customer still wanted.

For a synthetic order of two $50 items with no discounts or other charges, product and finance agreed on the expected result: one reservation stays in place, the other can be released when the item is confirmed available, and the customer is owed a single $50 refund. They would need to settle more complicated pricing rules separately.

Leo found the test helper through the repository map and constructed two reservations without Maya's help. They worked out what they would need to see after an interrupted refund before asking the agent to adapt the payment rehearsal. They checked the provider's documented refund identity and retry conditions. The agent helped connect the setups and compare candidate workflows. Their checks rejected releasing both reservations and repeating the refund in the interrupted history. A candidate that preserved the other reservation and used the same refund identity on retries under the simulated contract passed these cases. Finance could inspect its payment events against the reporting expectations they'd retained.

None of that established production readiness. Separate inventory and payment systems couldn't be treated as one transaction. But last time they'd stalled before they could compare alternatives. Now product and operations could agree to investigate a narrow staff-assisted cancellation flow, with explicit recovery checks, before considering automation.

The shop still had difficult problems. It also had simpler parts, better evidence and people who knew how to turn that evidence into the next investigation. A question that once seemed too expensive to answer had become worth asking.

Maya thought about how she would have approached the return ticket a year earlier. She probably would have asked an agent to find the expiry job, then added an inventory update and some tests. Now she knew to look at the collection shelf, not just the repository. She could follow a surprising result into a database and recognize when she needed help. There were still plenty of things she couldn't do.

On Monday Leo sent her a link to another ticket.

"Can you help me understand this one before I start?"

Maya pulled up a chair.

## One last ticket

You're on the team that builds software for a bicycle repair workshop. Customers sometimes wait weeks for an appointment, yet technicians occasionally have an empty slot when someone cancels.

The ticket reads:

> When an appointment is cancelled, text everyone on the waiting list. Give the slot to the first person who accepts.

The agent can implement the new notification system in a day. Its prototype keeps a list of available slots separate from the existing booking system. The booking system is the authoritative record of which appointments are confirmed. It must never confirm more than one repair for the same technician and time slot.

The workshop already has a messaging service. Some customers on the list can only receive calls, and some need a day's notice to arrange transport. When the messaging provider times out, staff don't always know which messages have arrived. The receptionist spends much of the afternoon checking the booking and messaging screens.

You have two days with the agent and a colleague, but limited time from the receptionist.

What would you do first? Explain what would make you continue, change course or stop. Then describe what you would want to be true of the workshop's software, team and service after the work, beyond simply having closed the ticket.

Try answering on paper or with a colleague before opening the suggested answer. Give yourself ten minutes. Choose what to do with the first half-day, say what you would not authorize yet, and name an observation that might change your mind. If you disagree with the example answer, explain why. You don't need a complete implementation.

<details>
<summary>One possible answer</summary>

The workshop wants to use more of its repair capacity and help people get appointments sooner. Sending more texts isn't the outcome. Find out how many empty slots could actually be filled, why people cancel, and which customers could accept at short notice. The receptionist may already know that cancellations tend to arrive too late.

If there is enough demand, compare a few small alternatives: a staff-assisted offer to an eligible person, an offer to several consenting customers, or asking customers when they join the list how much notice they need. Sketch the choices with staff before building all three. People responsible for the service need to decide what fair access means.

Keep the existing booking system in charge of confirmed appointments. A separate list can help identify candidates, but mustn't be another authority that can confirm a booking. For example, route acceptance through a protected operation that confirms a slot only if it is still free and the offer is valid. Don't give the messaging component permission to write directly to the appointment records. Verify that boundary rather than relying on a prompt.

Try two eligible customers accepting valid offers for the same free slot, including near-simultaneous requests and a lost acknowledgment after a successful booking. At most one can obtain the slot; a retry by that customer must not create a second appointment, and the other person must receive an accurate result. Also try a legitimate acceptance of a different slot and an expired offer. Use an isolated environment, and establish the expected behavior with workshop staff before asking the agent to build checks.

Think about what the receptionist needs when things go wrong. Can staff tell whether a message was rejected or whether its delivery is uncertain? Can they see confirmed bookings independently of the message provider? Rehearse pausing automatic offers without losing confirmed appointments. A timeout isn't proof of delivery or non-delivery.

If a narrow trial is justified, observe whether it fills otherwise empty repair slots and reduces waiting, without creating double bookings, unreasonable messages or unfair access. Include the receptionist's time, maintenance and people the approach can't help. If the results are poor, stop or change the approach.

Keep the useful booking histories and their rationale, the reliable way to exercise competing acceptances, and the operational evidence that helped staff diagnose failures. Ask another engineer to use those things on a different problem, such as investigating appointment transfers between workshops. The old cases may help build that investigation, but transfers bring new constraints. Compare the work needed and the evidence achieved before claiming compounding. Don't build a general booking framework for a future need nobody has established.

Your answer may be different. Perhaps the evidence suggests that the most useful change is a better manual procedure and no new notification system at all. The quality of your reasoning matters more than the number of features you propose.

</details>

## Try it at work

Think of a recent change and something else your team has wanted to do but couldn't justify. What did you learn from the change? Could a small investment in that understanding, a check or a software boundary make the other task worth investigating? Discuss it with a colleague. Name how you'd find out, what it would cost and when you'd stop.

If you can't see a connection yet, that's fine. Keep a useful result when there is a reason, revisit it as the assumptions change, and practice making the decisions you want to be better at next time.

[Previous chapter](07-everyone-is-busy.md) · [Learning path](../learning-path.md) · [Home](../README.md)

[Optional practice session](../practice.md) · [Sources and further reading](../sources-and-further-reading.md)
