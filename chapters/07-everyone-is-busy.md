# Chapter 7 — Everyone is busy. Why is nothing moving?

"Do we know if the reminders are working?" the product manager asked.

Maya was ready to tell her about the changes in progress. An agent had prepared a version of the pickup reminder scheduled 48 hours before the collection deadline instead of 24. Someone else was working on clearer collection instructions. A third proposal would give customers another day to collect their orders.

All three were attempts to solve the same problem: too many orders were going uncollected.

The original reminder had shipped, but nobody had established how much it helped. Priya still heard from customers who couldn't get to the collection point in time.

Maya closed the list of pull requests. It was an answer to a different question.

*This is a fictional story. The queue numbers and experiment arrangements are simplified teaching examples.*

## Work waiting for more work

Several changes were waiting for the shop's part-time analyst, who was also helping finance with its monthly report. Maya asked the agent to trace a few tickets from request to decision. She and the analyst checked the results together. Some changes had spent longer waiting for a useful answer than they'd taken to build.

Suppose the engineers used to bring the analyst two comparable measurement questions a week, and she could answer two. Now, with the agents' help, they bring five. She can still answer only two.

**What happens next?** Starting with an empty queue, how many questions will be waiting after three weeks? Assume five arrive at the start of each week, she completes two, and none leave the queue any other way.

<details>
<summary>Reveal the prediction</summary>

Three requests accumulate in the first week, six are waiting after the second, and nine after the third. The analyst still completes six reviews over the three weeks, just as before.

</details>

![With five requests arriving and two completed each week, the review backlog grows from three in week one to six in week two and nine in week three. Review output stays at two per week.](../assets/illustrations/measurement-review-queue.svg)

Five requests a week looks like progress on the engineers' dashboard. Nine unanswered questions look rather different on the analyst's.

The step limiting the flow of work is called a *bottleneck*. It needn't be the longest individual task. In reality reviews differ, and some questions won't need answering. Maya wanted to know why so much of this work needed one person's attention.

## What are we trying to find out?

The product manager favored earlier reminders. Priya was less convinced. "Some people arrive in plenty of time. They just can't find us."

They agreed to investigate the instructions too, without starting two overlapping trials.

They wanted more orders collected on time, without more unwanted messages or a less reliable service. The analyst suggested a comparison. Randomly choose which customers get the 48-hour policy and which keep the 24-hour policy, before either reminder could be sent. Include only orders with enough time remaining for either policy, and keep each customer's assignment stable. Random assignment gives them a fairer basis for comparing the two policies than letting the keenest customers choose. It doesn't guarantee the groups will be identical. The deadlines themselves would stay the same.

Suppose one group contains ten eligible orders. Two reminder handoffs fail. Six of the other eight orders are collected on time, and neither of the two is. Six out of eight (75%) looks better than six out of ten (60%). But the original group of ten is the one that matters, including the failed handoffs. The analyst would account for repeat orders from the same customer and agree on how to handle cancellations, deadline changes and how much evidence was needed to make a decision.

The notification log showed handoffs to the email system, but not reliably which group an order belonged to. Collection records were elsewhere. Maya and the analyst agreed what to record and join, using the existing privacy and retention rules.

The agent helped connect the records and prepare fictional test orders. Maya and the analyst counted the expected results by hand and checked the report. Operations checked that they could monitor and stop the trial. A promising collection rate wouldn't excuse a wrong deadline.

## When two good ideas get in each other's way

The earlier-reminder trial was ready to run when the owner of the deadline-extension proposal asked to release it. The instructions change was nearly ready as well.

Imagine a customer in the earlier-reminder group who gets an extra day to collect an order. The order is collected on that extra day. What has the shop learned about the earlier reminder?

Not much. It might have been the extra day that helped, rather than the earlier message. They could design a trial to compare both changes together, but hadn't done so. Extending deadlines also changed what counted as on-time collection.

The product owners and analyst considered separate customer groups, a joint trial or waiting. With few eligible orders, they decided to finish the reminder trial, including time for its last orders to reach their deadlines. They told the engineers and recorded which changes would wait.

Waiting had a cost. The later improvements might be valuable. If a serious defect in pickup instructions emerged, the responsible people could still fix it and record how the change affected the trial.

Meanwhile, Priya and Maya watched people trying to collect orders. One went to the wrong entrance. The email named the building but not the counter. The agent helped them prepare a few alternative messages to try with consenting participants outside the live trial. Other engineers could address unrelated work.

The trial had several clocks. Failed email deliveries might require action within minutes; uncollected orders couldn't be counted as overdue until their deadlines passed. Deploying sooner wouldn't shorten that observation window or conjure more customers.

## Does every decision need a specialist?

While the trial ran, Maya examined the queue. Several requests were really for the same report: who was in each group, what happened to their orders, and whether there was enough reliable evidence to compare them.

Some questions genuinely required the analyst's judgment. A new outcome definition or an experiment involving overlapping changes could not be settled by running the usual report.

They could send clearer requests to the analyst, generate a report for her to review, or let product use a checked report directly when a trial met its assumptions.

Maya and the analyst tried the last option. The pickup trial gave them a starting point. Their report showed the difference between the groups, how uncertain that estimate was, and whether the agreed safety and service limits had been breached. It warned when the data were incomplete or the trial didn't fit the supported design.

The analyst checked it against independent calculations, including trials with missing group records or orders whose deadlines hadn't passed. It had to withhold the comparison if the data didn't support it. It couldn't authorize a trial, a release or a product decision.

For another trial, the product manager ran the report while the analyst checked the answer independently. She could explain the result and knew when to ask for help. They agreed she could retrieve results herself for that class of trials. New designs and doubtful data still went to the analyst.

They would check which requests still needed help, how long decisions took, and how much the report cost to run and maintain. They wanted to remove waiting, not move the work to product.

## A decision is part of the work

The reminder trial finished without a clear answer. The observed difference in collections was too uncertain to settle whether earlier reminders were worthwhile. The product manager kept the usual timing and recorded the reason. The team didn't have to finish the deadline-extension feature merely because it had started.

They tried the clearer instructions next. The agent could change just the template, using the route they'd set up earlier. The analyst confirmed that the trial fit the report's supported design. When the last orders had reached their deadlines, the product manager could retrieve the result herself. In this fictional trial, the proportion of eligible orders collected on time was higher in the clearer-instructions group. The evidence met their agreed criteria without an observed breach of the safety or service limits. They kept the wording.

One afternoon Maya saw a customer follow the new instructions straight to the counter. No detour to the service desk. It was the sort of small improvement that never appeared in a count of merged pull requests.

Priya mentioned another difficulty: customers sometimes wanted to cancel one item in a prepaid order and collect the rest. The shop's ordinary cancellation flow was built around the whole order. An investigation into partial cancellations had been postponed months ago because it was hard to verify refunds and reservations together. With the reminder decisions settled, there was room to consider a different problem. Maya made a note.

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
