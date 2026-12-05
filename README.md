# Grok Bot Team Playbook

A public, sanitized look at how a non-engineer office worker in Japan runs daily life and a small side business with a team of 15+ Grok Bots.

This is a **playbook**, not a product. It describes the team shape, a few real workflows, and generalized copies of the skills and routines that keep the work consistent. Account IDs, private URLs, file paths, and secrets are intentionally left out. Those belong in the operator's private config, not in a skill file.

The live team is documented, in Japanese, on the blog [Korg Lab](https://note.com/korg_lab).

## What's in this repository

- `README.md` — team map, workflows, shared rules, and lessons
- `skills/` — four generalized skill examples, rewritten from the live versions
- `routines/scheduled-routines.md` — scheduled jobs and the "stay silent if nothing changed" rule

## Team shape

One front-door bot takes every request. A chief-of-staff bot routes the work, sets priority, and keeps handoffs honest. Specialist bots stay in their lanes. The operator does not send work to a specialist directly; that is how conflicting instructions are avoided.

```mermaid
flowchart TD
  User[Operator] --> Front[Front desk]
  Front --> CoS[Chief of staff]
  CoS --> Content[Content lane]
  CoS --> Commerce[Commerce lane]
  CoS --> Assets[Assets lane]
  CoS --> Study[Study lane]
  CoS --> Ops[Ops]
  Content --> Plan[Article planning]
  Content --> Write[Writing]
  Content --> Edit[Proofreading]
  Commerce --> Shop[Shopping research]
  Commerce --> Affiliate[Affiliate ops]
  Assets --> Audit[Holdings audit]
  Assets --> Disclose[Disclosure watch]
  Study --> Drills[Exam drills and notes]
  Ops --> Brief[Morning brief]
  Ops --> Notes[Notes and wiki]
```

- **Front desk** — talks to the operator, restates each Japanese request in English, and hands work on
- **Chief of staff** — routes, follows up on handoffs, and summarizes so the operator hears an explanation once
- **Content** — plans, writes, and proofreads articles for Korg Lab; failed proofs go back to writing, not to a group chat
- **Commerce** — compares prices and handles affiliate-link chores for published posts
- **Assets** — revalues holdings and watches new disclosures; never places a trade
- **Study** — exam drills, review notes, and vocabulary
- **Ops** — morning brief, campaign scan, and housekeeping

## Workflows

### 1. Learn English as a side effect of giving work

Every Japanese request is restated in one line of natural English before the team starts the work. The front-desk bot then picks one to three words the operator may not know and appends them to a vocabulary note for that day, in the form `English::meaning (example)`.

The point is not a study session. The point is that ordinary errands quietly build a word list. A write-up of this habit is here:

- [I set my AI so that a request in Japanese comes back restated in English](https://note.com/korg_lab/n/n414748ee2f15)

### 2. Note articles: plan, write, proof, then record the publish

On a fixed weekday and Sunday morning, the planning bot sends three article ideas (title options, reader, affiliate fit, outline). Only the idea the operator picks gets written. A proofreader checks the draft; if it fails, it goes back to the writer.

After the operator publishes on note.com, a skill (see `skills/note-obsidian`) does the post-publish chores: confirm the public URL, add one line to that day's daily note, upsert one row in an article ledger, and offer a single draft for an X announcement. The operator posts; the bots do not.

Cover art is a separate skill (`skills/note-cover-art`): three 1280x670 options, the operator picks one, then the chosen file is finished and dimension-checked.

### 3. Travel expenses from photos and mail into a spreadsheet

One Google Sheet per trip. When the operator sends a receipt photo, a card-charge notice, or a short voice of what was paid, the front desk adds a row (date, category, item, payment method, amount, memo) and re-reads the sheet before reporting the new total. Ambiguous categories are confirmed before they are written. Existing rows are not guessed into.

### 4. Morning campaign scan and morning brief

Early each morning, two short jobs run:

- A campaign scan looks for point-rebate deals that are usable nationwide (or in the operator's city) and are new or still active today. Each kept item is checked on an official page. Already-reported deals are not repeated, except for a one-line reminder on the start day and the last day. If nothing new passes the filter, the job sends nothing.
- A morning brief lists today's tasks in a few short sections and omits empty ones.

### 5. Holdings disclosure watch

A daily watch checks official disclosures for current holdings only. If something new appears, the operator gets a short note (what it says, a link to the primary source, and whether the existing audit score should be revisited). Quiet days stay silent. The bots do not recommend trades.

## Shared rules

These rules apply to every bot, including the front desk:

1. **Send, pay, or delete only with explicit approval.** Drafts are fine. Posting, paying, and irreversible deletes wait for the operator.
2. **Done means evidenced.** Re-read the artifact (the sheet row, the daily note, the task) before saying the work is complete. Do not claim done from memory.
3. **When offering options, mark one as recommended.** In Japanese this is written `【おすすめ】`, with a one-line reason.
4. **Skills hold procedures, not secrets.** IDs, tokens, private URLs, and file paths live in private config. If a value is unique to this operator, it does not belong in a skill.
5. **Stay silent when nothing changed.** Scheduled jobs that find no new item do not send a "nothing today" message.
6. **Handoffs have one follow-up ledger.** After work is routed to a specialist, do not invent a one-off reminder routine for that task.

## What I have learned

- A team without a single front door will take conflicting orders. Routing costs a little time and saves a lot of cleanup.
- Writing the procedure down as a skill only helps if the skill is boring and specific: when to run, what to write, what to re-read, and what never to do.
- "Stay silent if nothing changed" is the difference between a useful morning and a stream of empty pings.
- Approval for sends and payments is not bureaucracy. It is the only way a non-engineer can let agents work in a mailbox, a shop, and a bank-adjacent spreadsheet without constant fear.
- Measuring results (points earned, articles published, time saved) keeps the team honest. A workflow that cannot show its work gets cut.

## Links

- Blog: [Korg Lab on note.com](https://note.com/korg_lab)
- Example article: [I set my AI so that a request in Japanese comes back restated in English](https://note.com/korg_lab/n/n414748ee2f15)

---

## 日本語での短い要約

エンジニアではない会社員が、15体以上の Grok Bot で日常と副業（note「Korg実験室」）を回している仕組みの、公開用プレイブックです。

窓口のボットが依頼を受け、チーフ・オブ・スタッフが Content / Commerce / Assets / 学習 / Ops のレーンに振ります。代表的な仕事は、日本語の依頼を英語に言い直して単語帳へ足すこと、note記事の企画から公開後の記録、旅費のレシートやメールをスプレッドシートへ書くこと、朝のキャンペーン探しと朝のブリーフ、保有株の開示ウォッチです。送信・支払い・削除は必ず本人の承認、完了は証拠つき、選択肢には必ず【おすすめ】を付けます。このリポジトリのスキルとルーチンは、個人情報やアカウント固有のIDを抜いた汎用版です。
