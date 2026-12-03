# Chapter 7 — Everyone is busy. Why is nothing moving?

"Do we know if the reminders are working?" the product manager asked.

Maya was ready to tell her about the changes in progress. An agent had prepared a version of the pickup reminder scheduled 48 hours before the collection deadline instead of 24. Someone else was working on clearer collection instructions. A third proposal would give customers another day to collect their orders.

All three were attempts to solve the same problem: too many orders were going uncollected.

The reminder from Chapter 4 had been released, but nobody had established how much it helped. Priya still heard from customers who couldn't get to the collection point in time.

Maya closed the list of pull requests. It was an answer to a different question.

*This is a fictional story. The queue numbers and experiment arrangements are simplified teaching examples.*

## Work waiting for more work

Several changes were waiting for the shop's part-time analyst to review how their effects would be measured. She was also helping finance with its monthly report.

Maya asked the agent to trace a few recent tickets from the initial request to the product decision. She and the analyst checked the links. They found changes with no agreed measure of success, changes whose measurement events needed checking, and changes waiting for a result. Some had been waiting longer than they'd taken to implement.

Here's a small model of one part of that situation. Suppose the shop used to produce two comparable requests for measurement review per week. Its analyst could complete two. Now agents help the engineers produce five requests per week, but review capacity remains the same.

**What happens next?** Starting with no backlog, how many requests will be waiting at the end of the third week? Assume the new requests arrive at the start of each week, each review is the same size, the analyst completes two each week, and nothing is withdrawn or rejected before review.

<details>
<summary>Reveal the prediction</summary>

Three requests accumulate in the first week, six are waiting after the second, and nine after the third. The analyst still completes six reviews over the three weeks, just as before.

</details>

![With five requests arriving and two completed each week, the review backlog grows from three in week one to six in week two and nine in week three. Review output stays at two per week.](../assets/illustrations/measurement-review-queue.svg)

The engineers can show that their output has increased. The analyst may be working at full capacity. Neither fact means the shop is learning faster.

The step currently limiting the flow of this work is called a *bottleneck*. It need not be the slowest individual task. A short review done by one person who has many other responsibilities can hold up changes that took days to develop.

Real reviews differ in difficulty, and spare capacity and withdrawn requests change the numbers. Maya wanted to understand why these particular changes needed so much of one person's attention.

## What are we trying to find out?

Maya brought the pickup proposals to a conversation with product, support and analytics. The product manager wanted to test the earlier reminder first. Priya was less convinced. Some customers had plenty of notice but couldn't find the collection counter. They agreed to investigate the instructions as well, without starting two overlapping trials.

The question was whether more eligible orders would be collected by their deadline, without increasing unwanted messages or making the reminder service less reliable.

The analyst proposed randomly assigning customers to the 48-hour or 24-hour policy, with enough time for either reminder before the deadline. Each customer's assignment would stay stable. They would count eligible assigned orders even if sending failed, account for repeat orders by the same customer, and agree on how to handle changes, cancellations, timing and the decision rule before starting. The trial wouldn't change collection deadlines.

The existing notification logs could tell whether the worker handed a message to the delivery system, but not always which reminder policy a customer had been assigned. The collection records were elsewhere. Counting the orders collected after receiving an email would miss customers who never received one.

Maya and the analyst agreed on the assignment and collection events to record, using existing access and retention rules without collecting unnecessary customer details.

The agent helped connect the assignment and collection records and prepare synthetic trial data. Before exposure, Maya and the analyst checked whether a small set of known outcomes would be counted correctly, including failed sends. The operations team checked monitoring and the ability to stop the trial. Sending the wrong deadline remained unacceptable, however promising the trial looked.

## When two good ideas get in each other's way

The earlier-reminder trial was ready to run when the owner of the deadline-extension proposal asked to release it. The instructions change was nearly ready as well.

Imagine a customer in the earlier-reminder group who gets an extra day to collect an order. The order is collected on that extra day. What has the shop learned about the earlier reminder?

Not much on the strength of that one observation. A comparison between groups could still be informative if the changes were assigned and analyzed together appropriately. But the team had designed no such comparison. Extending deadlines also changed the meaning of the outcome they were trying to measure.

The analyst explained the conflict to the people making the product decisions. They considered using separate populations, designing a joint experiment or waiting. With the shop's small volume of eligible orders, a joint experiment would have been harder to interpret within their available budget. They chose to try the reminder first, keeping the other proposals unexposed until enrollment and the outcome window were complete. The product owners recorded the decision and notified the engineers and agents working on the affected changes.

Waiting had a cost. The later improvements might be valuable. If a serious defect in pickup instructions emerged, the responsible people could still fix it and record how the change affected the trial.

Meanwhile, Priya and Maya watched a few people trying to collect orders. One customer went to the wrong entrance because the email named the building but not the collection counter. The agent helped Maya prepare a few alternative messages using the actual directions. They could ask customers to interpret the messages without exposing another live trial. Other engineers could address unrelated work.

The trial had several clocks. A spike in failed email deliveries might require operations to halt exposure within minutes. Whether an uncollected order missed its deadline wouldn't be known until the deadline passed. Deploying a day sooner might start the trial a day sooner; it wouldn't shorten the observation window or conjure more customers.

## Does every decision need a specialist?

While the trial ran, Maya examined the requests waiting for analytics. Several were essentially requests for the same kind of report: identify the assigned groups, count eligible orders and their outcomes, and flag cases where the data or observation window wasn't sufficient.

Some questions genuinely required the analyst's judgment. A new outcome definition or an experiment involving overlapping changes could not be settled by running the usual report.

For the familiar requests, the team considered three options. They could send clearer requests to the analyst, automatically prepare the standard report for her to review, or make the validated report usable directly by the product manager for a small class of experiments.

Maya and the analyst tried the last option without changing who could authorize experiments or releases. They used the pickup trial's measurement checks to build a report for a defined class of two-group comparisons with known assignment and outcome rules. It included the assigned population, outcome estimates and their uncertainty, the agreed guardrails and explicit warnings about incomplete or invalid data.

The analyst compared it against her own calculations on reviewed examples, including an incomplete outcome window and missing assignments. The report had to refuse to supply a decision-ready result outside its supported conditions. It did not make the product decision.

For another eligible experiment the product manager ran the report while the analyst independently checked it. She could explain the comparison and knew when to ask for help. They agreed she could use it without requesting a fresh analysis for that defined class of experiments. Novel designs and questionable data still went to the analyst.

The team had found a possible way to remove a recurring handoff. They would track which requests it served, which still required help, the time to a decision and the total effort of running and maintaining the report. Chapter 6's lesson about counting the full cost applied here, too.

## A decision is part of the work

The reminder trial finished without a clear answer. The observed difference in collections was too uncertain to settle whether earlier reminders were worthwhile. The product manager kept the usual timing and recorded the reason. The team didn't have to finish the deadline-extension feature merely because it had started.

They tried the clearer instructions next, using the same reviewed measurement arrangements and stable assignment, with the earlier trial finished. The product manager could retrieve the eligible comparison herself when the observation window ended. In the story, the result supported keeping the new instructions under their agreed criteria, with no observed breach of the guardrails. It didn't tell them why every order went uncollected.

One afternoon Maya saw a customer follow the new instructions straight to the counter. No detour to the service desk. It was the sort of small improvement that never appeared in a count of merged pull requests.

Priya mentioned another difficulty: a customer sometimes wanted to cancel just one item in a prepaid order and collect the rest. The shop's ordinary cancellation flow was built around the whole order. The team had set that request aside months ago because it was difficult to verify partial refunds and reservations together. With the routine measurement work taking less specialist attention on supported trials, there was a little room to investigate a harder question. Maya made a note.

## Try a different situation

An engineering team has automated the preparation of database changes. It can now produce eight migration proposals a week instead of three. An operations specialist can safely review four comparable proposals per week. The proposals concern independent services, but several migrations would use the same database during their execution. An agent suggests approving all migrations that pass their local tests so nobody has to wait.

What would you investigate before changing the review process? Which work could proceed independently, and which might still need coordination?

<details>
<summary>One possible answer</summary>

At eight arrivals and four completions per week, a review queue would grow by four per week under the simple assumptions in the chapter. But first find out what the specialist is checking. Some checks, such as whether a migration follows an established naming convention or satisfies a verified resource limit, may be enforceable automatically. Other decisions require understanding recovery, irreversibility or effects on shared resources.

Independent services do not necessarily mean independent migrations. Two otherwise safe migrations may compete for database locks, storage or recovery capacity. Consider sequencing them, testing resource limits, or allocating capacity with enforceable rules. A standing permission for a demonstrably safe class of migrations might remove some reviews, but it cannot create more database capacity or remove a real conflict.

Keep a separate route for urgent protective work and novel high-risk decisions. Compare the options by safely completed migrations, time waiting, risk and total effort across engineering and operations, not simply approvals per week.

</details>

## Try it at work

Pick a recent change that took much longer to reach a useful decision than it took to write. Trace where it waited and why. Ask which waiting was necessary for evidence or safety, which questions already had answers, and which decision still needed to be made. Try one small improvement with the people who receive the work.

[Previous chapter](06-the-bug-that-kept-paying-us-back.md) · [Learning path](../learning-path.md) · [Home](../README.md)

Next: [Chapter 8 — The engineer you are becoming](08-the-engineer-you-are-becoming.md).
