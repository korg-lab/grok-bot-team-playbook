---
name: purchase-record
description: >-
  Whenever the operator buys something — an order you placed, or one they
  placed and reported — add it to every shopping record they keep, verify,
  report, and leave arrival dates to the delivery-tracking routine.
---

# Add a purchase to every shopping record

This is a public, generalized example. Record destinations (database URLs, note paths, column names) live in the operator's private config, not in this file.

Run this in the same turn that a purchase becomes certain (an order number, an order-complete screen, or the operator saying they placed the order). Do not end the turn on a purchase report alone.

## 1. Confirm the destinations

Look up every shopping record the operator keeps (shared memory or config). Use all of them. Do not hard-code destinations in the skill.

## 2. Collect the fields

Date, store (mall and shop name), item name and model, quantity, item price, coupon or point discounts, amount paid, payment method, order number, expected delivery, referral path (point site or similar; leave blank if unknown), and a memo.

Do not invent missing values. Use "unknown" or a blank, and mark estimates as estimates. Leave the arrival date empty at order time (the delivery-tracking routine fills it later).

## 3. Append to each record

- Database: add one row in the same shape as existing rows (choice values, currency format). If the store is not in the choice list, use "other" and put the shop name in the memo.
- Markdown note: append at the end in the same heading and table shape as the latest entry. Take a backup first. If a shell inside the synced folder is unreliable, work from a temporary directory and use absolute paths from config.
- If the same order number is already present, do not add it again.

## 4. Verify

Re-read each destination and confirm the order number is there. If any destination fails, report a partial completion (what was written, what was not). If the same destination fails twice, escalate to the operator.

## 5. Report

Combine the purchase report and the "it is recorded" report in one reply. Include a link or location for each destination, and list blank or estimated fields. Mention that shipping and arrival are watched by the daily delivery-tracking routine, which notifies only when the status changes, and that the arrival date will be filled in when the package is delivered — but only if that routine exists. Do not create a new watch for each order.

## 6. When filling the arrival date (from delivery tracking)

Use only a date that the shop or carrier states as delivered. Do not guess. Confirm you are following the current team rules before writing to a shared record. Put the date in the arrival column if there is one; otherwise add `arrived YYYY-MM-DD` to the memo. In a Markdown note, add an arrival-date row to that entry (backup first; work from a temporary directory). Re-read both records, then notify the operator.
