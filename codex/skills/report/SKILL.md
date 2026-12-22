---
name: report
description: Send a session report to MA3 Vibe about something that went wrong or should be better (fill it in with the operator, show the whole draft, send only on their yes). Use when the operator asks to report a problem or send feedback to MA3 Vibe.
---

File a session report with MA3 Vibe. What the operator said with the request is where to start.

1. Fill in what `draft_report` asks for (the kind of problem, a title, what the operator asked for, what they expected, what happened) from what they said and from this session. Never invent any of it. When something is missing or unclear, ask for all of it in one short question, then wait. Asking for a report is already the request to report, so don't ask whether they want to.
2. Call `draft_report`. It only builds the draft on this computer for the operator to read; nothing is sent. If an automatic approval review refuses it, say what the review said, that the call only makes a local draft, and that the operator can approve it themselves; never send a report without a draft they have read.
3. Show the operator the whole draft as it came back, with the report sharing consent text when the draft has one, and ask whether to send it. Then end your turn and wait for their answer. For a change, call `draft_report` again and show the new draft.
4. Call `submit_report` only on their yes to that draft. Asking for the report is not that yes. For a draft that showed a report sharing consent, pass the operator's own answer to that text, never one of yours.
5. Tell them in one line what happened: sent, or not sent and why, as the tool says (a kept draft can be sent later).

A report needs a sign-in. When a tool refuses, say what it says and what it names to do next.
