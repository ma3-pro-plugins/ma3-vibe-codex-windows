---
name: change-user
description: Sign MA3 Vibe in with another account in one step (signs the current account out, then opens the sign-in page). Use when the operator asks to change user, switch account, or sign in to MA3 Vibe as someone else.
---

Sign this computer in to MA3 Vibe with another account.

1. Call `status` and note the email this computer is signed in with, if any.
2. Tell the operator in one line: the sign-in page opens in their browser, and they should sign in there with the account they want (if the browser is signed in to the website with another account, sign out there first).
3. Call `sign_in` with `switch_account: true`. It signs the current account out, then opens the sign-in page in the computer's default browser and waits for it. Never open that page yourself, above all not in your app's built-in or in-app browser; to open it again, call `sign_in` with `reopen_browser: true`.
4. Call `status` and tell the operator in one line which email is signed in now (and the one before, from step 1), and whether the beta terms need their answer (if so, say it first, as the connect skill does).
