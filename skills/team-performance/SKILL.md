---
name: team-performance
description: "Compare the people on a Vitrina workspace's team with evidence: tasks received and closed, how they were closed and what stands behind each close, chats, calls, opportunities and bookings, activity, each next to the previous period and the team, with the records behind every flag opened before anything is said about a person. Read-only. Use when the user asks 'cómo va Ana frente a Beto', 'rendimiento de recepción', 'rendimiento de los vendedores', 'quién cierra más tareas', 'quién responde más rápido', 'está cerrando tareas sin hacerlas', or weighs a bonus, a warning or a dismissal and wants the facts."
---

# Team performance

What each person did, how it compares, and what the records say. Somebody's pay or job may depend on the answer: every statement about a person carries its number, its denominator and the records you opened. Read-only. Needs `analytics:read`; opening records also needs `tasks:read`, `conversations:read` and `leads:read`, and a role that sees the whole team's.

Without an MCP connection (an API key over REST), [`references/rest.md`](references/rest.md) gives the operations this skill names as REST calls. There `insights_team_get` is `insights_team_list` with `detail=full`, `tasks_get` is `task_get`, and `conversation_read` is `conversation_get` plus `conversation_messages_list`.

Two people with the same name, or a name you cannot place: ask which one before comparing.

## Step 1 — Read the report

`insights_team_get {window:"calendar_month", month:"YYYY-MM"}` for the period asked for; with none asked, the last complete month. Each member brings `previous`, their headline numbers of the period before; `team`, beside `members`, holds the whole team's. When the change matters beyond the headline numbers, call it again for the previous period. A month still running is compared with the whole month before: say so, or compare two complete months.

`definitions` holds the exact rule of each number. Quote it when a number is disputed. It and every label come in the workspace's language; `lang:"es"` or `"en"`, here and in Step 4, gives the other.

Done when: you have both periods for the people asked about, and the team's numbers.

## Step 2 — Compare rates, with the load beside them

One table, one row per person:

- **Load**: `tasks.received`, `conversations.owned`, `results.leads_received`, `activity.active_days`.
- **Work**: `tasks.evidence_rate`, `tasks.not_needed_rate`, `tasks.on_time_rate`, `conversations.median_first_response_seconds`, `contacts.calls.answer_rate`, `results.booking_rate`.
- **Pending now**: `tasks.overdue_now`, `conversations.waiting_now`.
- **Deleted**: `tasks.deleted`, tasks the person deleted instead of closing. They are in no other number and no flag marks them: when somebody deletes more than the others, open `tasks.deleted` in Step 4.
- The change from `previous` on each rate.

«Who closes the most» is answered with the count AND what was received: more closes from twice the tasks is not more performance. Compare people who do the same work; `tasks.by_type` shows whether they do. A `null` rate means there was nothing to measure, never zero. Leave a rate over fewer than 10 closes, or a median over fewer than 5 samples, out of any ranking and say why.

Done when: every person has the same columns and no raw count is compared without its load.

## Step 3 — Read the flags

`flags` marks figures worth opening. Each has the person's `value` and `team_value`, the same figure over the rest of the team without this person (`compared_with: "rest_of_team"`). Write it as «el resto del equipo», never as the team's average: it is not the figure in `team`. A flag is a question, not a finding. No flags is a result too: say it.

Done when: each flag is one line with both numbers, and the change from the period before where you have it (what is overdue or waiting is only known for now).

## Step 4 — Open the records behind each flag

`insights_team_records_list {user_id, metric, limit:100}` with the same `window` and `month` as the report. It lists the newest first (the longest overdue or waiting first); past 100, page with `offset`.

| Flag | `metric` |
|---|---|
| `high_not_needed` | `tasks.not_needed` |
| `closes_without_evidence` | `tasks.without_evidence` |
| `overdue_backlog` | `tasks.overdue_now` |
| `low_on_time` | `tasks.late` |
| `slow_first_response` | `conversations.no_human_reply` for the chats nobody answered; the slow replies themselves have no list |
| `chats_waiting` | `conversations.waiting_now` |
| none; many deleted tasks | `tasks.deleted` |

Read 5 to 10 of them, taken from the start, the middle and the end of the list: `conversation_read` for its chat, `tasks_get` for the task. For each one write what happened: done and recorded, done and not recorded, handled by the AI or a teammate, or nothing found. Do the same for a teammate with the same kind of work when the comparison is what matters.

Done when: each flag has 5 to 10 records read (or all of them, when fewer) and a count of what you found. If you could not open them, say the flag is unverified.

## Step 5 — Say what the numbers cannot see

State the ones that apply:

- A call from a personal phone, or a talk in person, only counts when somebody logged it.
- «Ya no hace falta» (`not_needed`) can be the right result: the AI, a teammate or the customer had already settled it.
- In many workspaces most messages are sent from the WhatsApp app on the phone. Those carry no author: they count for whoever has the chat assigned now, from the moment it was assigned to them. After a reassignment the earlier ones stop counting for the previous person, so `messages_sent`, `active_days` and the first and last action of a past period can change.
- `tasks.received` follows who is responsible for the task today: a reassigned task moves to the new person, in past periods too.
- A close has backing when anyone on the team wrote to the customer, not only the person who closed it: `tasks.evidence_rate` does not say who did the work.
- `results` follows who holds the opportunity today, not who booked the appointment.
- Chats reassigned later count for whoever has them now.
- Days off, part-time hours and shifts are not in Vitrina; `active_days` is days with something recorded, not days worked.
- Small samples move a lot with two or three records.

Done when: each conclusion has the caveat that could overturn it, or none applies.

## Step 6 — Write it

In the workspace's language, in this order: the answer in one sentence; the table; per person, what stands out with its numbers and the records read (ids); the caveats; what to ask or check with the person before deciding.

**A bonus**: say which numbers support it, against the rule the business uses. If there is no rule, say so and offer the rates that compare fairly.

**A warning or a dismissal**: never recommend it, nor advise against it. Give the evidence for and against, what is missing (schedule, instructions they received, their own account), and leave the decision to the person asking. Never guess at intent: «closed 14 of 40 tasks with nothing recorded behind them», not «is faking tasks».

Done when: somebody who disagrees could check every sentence from the ids and numbers given.
