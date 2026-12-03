# Chapter 7 — Everyone is busy. Why is nothing moving?

"Do we know if the reminders are working?" the product manager asked.

Maya was ready to tell her about the changes in progress. An agent had prepared a version of the pickup reminder that would arrive 48 hours before the collection deadline instead of 24. Someone else was working on clearer collection instructions. A third proposal would give customers another day to collect their orders.

All three were attempts to solve the same problem: too many orders were going uncollected.

The earlier reminder from Chapter 4 had been released, but the shop hadn't established how much it helped. Priya still heard from customers who couldn't get to the collection point in time. The team had ideas about why. It had little evidence with which to choose between them.

Maya closed the list of pull requests. It was an answer to a different question.

*This is a fictional story. The queue numbers and experiment arrangements are simplified teaching examples.*

## Work waiting for more work

Several of the shop's changes were waiting for its part-time analyst to review how their effects would be measured. The analyst had also been helping finance with its monthly report. Maya had assumed she could make the pickup changes ready sooner by getting her agent to do more implementation.

She looked at a few recent tickets with the analyst. They found changes with no agreed measure of success, changes whose measurement events needed checking, and changes waiting for an experiment result before a decision could be made. Some had been waiting longer than they'd taken to implement.

Here's a small model of one part of that situation. Suppose the shop used to produce two comparable requests for measurement review per week. Its analyst could complete two. Now agents help the engineers produce five requests per week, but review capacity remains the same.

**What happens next?** Starting with no backlog, how many requests will be waiting at the end of the third week? Assume the new requests arrive at the start of each week, each review is the same size, the analyst completes two each week, and nothing is withdrawn or rejected before review.

<details>
<summary>Reveal the prediction</summary>

Three requests accumulate in the first week, six are waiting after the second, and nine after the third. The analyst still completes six reviews over the three weeks, just as before.

</details>

![With five requests arriving and two completed each week, the review backlog grows from three in week one to six in week two and nine in week three. Review output stays at two per week.](../assets/illustrations/measurement-review-queue.svg)

The engineers can show that their output has increased. The analyst may be working at full capacity. Neither fact means the shop is learning faster.

The step currently limiting the flow of this work is called a *bottleneck*. It need not be the slowest individual task. A short review done by one person who has many other responsibilities can hold up changes that took days to develop.

Actual reviews differ in difficulty; interruptions, rejected proposals and spare capacity change the numbers. Maya wasn't interested in enforcing a limit of two changes a week throughout the shop. She wanted to find out why this particular work needed so much of one person's attention.

## What are we trying to find out?

Maya brought the pickup proposals to a conversation with product, support and analytics. The product manager wanted to test the earlier reminder first. Customers with existing collection deadlines would be reminded either at 48 hours or at the usual 24.

The question was whether more eligible orders would be collected by their deadline, without increasing unwanted messages or making the reminder service less reliable.

The analyst proposed comparing groups assigned before either reminder could be sent. They would keep each customer's assignment stable, include eligible assigned orders even if a reminder failed, and agree on how to handle deadline changes, cancellations and the measurement period before starting. The team would need enough observations to distinguish a useful effect from ordinary variation.

The existing notification logs could tell whether the worker handed a message to the delivery system, but not always which reminder policy a customer had been assigned. The collection records were elsewhere. Counting the orders collected after receiving an email would miss customers who never received one.

Maya had been about to ask for a dashboard of the reminders sent. Instead, she and the analyst agreed on which assignment and collection events the engineers needed to record. They used the shop's existing access and retention rules and kept unnecessary customer details out of the analysis.

Maya asked her agent to update the proposal with the revised measurement requirements. She and her colleagues used independent examples to check that the assigned policy, current collection deadline and recorded events were correct, including cases where sending failed. The operations team checked monitoring and the ability to stop the trial. Sending the wrong deadline to a customer remained unacceptable, however promising the trial looked.

The implementation work now had a clearer purpose. The analyst could see how the eventual result would be produced before the software went live.

## When two good ideas get in each other's way

The earlier-reminder trial was ready to run when the owner of the deadline-extension proposal asked to release it. The instructions change was nearly ready as well.

Imagine a customer in the earlier-reminder group who gets an extra day to collect an order. The order is collected on that extra day. What has the shop learned about the earlier reminder?

Not much on the strength of that one observation. A comparison between groups could still be informative if the changes were assigned and analyzed together appropriately. But the team had designed no such comparison. Extending deadlines also changed the meaning of the outcome they were trying to measure.

The analyst explained the conflict to the people making the product decisions. They considered using separate populations, designing a joint experiment or waiting. With the shop's small volume of eligible orders, a joint experiment would have been harder to interpret within their available budget. They chose to keep the other two pickup proposals unexposed until the first trial's enrollment and outcome window were complete, then reconsider them in light of what they learned.

Waiting had a cost. The later improvements might be valuable. If a serious defect in pickup instructions emerged, the responsible people could still fix it and record how the change affected the trial.

Meanwhile, the engineers could address unrelated payment issues or investigate why customers missed collections. They didn't need to wait with their hands folded.

The trial had several clocks. A spike in failed email deliveries might require action within minutes. A collection outcome couldn't be known until the relevant deadline passed. The analyst and product manager needed to wait for the agreed evidence before deciding whether the earlier reminder was better.

Making the code deployable sooner wouldn't make those orders get collected sooner for the purposes of the comparison.

## Does every decision need a specialist?

While the trial ran, Maya examined the requests waiting for analytics. Several were essentially requests for the same kind of report: identify the assigned groups, count eligible orders and their outcomes, and flag cases where the data or observation window wasn't sufficient.

Some questions genuinely required the analyst's judgment. A new outcome definition or an experiment involving overlapping changes could not be settled by running the usual report.

For the familiar requests, the team considered three options. They could send clearer requests to the analyst, automatically prepare the standard report for her to review, or make the validated report usable directly by the product manager for a small class of experiments.

Maya and the analyst tried the last option without changing who could authorize experiments or releases. They used the pickup trial's measurement checks to build a report for eligible, simple two-group comparisons. It included the assigned population, outcome estimates and their uncertainty, the agreed guardrails and explicit warnings about incomplete or invalid data.

The analyst compared it against her own calculations on reviewed examples, including an incomplete outcome window and missing assignments. The report had to refuse to supply a decision-ready result outside its supported conditions. It did not make the product decision.

When the next eligible report was due, the product manager tried it while the analyst independently checked the result. The product manager could explain the comparison and knew when to ask for help. They agreed on a narrow set of circumstances in which she could use it without requesting a fresh analysis each time. Novel designs and questionable data still went to the analyst.

There was now a possible way to remove a recurring handoff, rather than make it a little faster. Whether it was worth keeping would depend on how many requests it served, what exceptions occurred, and the work of maintaining the report and helping people use it. Chapter 6's lesson about counting the full cost applied here, too.

## A decision is part of the work

When the earlier-reminder trial finished, the result was less clear than Maya had hoped. The observed difference in collections was small and the uncertainty was too large to settle whether the change was worthwhile. Support conversations also suggested that some customers simply didn't know where to go.

The product manager kept the usual reminder timing for now and chose to investigate clearer instructions next. She recorded the reason with the trial result and told the engineers working on the other proposals. They could reconsider the deadline extension rather than finish it merely because they'd started.

The team hadn't needed a new meeting for every change. It had needed the right information to reach the people who could act on it, while there was still a choice to make.

Maya returned to the pull request list. The earlier reminder was still a technically good change. The team had learned something useful by not making it the default.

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

Next: Chapter 8, *The engineer you are becoming* (planned).
