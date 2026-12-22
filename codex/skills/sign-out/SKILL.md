---
name: sign-out
description: Sign this computer out of MA3 Vibe (deletes the sign-in key here and removes it from the account on the website). Use when the operator asks to sign out of MA3 Vibe.
---

Sign this computer out of MA3 Vibe with the MA3 Vibe tools.

1. Call `sign_out`.
2. Tell the operator in one line which account was signed out (the email `sign_out` names), that every agent session on this computer is signed out, and what that leaves: the console tools and the grandMA3 knowledge base need a sign-in again. Connecting again (`$ma3-vibe:connect`) signs in; to sign in with another account right away, `$ma3-vibe:change-user`.
