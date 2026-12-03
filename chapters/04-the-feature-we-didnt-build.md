# Chapter 4 — The feature we didn't build

The first email arrived at 14:00.

> Your order is waiting for collection. Please collect it by 14:00 tomorrow.

Maya had arranged for the shop's test system to send her a reminder for an order she had never collected. It looked good. Her coding agent had created a small service that checked pickup deadlines, scheduled reminder emails and retried failed deliveries. The tests passed.

Then she opened the deployment files to work out how the service would run in production. The shop already had a reminder worker for unpaid orders. The new one looked remarkably similar.

She searched for the function that retried emails and found two versions of it: the existing one and the one her agent had just written.

The shop hadn't acquired a new way of sending an email. It seemed to have acquired a second copy of one.

*This is a fictional story. The reminder rules and examples are simplified to help us reason about the technical decision.*

## A good result from a questionable plan

Product wanted a reminder scheduled 24 hours before an order's collection deadline. They agreed that a late-running job could still hand a reminder to the email system, provided the order was still ready for pickup and the deadline hadn't passed. If the deadline changed, the schedule should change too. The message would state the collection deadline rather than always promise 24 hours remained.

Product hadn't asked for a new service. That was a technical decision Maya and her agent had made.

She had already spent part of the morning preparing the change. Throwing it away felt wasteful, especially when there was nothing obviously wrong with it. Jon was less worried about the time she'd spent and more worried about the next change to the email system.

"If the provider changes the way we handle failed deliveries," he asked, "which worker will we have to fix?"

"Both," Maya said.

It might still make sense to keep two workers. But it was a cost she hadn't considered.

Maya remembered the payment fix in Chapter 1, where a closer look at the problem had changed the solution. This time she didn't need to reopen the product decision. She understood what the reminder should achieve. What she was reconsidering was how to achieve it.

## Find out what the shop already knows how to do

Maya asked the agent to stop work on the new service and investigate the existing reminder worker. She gave it a specific question: could an order-pickup reminder use the existing scheduling, email delivery and retry mechanism without changing the rules for other reminders?

The agent reported that the worker already accepted a time, a reminder type and an order reference. It could look up a handler for each reminder type. That handler decided whether the reminder was still appropriate; the worker dealt with running the job and delivering the message.

A *handler* is simply the piece of code responsible for a particular request or event.

The old payment-reminder handler checked whether an order was still unpaid. That rule didn't belong in a pickup reminder. But neither kind of reminder needed to invent its own way to handle a temporarily unavailable email provider.

Maya sketched three possibilities:

1. Keep the new pickup-reminder service separate.
2. Use the existing worker and add a pickup-specific handler.
3. Keep the workers separate but share the small piece that sends and retries email.

![Three technical arrangements. The first has two separate workers with their own scheduling and email delivery machinery. The second shares the existing reminder worker while keeping unpaid-order and pickup rules separate. The third shares only the email delivery helper.](../assets/illustrations/reminder-alternatives.svg)

"Why not put all the shop's messages through one worker?" Maya wondered.

Jon pointed to the login codes sent to customers. They looked like emails, too, but they needed to arrive quickly. A backlog of routine reminders mustn't delay someone trying to sign in.

The shop had deliberately kept login messages on a separate delivery path. Similar-looking code wasn't enough reason to combine the work.

It helped Maya to ask what would happen when something failed. Two services that send emails can have very different obligations to their users. Two functions that look almost identical can change for different reasons.

## Compare the choices before committing

Maya didn't want to ask the agent for three fully implemented systems and then spend the afternoon reviewing them. She already had the separate-service prototype. The cheapest useful experiment was to see if the existing worker could actually handle the new job.

She asked the agent to try the second option in a separate local checkout of the repository, so her first version remained available for comparison. She and Jon agreed to spend a short, bounded investigation on it. If the existing worker couldn't support the reminder's timing or failure requirements without a large redesign, they would reconsider the separate service.

First, they wrote down the behavior both versions needed to preserve. They used a fake clock and a fake email provider. No customers would receive any of the messages.

For the simple examples below, let the pickup deadline be hour 48. The reminder becomes eligible at hour 24. The handler should not hand a reminder to the email system before hour 24 or at or after the deadline. Assume a sequential local experiment in which the order and its current deadline are read immediately before deciding whether to hand a message to the delivery machinery.

| Order state and current deadline | Time | Expected behavior |
|---|---:|---|
| Ready, deadline 48 | 23 | No reminder yet |
| Ready, deadline 48 | 24 | Eligible for a reminder |
| Collected, deadline 48 | 24 | No reminder |
| Cancelled, deadline 48 | 24 | No reminder |
| Ready, deadline moved to 72 | 24 | Too early |
| Ready, deadline moved to 72 | 48 | Eligible under the new deadline |
| Ready, deadline 48 | 48 | Too late |

**What happens next?** Suppose a job was scheduled for hour 24, but the customer extends their collection deadline from hour 48 to hour 72. What should happen when the old job runs?

<details>
<summary>One possible answer</summary>

The handler should read the current deadline. At hour 24, the new deadline is still 48 hours away, so the old job must not send the reminder. The shop also needs a way to arrange the job for the new deadline, at hour 48.

Looking at the old job's scheduled time alone would not be enough. The facts it was created from have changed.

</details>

In the prototype, the existing worker could accept a new reminder type and use the handler's decision. The agent added the pickup rule and a message template. It also connected scheduling to the existing path that changed an order's collection deadline.

Maya kept the same expectations for both alternatives. As in Chapter 3, she wanted the answers to come from the business rule rather than whichever implementation she happened to prefer.

A few successful eligibility checks were not enough to settle the choice. The team also checked that the existing worker could schedule a job after a deadline change, avoid handing off the same logical reminder twice under its supported retry conditions, and continue handling unpaid-order reminders when a pickup message failed.

Actual email systems can lose replies, deliver messages late and handle failures in ways a local test doesn't simulate. The experiment couldn't establish every delivery guarantee. The team still needed its normal integration checks, capacity assessment and review before releasing the feature.

In this fictional case, the existing worker supported those requirements without a significant change to its delivery machinery. The separate prototype could work too, but the team would have to deploy, monitor and maintain another worker.

They chose the smaller addition. They kept the pickup and unpaid-order rules separate, left login messages alone, and didn't merge the new service.

## When should an agent question its assignment?

Maya could have told her agent to reuse the existing worker from the beginning. But she hadn't known it was suitable then.

Imagine that the agent had noticed the overlap first. What would you want it to do?

A useful response might be:

> The new reminder passes its tests, but I found an existing worker that appears to support the same scheduling and delivery behavior. I suggest checking whether it can handle pickup reminders with a separate handler before we introduce a second worker.

That is a rather better interruption than another perfectly tidy implementation of a mechanism the shop already has.

Maya could allow the agent to investigate a small alternative within the team's agreed technical boundaries. She couldn't allow it to quietly omit reminders, change the pickup policy or weaken safeguards to make the alternative easier to implement. Those decisions belonged to the people accountable for them.

Nor would she want the agent to stop and propose a new architecture on every ticket. If a straightforward change fits the existing design and there is no reason to suspect a problem, carrying on may be the most economical choice. Reconsidering a plan has a cost, too.

Maya recorded the reason for the switch in the pull request: what overlapped, which alternatives they considered and why the tests and operational constraints favored the existing worker. The team also noted that the first agent had missed the reminder mechanism. If similar misses kept happening, making the existing mechanism easier to discover could be worth investigating. There was no need to add a permanent rule for every surprise.

The pickup reminder still shipped after review. The new service did not. If the team had measured progress by how much code it merged, Maya's morning would have looked rather disappointing.

## Try a different situation

The shop has a background worker that creates small sales reports for staff. You're asked to add a downloadable report containing customer order histories. An agent finds the existing worker and suggests putting both kinds of reports through it.

Both tasks produce a file, and a prototype passes its basic functional tests.

There is one complication: a customer history may take several minutes to generate, while the small staff reports need to remain available promptly. Customer histories also contain private information.

Would you use the existing worker, create a separate one, or share only part of the implementation? What would you need to know before making that choice?

<details>
<summary>One possible answer</summary>

The fact that both jobs create a file is insufficient. Investigate whether the existing worker can keep large jobs from delaying smaller ones and enforce the different access, storage and retention rules.

A separate queue or worker may be justified if the jobs have very different resource demands or failure consequences. They might still share a file-format helper that has no access to private records and doesn't impose either job's security or scheduling policy on the other.

Try a small isolated experiment with a long-running export, a short staff report and an unauthorized request, using synthetic data. Establish the expected response times and access rules with the responsible people before comparing the alternatives. A working prototype that can expose customer histories to the wrong person isn't an acceptable choice.

The best answer depends on the requirements and evidence, not on how similar the code looks.

</details>

## Try it at work

Before asking an agent to introduce a new mechanism, give it a bounded investigation: search the relevant code, tests and active work for an existing way to achieve the same behavior. Ask it to identify the important differences as well as the similarities. If it finds a credible alternative, decide what small check would help you choose.

You may still end up writing the new mechanism. At least you'll know why it belongs there.

[Previous chapter](03-who-checks-the-checker.md) · [Learning path](../learning-path.md) · [Home](../README.md)

Next: [Chapter 5 — Why deleting code can be progress](05-why-deleting-code-can-be-progress.md).
