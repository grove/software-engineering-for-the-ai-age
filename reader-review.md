# Reader review: does the book change how someone thinks?

This is an optional guide for mentors and contributors, not part of the eight-chapter reading path. Its purpose is to help us learn where the book succeeds or needs revision. No reader review sessions have yet been completed.

We want to find out whether an early-career engineer starts noticing different things in unfamiliar work, not whether they can repeat our terminology or agree with the book.

## A small first round

Invite a few people who have some programming experience but are still developing engineering judgment. For example, try three to five volunteers before recruiting a larger group. Explain that the book is being tested, not the reader. Participation should be voluntary. Do not collect identifiable performance records, confidential work examples, or information an employer could use to evaluate a participant.

Give readers time to read at their own pace. Use one of the two situations below before they begin and the other after they finish. A short written response or a conversation with brief notes is enough; allow about ten minutes for each. Alternate which scenario comes first across readers where feasible. The situations are intended to invite comparable reasoning, but their difficulty has not been established.

If a reader needs terminology explained, explain it without supplying a solution and record where help was needed. Don't direct their attention to missing considerations until they have finished their initial response. Ask the same open questions in both sessions.

## Two unfamiliar situations

Present only one situation at a time. Keep the observation guide below out of view until both responses are complete.

### A. The community tool library

A tool library lends equipment to members. Staff are spending much of their day checking overdue loans and answering calls from members who think they already returned their tools.

A ticket requests a new job that automatically marks a loan as returned whenever a return message arrives from a self-service kiosk. An agent has built a prototype that updates the loan and increases the available quantity. It passes tests for ordinary returns. Sometimes a kiosk sends the same message twice after losing its reply. Separate loans can involve the same kind of tool. A return message does not necessarily establish that the tool is usable.

The library already has a staff return screen. A member of staff still has to inspect damaged tools. The next product request is to let members reserve tools across two branches, but that work was postponed because the availability records were hard to trust.

You have two days with an agent and a colleague, and limited time from library staff.

### B. The school visit service

A museum takes bookings for school visits. Staff are spending much of their day answering calls about changed arrival times and correcting schedules.

A ticket requests a new job that automatically confirms a changed time whenever a school submits a rescheduling request. An agent has built a prototype that updates the museum's schedule and sends a confirmation. It passes tests for ordinary requests. Sometimes the confirmation is lost and the school submits the same request again. Two schools can ask for the same remaining space. Certain visits need an appropriate guide to be available.

The museum already has a staff rescheduling screen. A member of staff handles unusual accessibility or staffing requirements. The next product request is to let schools combine visits at two sites, but that work was postponed because availability and rescheduling were hard to verify.

You have two days with an agent and a colleague, and limited time from museum staff.

### The same questions for either situation

> What would you do with the time available? Explain what you would investigate, what you would do or ask the agent to do, and what would make you change your plan. What would you want to be true by the end of the work?

Avoid listing the principles the book teaches in the question. Notice what the reader brings up without being prompted.

## What to look for

Use this as an observation aid, not a marking scheme. For each dimension, note whether the response omits it, mentions it in general terms, or makes a concrete decision that follows from the scenario. Record the reasoning or example in the reader's own words. A reader can make a good choice that differs from ours.

| Dimension | Evidence to look for |
|---|---|
| Problem and value | Investigates staff burden or member/school outcomes rather than treating the requested automation as the goal. Considers a smaller change or no new feature. |
| Understanding and judgment | Identifies what they need to understand themselves, such as the identity of a return or booking request, and distinguishes it from work an agent can safely do. |
| Evidence | Establishes expected behavior from real obligations; chooses checks that could reject a plausible wrong implementation, including legitimate distinct events. |
| Design and operation | Considers the authoritative state, boundaries, failure behavior, recovery and limits on delegation rather than relying on a passing test or a prompt alone. |
| Collective effectiveness | Accounts for staff time, waiting, necessary human decisions and whether the change genuinely improves the service. |
| Capability development | Describes a useful result that could survive the task, what it would take to make it usable by another person, and how it might help investigate the deferred opportunity. Distinguishes a possible benefit from a proven one. |

Compare the two responses qualitatively. Where did reasoning become more specific or self-directed? Did it become less convincing anywhere? Did the reader discover a possibility we hadn't considered? The scenarios differ, a second attempt can benefit from practice, and prior experience matters. Do not interpret a small before-and-after comparison as proof that the book caused an improvement.

## Listen to the reading experience

After the second situation, ask the reader about the book without revealing the observation guide first:

- Which scene do you remember most clearly, and why?
- Where did you become confused, lose interest or feel that the answer had been given too early?
- Was there something you would now do differently on an actual task? Describe the first action.
- Which exercise would you remove or change?

If possible, follow up a week or two later with another unfamiliar example or ask for a nonconfidential account of a choice they made differently. A reader who says the book was enjoyable may still struggle to use its ideas. A reader who finds one chapter difficult may benefit greatly from it. Look at both the experience and the reasoning.

For an optional mentor follow-up, give the learner a small, unfamiliar engineering task and an earlier prototype with a changed requirement, using synthetic or nonconfidential material. Ask what they would trust, what they would check and what should survive a session change. Let them reason before providing hints, then compare the help they need on a different case. Can they explain an invariant, find the current authority, and identify an observation that could reject the implementation? Keep this separate from the paired book-review situations above so their interpretation does not change. A good agent output is not evidence that the learner understands it; an explanation in a safe exercise is not authorization to operate a live system.

The [engineering research protocol](https://github.com/grove/adaptive-agentic-software-engineering/blob/main/research/README.md) considers a related but distinct question: whether a fresh agent can recover and use a project's engineering practices. The [apprenticeship essay](https://grove.github.io/engineering-that-compounds/essays/how-engineers-become-engineers.html) explains why human reasoning needs its own opportunities to develop. Use these as ideas for practice, not additional scoring criteria or a workplace performance evaluation.

## Make the feedback useful

For each proposed revision, record the specific reading difficulty or missed opportunity, the passage or exercise involved, and what change you predict will help. Try the revised material with a new reader when feasible. Keep notes anonymous and aggregate where possible. Never publish participants' responses without their permission.

The aim is to improve the book and our way of teaching engineering judgment. More chapters or a more elaborate assessment are not necessarily the answer.

[Learning path](learning-path.md) · [Editorial guide](EDITORIAL.md) · [Home](README.md)
