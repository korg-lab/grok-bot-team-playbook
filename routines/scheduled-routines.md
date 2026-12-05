# Scheduled routines (examples)

These are generalized designs from a live Grok Bot team. Times are in Japan Standard Time (UTC+9). Account IDs, private URLs, and operator-specific lists stay in private config.

The standing rule for every job below: **if nothing new passes the filter, send nothing.** Do not send a "no news today" message. Do not repeat an item that was already reported, except where a routine explicitly allows a one-line start-day or last-day reminder.

## Daily

| Time (JST) | Name | Purpose | Quiet rule |
|---|---|---|---|
| 07:00 | Holdings revaluation | Refresh prices on the holdings dashboard. Do not place or recommend trades. | If prices cannot be fetched, report the failure. If nothing else changed, do not add commentary. |
| 07:05 | Campaign scan | Look for point-rebate campaigns that are usable nationwide or in the operator's city, and that are new or still active today. Skip distant, local-government-only deals. Verify kept items on an official page. | Nothing new (and no start-day or last-day one-liner) → stay silent. |
| 07:37 | Morning brief | A short brief that leads with today's tasks. Omit empty sections. | If a section has nothing to say, drop the section. Do not pad. |
| daytime, as filings appear | Disclosure watch | Watch official disclosures for current holdings only. If something new appears, send a short note: what it says, a link to the primary source, and whether an existing audit score should be revisited. | Quiet day → stay silent. Never recommend a trade. |
| 19:00 | Delivery tracking | Check in-flight orders. Notify only when the shipping stage changes. When a package is marked delivered, fill the arrival date in the purchase record (see `skills/purchase-record`). | No open orders: pause this routine. Resume it when a new purchase is recorded. No status change → stay silent. |

Other daytime jobs (for example a dashboard sync a few times a day) follow the same quiet rule: update the artifact if needed, and notify the operator only when something they should see has changed.

## Weekly

| When (JST) | Name | Purpose | Quiet rule |
|---|---|---|---|
| Wednesday and Sunday morning | Article proposals | The planning bot sends three article ideas for the blog (title options, intended reader, affiliate fit, outline). Write only the idea the operator picks. | If the operator has asked to skip a cycle, stay silent. Do not write or publish unprompted. |
| Wednesday 09:10 | Team self-improvement scan | Look for repeated corrections, noisy routines, and chores the operator still does by hand. Propose skill or routine fixes only. | Nothing worth proposing → stay silent. |

## As events happen (not a clock)

| Trigger | Name | Purpose | Quiet rule |
|---|---|---|---|
| A reservation, application, or exam appointment is handled | Deadline reminder | Add a pre-deadline task in the task app (`skills/deadline-reminder-todoist`). | Do not also create a one-off scheduled routine for that deadline. |
| An article is published on note.com | Post-publish record | Daily note line, ledger row, and one X announcement draft (`skills/note-obsidian`). | Do not announce to X yourself. Do not link drafts that are not public. |
| A purchase is confirmed | Purchase record | Write the order to every shopping record (`skills/purchase-record`). | Do not create a new delivery watch per order; reuse the daily routine. |
| A specialist handoff is overdue | Handoff follow-up | The chief of staff nudges from a single follow-up ledger. | Do not invent a new reminder routine for each task. |

## Design notes

- Prefer one recurring job with a filter over many one-off alarms.
- Log what was already reported, so the next run can stay quiet.
- Login trouble on a scheduled job should not wake the operator at night. Queue a one-line note for the next morning brief.
- Never send, pay, or delete from a routine. Routines draft and record; the operator approves irreversible steps.
