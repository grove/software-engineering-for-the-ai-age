# Chapter 5 — Why deleting code can be progress

The shop had acquired a new collection deadline field. Maya's agent had added it to the staff order report and to something called the legacy order export.

"Why are we changing that?" she asked Jon.

He remembered replacing the old report, but not when anyone had last downloaded it. Maya looked through the previous few changes to order details. Each had involved editing both reports. One had included a fix for a date-formatting error that occurred only in the old one.

The agent found no links to the old download page in the staff application. The shop's request logs showed no visits to its download endpoint for the past three months.

Maya was rather pleased with herself. She asked the agent to prepare a pull request removing the legacy export. It removed the report, its scheduled job, its tests and a library that no other part of the shop appeared to use.

The remaining tests passed.

*The shop and its reporting arrangements are fictional. The examples below use simplified payment records and reporting rules.*

## Where did the customers go?

Maya was about to ask for a review when she noticed the scheduled job in the list of deleted files. Why would a staff download need a schedule?

She restored the files in her local checkout and traced the job. On the first day of each month, it generated a file for the previous month and placed it in a storage location shared with the finance team. It never visited the download endpoint.

The logs she had checked were telling the truth. They just weren't telling her anything about the job.

Maya contacted finance. They confirmed that their accounting import still used the monthly file. They had never used the old staff download page.

The export package did two jobs. One produced a list of orders for staff; the other produced a list of payment transactions for finance. Because both created CSV files (plain text files containing rows of comma-separated values), the two had ended up living together, sharing parts of the implementation and an old export library.

Maya had found one obsolete feature and nearly deleted two.

A repository search can tell you a great deal about what code refers to other code. It cannot tell you what a program in another department does with a file once it has been delivered. Similarly, three months of silence in a request log cannot tell you whether a job runs once a year, whether someone uses a recovery tool during an emergency, or whether the log records that activity at all.

Maya asked the agent for a different kind of help: map the export's entry points, configuration, scheduled jobs, storage destinations, tests and dependencies. For each one, she wanted the evidence that it was used or unused, and what the agent could not establish. No more deletions for now.

With the team's approved access, she checked the job history and asked the people responsible for the reports about their work. The staff lead confirmed that the new order report had replaced the download; finance explained the monthly import and its recovery procedure. They also identified who could approve changes to each.

## Why keeping it was costing something

The old staff report was hidden from the menu, but it was still visible to anyone working on the codebase. When Maya asked an agent to update an order detail, it found both reports and preserved both sets of behavior. She had given it perfectly reasonable instructions: don't break existing functionality.

Now imagine the team replacing its date library. Engineers would need to understand how the old export used it, adjust the tests and check the output. If a security update were needed for the export library, someone would still have to assess it.

None of that work would appear on the roadmap as "maintaining the old download."

It would be spread across other tasks, each a little more involved than it needed to be. The work might not be large enough to justify an investigation if the code were isolated and rarely touched. This export kept turning up in changes the team was already making.

Maya and Jon agreed to spend part of a day investigating what could be retired. If a replacement for the finance job turned out to require a large migration, they could remove the unused staff download and leave the rest alone.

## What needs to survive?

Jon suggested that finance might be able to use the new staff report as well. Maya took two example orders to Priya, who regularly looked up payments and refunds while helping customers.

A customer had paid in May and received a refund in June. The staff report showed the order's current state: refunded. That was useful to staff, but it didn't say which month's payment activity should include the original charge.

Priya showed Maya a separate query used by the shop's payment-support screen. It returned individual confirmed payment and refund events, with their dates. Finance needed that history, not a more attractively formatted list of current orders.

Maya checked the finance import specification with its owner. For the example, their agreement was to report each confirmed charge or refund once, in the month the event occurred (using UTC), including refunds of orders placed in earlier months. Refunds appeared as negative amounts. The importer required a particular set of columns, including a unique payment-event identifier.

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

Maya and finance turned cases like these into expected rows. They didn't simply copy the output of the old export. As Maya had learned with the delivery-fee tests in Chapter 3, that could preserve mistakes rather than catch them. Comparing old and new files was useful for finding differences; the agreed reporting rule would help them decide whether a difference was a defect.

The agent tried a small replacement using the payment activity query and a CSV writer already used by the reporting system. It kept a finance-specific step to arrange the columns and deliver the file on schedule.

The team checked the boundary between months, refunds of earlier orders, failed attempts and a second run for the same reporting period. Finance ran its actual importer in a test environment using synthetic records. They also checked the supported historical periods and the time and resources needed to produce a monthly file.

In the story, the existing query and writer were suitable. There was no need to retain the old export's separate way of gathering payment events or its special library. There was still a need to produce the finance file.

## Turn it off before throwing it away

Maya wanted to remove the old job in the same release as the replacement. But the new job hadn't yet been through a real month-end.

She proposed a short transition with the finance owner. The team first disabled the unused staff download after the staff lead approved its retirement. For finance, they rehearsed generating and importing a file, then rehearsed restoring the old job against the current data. They switched the monthly schedule to the replacement, keeping the old job inactive and temporarily available.

Both jobs could write the same kind of file. Running both against the live destination would be a poor way to compare them. It could cause duplicate imports. They kept comparison files away from the live importer and arranged for only one job to publish at a time.

Maya wrote the removal conditions in the tracking issue:

- Wait for the next complete monthly delivery and confirmation that finance imported and reconciled it successfully.
- If a file is missing or rejected, stop publication, establish what finance has already imported, and coordinate recovery using the rehearsed old job if appropriate. Re-running an export must not silently count the same transaction twice.
- Keep historical exports and payment records untouched. Their retention rules are a separate decision.

Putting code back with Git is usually easier than putting deleted data back into a running system. Even an old job that can be re-enabled may stop working if its data format changes. A recovery plan needs to account for the state of the system at the time it might be needed.

The next month, the new file arrived and finance confirmed the import and reconciliation. The team reviewed the remaining uncertainties with the report owners. With their agreement, Maya removed the retired download, old export implementation, inactive schedule, obsolete configuration, alerts and the unused library. The finance behavior checks remained, now exercising the replacement. The removal record explained who had used the old job and why it was safe to retire it.

A month later, another change to order details came along. This time the team only had one staff report to update.

The small finance-specific exporter remained. It was software worth maintaining. Maya had made the shop easier to change without making finance's work harder. The reason for doing it had very little to do with the number of lines in her final diff.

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

Next: Chapter 6, *The bug that kept paying us back* (planned).
