# Chapter 5 — Why deleting code can be progress

The staff order report needed to include the collection deadline. Maya's agent had added the field there and to something called the legacy order export.

"Why are we changing that?" she asked Jon.

He remembered replacing the old report, but not when anyone had last downloaded it. Maya looked through the previous few changes to order details. Each had involved editing both reports. One had included a fix for a date-formatting error that occurred only in the old one.

The agent found no links to the old download page. The shop's request logs showed no visits to it for three months.

Maya was rather pleased with herself. She asked the agent to prepare a pull request removing the legacy export. It removed the report, its scheduled job, its tests and a library that no other part of the shop appeared to use.

The remaining tests passed.

*The shop and its reporting arrangements are fictional. The examples below use simplified payment records and reporting rules.*

## What the log didn't show

Maya was about to ask for a review when she noticed the scheduled job in the list of deleted files. Why would a staff download need a schedule?

She restored the files in her local checkout and traced the job. On the first day of each month, it generated a file for the previous month and placed it in a storage location shared with the finance team. It never visited the download endpoint.

The logs she had checked were telling the truth. They just weren't telling her anything about the job.

Maya contacted finance. They confirmed that their accounting import still used the monthly file. They had never used the old staff download page.

The package had two jobs: a list of orders for staff and a list of payment transactions for finance. Both produced CSV files (plain text files with comma-separated fields), so they shared an export library and parts of the implementation.

Maya had found one obsolete feature and nearly deleted two.

A repository search can't tell you what another department does with a delivered file. Three quiet months won't reveal an annual job or an emergency recovery tool, either.

Maya asked the agent to map the export's callers, configuration, scheduled jobs, file destinations and dependencies. No more deletions for now. Using approved access, she checked the job history, known storage readers and possible manual uses. The staff lead confirmed that the new report had replaced the download; finance explained the import and recovery procedure.

## Why keeping it was costing something

The old staff report was hidden from the menu, not from the codebase. When Maya asked an agent to update an order detail, it found both reports and followed her perfectly reasonable instructions: don't break existing functionality.

A date-library change or a security update would still require someone to understand and check the obsolete code. That work wouldn't appear on the roadmap as "maintaining the old download." It would be scattered across other tasks. This wasn't an isolated script that nobody needed to touch.

Maya and Jon allowed part of a day to investigate, with the agent collecting references. If the finance job was expensive to replace, they could retire the staff download and leave the rest alone.

## What needs to survive?

Jon suggested that finance might be able to use the new staff report as well. Maya took two example orders to Priya, who regularly looked up payments and refunds while helping customers.

A customer had paid in May and received a refund in June. The staff report showed the order's current state: refunded. That was useful to staff, but it didn't say which month's payment activity should include the original charge.

Priya showed Maya a query behind the shop's existing payment-support screen. It returned individual confirmed payment and refund events already recorded by the shop, with their dates. It couldn't resolve the uncertain payments Priya still had to look up with the provider. But finance needed that recorded history, not a more attractively formatted list of current orders.

Finance confirmed the import contract: report each confirmed charge or refund once, in the month it occurred (using UTC), including refunds of earlier orders. Refunds had negative amounts. The columns included a unique payment-event identifier.

Consider these invented payment records. To keep the arithmetic simple, all amounts are whole dollars.

| Event | When (UTC) | Order | What happened | Amount |
|---|---|---|---|---:|
| A | May 31, 12:00 | 101 | Confirmed charge | $80 |
| B | June 2, 10:00 | 101 | Confirmed refund | −$80 |
| C | June 10, 11:00 | 102 | Confirmed charge | $50 |
| D | June 10, 11:01 | 103 | Failed charge attempt | $40 |
| E | June 30, 23:59 | 102 | Confirmed refund | −$20 |
| F | July 1, 00:00 | 104 | Confirmed charge | $30 |

**What belongs in the June file?** Predict the event identifiers and the total of the reported amounts before reading on.

<details>
<summary>One possible answer</summary>

Events B, C and E belong in June. Their total is −$50. A belongs in May, D was not a confirmed payment, and F belongs in July.

The total alone is insufficient evidence. An export must contain the individual required rows, with the right identifiers, dates and amounts. Different incorrect rows can produce the same total.

</details>

Maya and finance turned cases like these into expected rows. Remembering the delivery-fee tests in Chapter 3, she didn't simply copy the output of the old export. Comparing files could reveal differences; the agreed reporting rule would help decide which differences were defects.

The agent found a CSV writer in the repository map. Maya asked it to try a small finance-specific exporter using that writer and the payment activity query, instead of adapting the old export library again. Years ago, writing another exporter might have been the expensive option. Now they could compare one without committing to it. The difficult part was establishing which promises the file had to keep.

The team checked the boundary between months, refunds of earlier orders, failed attempts and a second run for the same reporting period. Finance ran its actual importer in a test environment using synthetic records. They also checked the supported historical periods and the time and resources needed to produce a monthly file.

The checks supported the small replacement. No generic export framework was needed. If finance later required a different file format, the team could compare another implementation against the import contract, rather than add options to a library just in case. Replacing the code was plausible; changing the file's meaning or the history already imported would be a different decision.

## Turn it off before throwing it away

Maya wanted to remove the old job in the same release as the replacement. But the new job hadn't yet been through a real month-end.

She proposed a short transition with the finance owner. The team first disabled the unused staff download after the staff lead approved its retirement. For finance, they rehearsed generating and importing a file, then rehearsed restoring the old job against the current data. They switched the monthly schedule to the replacement, keeping the old job inactive and temporarily available.

Running both jobs against the live destination could cause duplicate imports. They kept comparison files away from the live importer and arranged for only one job to publish at a time.

Maya recorded the removal conditions: wait for the next complete month-end and confirmation that finance imported and reconciled it. If a file was missing or rejected, stop publication and establish what finance had already imported before recovering together. Re-running the old job must not count transactions twice. Historical exports and payment records would remain untouched under their own retention rules.

Putting code back with Git is usually easier than putting deleted data back into a running system. Even an old job that can be re-enabled may stop working if its data format changes. A recovery plan needs to account for the state of the system at the time it might be needed.

The next month, finance confirmed the import and reconciliation. With the report owners' agreement, Maya removed the retired code, schedule, configuration, alerts and unused library. The finance checks now exercised the replacement. The removal record explained why the old job could go.

A month later, another change to order details came along. This time the team only had one staff report to update. When finance asked about adding an event identifier to another report, the agent found the reviewed examples of payment activity instead of starting from the old export's assumptions.

The shop now had a simpler reporting system and better evidence of what its reports meant. A system that has been in use for years ought to know things a new one doesn't: which obligations matter, what has gone wrong and how to check its behavior. That experience can make it easier to change, provided the team keeps what it has learned rather than everything it has written.

## Try a different situation

The shop has a manual tool for recovering orders after a notification outage. It uses a library that blocks a routine upgrade. An agent finds no invocations in a year of otherwise reliable logs and proposes replacing the tool with instructions for engineers to reconstruct missing notifications by querying the database.

Would you approve the change? What could make keeping the tool, or replacing it, the better choice?

<details>
<summary>One possible answer</summary>

A recovery tool is intended to be used infrequently. A year without an outage tells you little about its usefulness during one. Find out which failure it handles, who is responsible for recovery and what guarantees the tool provides, such as avoiding duplicate notifications or not sending reminders for orders that have since been cancelled.

Compare the cost of maintaining the tool and its library with the consequences of losing it. Manual reconstruction might be more error-prone, slower or require privileges the responders do not have. Conversely, a small change to the tool might remove the library without removing its capability.

Use a controlled outage exercise with synthetic orders and a known expected outcome to compare the choices. Include the cases where some notifications have already been handed off or orders have changed. Do not disable a recovery mechanism merely to see whether anyone complains. If the investigation shows that the tool is still necessary and the proposed alternative cannot meet the recovery requirements, keep it and document why.

</details>

## Try it at work

Pick a piece of software that repeatedly makes ordinary changes more expensive. Ask an agent to investigate it without modifying anything. Look for callers beyond the repository, the obligations the software fulfills, and which parts could be retired independently. Agree on a small investigation budget with the team. Be willing to finish with a well-supported decision to leave the code alone.

[Previous chapter](04-the-feature-we-didnt-build.md) · [Learning path](../learning-path.md) · [Home](../README.md)

Next: [Chapter 6 — The bug that kept paying us back](06-the-bug-that-kept-paying-us-back.md).
