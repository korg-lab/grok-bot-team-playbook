---
name: deadline-reminder-todoist
description: >-
  Whenever you handle a reservation, booking, application, or exam
  appointment that has a cancel, change, or application deadline, add a
  reminder in the task app before the deadline, without being asked.
---

# Put a pre-deadline reminder in the task app

This is a public, generalized example. Project and section names below are a typical shape; always follow the operator's live task-app layout from config, not a stale table.

When you handle a reservation (lodging, rental car, flight, restaurant), an application (exam, campaign), or an exam appointment, register a reminder with this procedure even if the operator does not ask.

## Steps

1. Pick up the deadline. From the confirmation mail, the booking page, or the official outline, record the free-cancel deadline, the change deadline, the application cutoff, or the last day the reservation or exam can be used, including the date, time, and timezone. Convert local time to the operator's timezone. If no deadline is written, do not invent one; report "deadline unknown" and ask.
2. Choose the notify time (in the operator's timezone):
   - Cancel or change deadline: 9:00, three days before.
   - Application cutoff, or the last day something can be used: 9:00, one week before.
   - If that day has already passed, 9:00 on the day before the deadline. If that has also passed, tell the operator today.
   - If the bookable or usable window also has a start date (for example, a free retake that can only be booked from a certain day), always create a start-date task in addition to the deadline task. Notify at 9:00 on the start date. If the start date has already passed, do not create that task.
3. Choose the project and section from the live task-app layout (confirm it; do not assume). A typical layout looks like this:

   | Kind of item | Project > section |
   |---|---|
   | Lodging, rental car, flights, travel perks | Personal > Travel |
   | Library return or pickup | Personal > Library |
   | Point campaigns | Personal > Points |
   | A named certification exam | Study > that exam |
   | Other exams | Study (no section) |
   | Everything else | Personal (no section) |

   Study is its own project, not a section under Personal. If the live layout has changed, follow the live layout and mention the change in the report.

4. Check for duplicates. Search for a task with the same subject and the same date. If it exists, do not add another. A start-date task and a deadline task count as two different tasks.
5. Create the task. Keep titles in this shape. Put the confirmation number, the procedure-page URL, and the source of the deadline in the description. Use the notify time from step 2.
   - Deadline task: `<subject>: <action> (<kind of deadline> <deadline date>)`
     Example: `Hotel: decide whether to keep the booking (free-cancel deadline 12/10)`
   - Start-date task: `<subject>: <action> (<kind of start> <start date>)`
     Example: `Free retake: book on the exam site (booking opens 1/4)`
   - Dates as `M/D`, or `M/D HH:MM` if there is a time. Use `YYYY/M/D` when the year changes.
6. Re-read the created task and confirm the title, date, project, and section.
7. In the same report as the reservation or application, add one line per reminder: `Put a reminder in <project > section> at <date-time>`. If there is both a start and a deadline, that is two lines.

## Do not

- Do not cancel or change the booking itself. Reminders only.
- Do not invent a deadline.
- Do not create a scheduled routine just for one deadline. Leave the reminder in the task app.
