# Chapter 4 — The feature we didn't build

The first email arrived at 14:00.

> Your order is waiting for collection. Please collect it by 14:00 tomorrow.

Maya had arranged for the test shop to send a reminder for an order she had never collected. Her coding agent had created a service to check pickup deadlines, schedule emails and retry failed deliveries. It worked.

Before preparing the pull request, Maya asked the agent to examine the deployment changes. It pointed out an existing reminder worker for unpaid orders. Following the file references, Maya found two versions of the function that retried emails.

The shop hadn't acquired a new way of sending an email. It seemed to have acquired a second copy of one.

*This is a fictional story. The reminder rules and examples are simplified to help us reason about the technical decision.*

## A good result from a questionable plan

Product wanted a reminder scheduled 24 hours before the collection deadline. A late job could still hand off a message if the order was ready and the deadline hadn't passed. A changed deadline meant a changed schedule. The email would state the actual deadline, not promise that 24 hours remained.

Product hadn't asked for a new service. That was a technical decision Maya and her agent had made.

She was tempted to finish the new worker anyway. It worked, and she was rather proud of it. Jon was more worried about the next change to the email system.

"If the provider changes the way we handle failed deliveries," he asked, "which worker will we have to fix?"

"Both," Maya said.

It might still make sense to keep two workers. But it was a cost she hadn't considered.

Unlike the payment ticket, this one had a clear goal. What Maya needed to reconsider was the technical plan.

## Find out what the shop already knows how to do

Maya asked the agent to stop work on the new service and investigate the existing reminder worker. She gave it a specific question: could an order-pickup reminder use the existing scheduling, email delivery and retry mechanism without changing the rules for other reminders?

The existing worker accepted a time, a reminder type and an order reference. For each type it had a *handler*: a piece of code that decided whether the reminder was appropriate. The worker ran the job and delivered the message.

The old payment-reminder handler checked whether an order was still unpaid. That rule didn't belong in a pickup reminder. But neither kind of reminder needed to invent its own way to handle a temporarily unavailable email provider.

Maya sketched three possibilities:

1. Keep the new pickup-reminder service separate.
2. Use the existing worker and add a pickup-specific handler.
3. Keep the workers separate but share the small piece that sends and retries email.

![Three technical arrangements. The first has two separate workers with their own scheduling and email delivery machinery. The second shares the existing reminder worker while keeping unpaid-order and pickup rules separate. The third shares only the email delivery helper.](../assets/illustrations/reminder-alternatives.svg)

"Why not put all the shop's messages through one worker?" Maya wondered.

Jon pointed to the login codes sent to customers. They looked like emails, too, but they needed to arrive quickly. A backlog of routine reminders mustn't delay someone trying to sign in.

The shop had deliberately kept login messages on a separate delivery path. If the login-code service needed different timing, that shouldn't require retesting every reminder. Similar-looking code isn't the same as shared responsibility.

## Compare the choices before committing

Maya already had the separate-service prototype. The cheapest useful experiment was to see whether the existing worker could handle the new job, rather than build three systems and review them all.

Jon wasn't sure the existing worker could schedule orders whose deadlines changed. They agreed to give the experiment an hour. Maya asked the agent to try the second option in a separate local checkout. If the worker couldn't meet the timing or failure requirements within that budget, they would reconsider the separate service.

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

Maya kept the same independently worked expectations for both alternatives.

A few successful eligibility checks were not enough to settle the choice. The team also checked that the existing worker could schedule a job after a deadline change, avoid handing off the same logical reminder twice under its supported retry conditions, and continue handling unpaid-order reminders when a pickup message failed.

A local experiment can't establish how a real email provider handles lost replies or delayed delivery. Before release they still needed integration checks, capacity assessment and review.

In this fictional case, the existing worker supported those requirements without a significant change to its delivery machinery. The separate prototype could work too, but the team would have to deploy, monitor and maintain another worker.

They chose the smaller addition, leaving the login messages alone. The agent had also offered to make a general-purpose reminder language, with conditions configurable for future kinds of messages. Maya declined. Another small handler was cheap enough to write when needed; a new language would give them another thing to understand and test. She wanted consistent scheduling and retry behavior, not a single implementation of every business rule.

## A boundary for the next change

Priya read the test email. "Can we make the collection instructions clearer without changing all that?"

Maya and Jon kept the eligibility rule and delivery in reviewed code. They made the wording a plain template: text with a few allowed placeholders, such as the collection location. The existing renderer inserted escaped text values from the order and appended the actual deadline in a fixed field. It did not execute code in the template. A changed template could neither schedule a job nor look up another customer's order.

The team gave the agent a template-only task. An independently controlled check blocked the change from merging if it touched files outside the allowed template, and the agent had no live sending credentials. Another check rejected unsupported placeholders. They still read sample emails: the agent might use the correct deadline field and contradict it in the wording. A bounded mistake can still inconvenience people.

This was more useful than asking the agent to promise not to touch the scheduler. The software and the working environment helped enforce the distinction. If a later request genuinely needed different timing, it would go through the broader review route.

## When should an agent question its assignment?

The agent had found the overlap, but late. Looking at earlier reviews, Maya found two other useful mechanisms buried in unrelated-looking directories.

They put a short map of existing mechanisms near the agent's startup instructions. The reminder worker, CSV writer and a few other pieces had links to their checks and limitations. Before adding a mechanism, agents would look for existing code and overlapping work.

Two fresh sessions with the same model tried an isolated assignment: add a staff reminder about an outstanding return. With the old repository the agent missed the worker; with the map it investigated the worker before writing code. One comparison justified trying the map, not assuming it would always help.

Maya recorded why they'd chosen the worker. The map would need updating, and if it sent agents on needless detours the team would revise it. Reconsidering a plan has a cost, too.

The pickup reminder shipped after review. The new service did not. Maya had two things to show for the work: a reminder and an easier way to approach the next reminder task.

## Try a different situation

The shop has a background worker that creates small sales reports for staff. You're asked to add a downloadable report containing customer order histories. An agent finds the existing worker and suggests putting both kinds of reports through it.

Both tasks produce a file, and a prototype passes its basic functional tests.

There is one complication: a customer history may take several minutes to generate, while the small staff reports need to remain available promptly. Customer histories also contain private information.

Would you use the existing worker, create a separate one, or share only part of the implementation? What would you need to know before making that choice?

Now suppose that, while you are working on the prototype, the person responsible for privacy decides that completed customer exports must expire sooner than the original plan allowed. Tomorrow you have a new agent session and the old prototype and tests are still green. What would you want the new session to know, and what would you need to verify yourself before accepting its work?

<details>
<summary>One possible answer</summary>

The fact that both jobs create a file is insufficient. Investigate whether the existing worker can keep large jobs from delaying smaller ones and enforce the different access, storage and retention rules.

A separate queue or worker may be justified if the jobs have very different resource demands or failure consequences. They might still share a file-format helper that has no access to private records and doesn't impose either job's security or scheduling policy on the other.

Try a small isolated experiment with a long-running export, a short staff report and an unauthorized request, using synthetic data. Establish the expected response times and access rules with the responsible people before comparing the alternatives. A working prototype that can expose customer histories to the wrong person isn't an acceptable choice.

For the changed retention requirement, find the current decision and the person who owns it. Record what the earlier prototype established, which tests still apply, and which need revising independently against the new requirement. The work record should point a fresh session to the current decision, the actual code under review and what remains to be established. Ask the agent to explain what changed and inspect the resulting checks, rather than accepting a summary from its previous conversation. If another engineer is still working on the affected change, coordinate before editing the same work. Do not grant live data access or release authority merely to resume the task.

The best answer depends on the requirements and evidence, not on how similar the code looks. A useful engineering record helps the next person understand why a result was accepted and when it no longer applies.

</details>

## Try it at work

Before asking an agent to introduce a new mechanism, give it a bounded investigation: search the relevant code, tests and active work for an existing way to achieve the same behavior. Ask it to identify the important differences as well as the similarities. If it finds a credible alternative, decide what small check would help you choose.

You may still end up writing the new mechanism. At least you'll know why it belongs there.

[Previous chapter](03-who-checks-the-checker.md) · [Learning path](../learning-path.md) · [Home](../README.md)

Next: [Chapter 5 — Why deleting code can be progress](05-why-deleting-code-can-be-progress.md).
