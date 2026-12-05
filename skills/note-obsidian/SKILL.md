---
name: note-obsidian
description: >-
  When the operator publishes a note.com article, add a link to that day's
  daily note, upsert one row in the article ledger, and offer a single
  draft for an X announcement.
---

# After a note.com article is published

This is a public, generalized example. Keep vault paths, spreadsheet IDs, and account names in the operator's private config, not in this file.

## When

Right after the operator publishes a note.com article, or reports that it is live.

## Before writing

- Shared notes and ledgers are about to change, so confirm you are following the current team rules.
- Do not start a shell inside the synced notes vault. Work from a temporary directory and use absolute paths from config.

## Do

1. Confirm the public URL and title, and the publish date in the operator's timezone. Open the URL and check that it returns HTTP 200 and shows the expected title.
2. Open that day's daily note in the local Markdown vault (path from config).
3. Under the notes heading (for example `## ノート`), add the article title and public URL, in the same shape as existing lines. If the same URL is already there, do not add it again.
4. Do not write the link into the diary section.
5. Do not link unpublished drafts.
6. Re-read the daily note and confirm the URL appears exactly once under the notes heading.
7. Article ledger (a spreadsheet whose ID lives in config):
   - Reload the sheet and look for a row with the same article URL (an automatic job may have added it already).
   - No row yet: add one row (title, URL, publish date; if the article has affiliate links, also the network name, the link URL, the final destination, the check date, and the HTTP status).
   - A row already exists: do not add a second row. Fill only empty cells (network, link URL, destination, check date, HTTP status, result memo) from what you just checked. Do not overwrite cells that already have values, and do not touch later measurement dates or measured values.
   - If there is no affiliate link, set the network to "none", the result memo to "no affiliate link in the body", the check date to the publish date, and HTTP to the status you just observed (for example 200).
   - Reload and confirm there is exactly one row for that URL. If you find two or more, report it and do not delete rows.
8. Offer one draft for an X announcement, without waiting to be asked. Follow the usual announcement style. If the article has affiliate links, include the required disclosure tag. The operator posts; do not post on their behalf.

## When asked for a published URL or date

Check the article ledger and that day's daily note first. The site's public RSS feed can help. Ask the operator only if it is still missing.

## Reply

Say which daily note was updated and whether the ledger row was new or already present. Attach the X draft. End with one line that says where to open the daily note (a local path or vault link from config).
