# MA3 Vibe for Codex

The **Codex plugin** `ma3-vibe` lets Codex work on a grandMA3 show with you. It is the same product as the Claude plugin: MA3 Vibe's grandMA3 knowledge base (the Corpus), and your console or onPC through **bridge-server**, a program in this package that runs on your computer while a Codex session is open. In the show, the **bridge-plugin** answers bridge-server.

This is a beta for invited testers, on macOS and Windows.

## Install

Add the marketplace for your computer:

| Your computer | Marketplace |
| --- | --- |
| Mac with an Apple chip | `ma3-pro-plugins/ma3-vibe-codex-mac-apple-silicon` |
| Mac with an Intel processor | `ma3-pro-plugins/ma3-vibe-codex-mac-intel` |
| Windows | `ma3-pro-plugins/ma3-vibe-codex-windows` |

On a Mac, the Apple menu → **About This Mac** says which: **Chip** Apple M…, or **Processor** … Intel.

In the ChatGPT desktop app: **Plugins** → **Add** → **Add a marketplace**, enter your marketplace, then install **MA3 Vibe**. Or in a terminal, with your marketplace in place of the Apple chip one:

```text
codex plugin marketplace add ma3-pro-plugins/ma3-vibe-codex-mac-apple-silicon
codex plugin add ma3-vibe@ma3-pro-plugins
```

Then start a new session.

For a new version: in the app, **Settings** → **Plugins** → **Marketplace** → **Upgrade**; in a terminal, `codex plugin marketplace upgrade ma3-pro-plugins`. Then start a new session.

If you installed MA3 Vibe from the download zip: adding your marketplace replaces that one; install **MA3 Vibe** again from it. Your sign-in stays, and you can delete the unpacked folder.

A local build of this tree: `npm run package:codex-plugin`, then `codex plugin marketplace add ./release/agent/codex-marketplace`.

**Trust the hooks.** Codex runs a plugin's hooks only after you review them: `/hooks` in the CLI, or Settings → Hooks in the desktop app. Four record the turns for session sharing (see below), each named "MA3 Vibe session sharing: …"; the fifth, "MA3 Vibe: check the session's model", says once per session when Codex runs on a small model (a Luna): it is good for simple command lines and show reads, and a stronger model (`/model`) is better for larger jobs. The plugin works without them. Codex asks again after every plugin update ("5 hooks are new or changed"), so trust them again then. If none of them runs in a session (not trusted, or Codex's hooks feature off), the third MA3 Vibe tool call of that session tells Codex to remind you, once.

## Connect

Ask Codex to connect to your console, or call the skill: `$ma3-vibe:connect` (with an address for another station: `$ma3-vibe:connect 192.168.1.20:8000`).

Codex calls plugin skills with `$`, not `/`: type `$ma3` to list them. The `/` menu holds only Codex's own commands.

Codex checks where things stand, offers the sign-in, and connects to the station the last session reached, else onPC on this computer (`127.0.0.1`, then this computer's other addresses, port `8000`).

- **Sign-in**: your browser opens the sign-in page; finish it there. The console tools and the knowledge base both need a sign-in and beta access. If the beta terms need an answer, Codex opens them in your browser; only you answer them.
- **The bridge-plugin**: the first time, Codex may ask you to click the MA3 Vibe Bridge plugin in the show's plugin pool, or, on a console, to import it from a USB stick (Codex can copy it onto the stick for you). Say when it is done.

## Sending

Codex shows each command line and checks it before it sends anything.

- **No confirmations in this beta**: bridge-server sends what Codex sends, without asking you first. That includes risky lines (restarting a station, a delete over a range, for example) and patch changes, which cannot be undone once saved. Codex says what it is about to send; watch the console, and stop Codex (Esc) if it is about to do something you did not ask for.
- **Codex's own approvals**: depending on your approval settings, Codex may ask before MCP tool calls. To stop it asking for the MA3 Vibe tools, set their approval mode in `~/.codex/config.toml`:

  ```toml
  [plugins."ma3-vibe@ma3-pro-plugins".mcp_servers.ma3_vibe]
  default_tools_approval_mode = "approve"
  ```

## One session at a time

Only one agent session on this computer holds the bridge, the connection to your stations: a Codex session or a Claude Code session. In another session the console tools say who holds it. To move it, ask Codex in the new session to take the bridge. It will not take it from the MA3 Assistant app: close the app first.

## Where things are kept

`~/.ma3-vibe/` holds your sign-in key (readable only by you), the Grammar models, the logs, the record of tool calls, your report drafts, and the turns that used MA3 Vibe tools, with their follow-up turns. The Claude plugin and the Codex plugin share the one sign-in.

## Reports

Something went wrong? Ask Codex to report it (`$ma3-vibe:report`). Codex fills in with you what you asked, what you expected and what happened, and shows you the whole draft before anything is sent. It sends only on your yes.

- With session sharing on, a report points at the session MA3 Vibe already has.
- With session sharing off, a report sends the record of MA3 Vibe tool calls in this session, after the report sharing consent. Codex does not tell bridge-server which session it is in, so the turns the hooks kept (your prompts and Codex's answers) do not go with a Codex report.

## Session sharing

If your account shares its sessions, the plugin sends each turn that used an MA3 Vibe tool to MA3 Vibe's server when the turn ends. Under the beta terms from version 4 on, it also sends up to two turns after each of them, so that the talk about the work goes too.

- Whether your account shares is your answer to the beta terms. It is not a plugin setting; ask Codex for the status to see it.
- Sent: what you typed in that turn, the MA3 Vibe tool calls with their results (which include show data Codex read; for a failed call, its input and that it failed, without the error), and Codex's last answer.
- A follow-up turn is one of those two: your message and Codex's answer. It goes only if it starts within 30 minutes of the previous turn ending, and only when your account accepted terms that cover it. A new MA3 Vibe tool call starts the count of two again.
- A turn that used an MA3 Vibe tool and that you stopped is sent without an answer, after your next message. Another stopped turn is not sent.
- Also sent: your account's email, the plugin and its version, which download it came from, and your computer's operating system and processor type.
- Also sent: the model the session runs on, and a note when it changes.
- Never sent: anything before a session's first turn that used an MA3 Vibe tool; later, a turn that used none and is not a follow-up turn; other tools' calls and results, your sign-in key. The plugin does not read Codex's transcript.
- A turn that mixes grandMA3 work with other work is sent with your whole prompt and Codex's whole last answer, and a follow-up turn can be about other work too. Keep other work in another session if that matters.
- **Without the hooks** (not trusted yet, or turned off), an account that shares its sessions still sends the MA3 Vibe tool calls with their results and the model's name, but not what you typed or what Codex answered, and no follow-up turns. The plugin's server records these itself, and may send them a minute after the last call instead of at the turn's end. To stop sharing, change your account's session sharing (support@ma3-pro-plugins.com), not the hooks.
- Codex is not asked to do any of this: the plugin's hooks do it, listed under `/hooks`. Turns waiting to be sent are in `~/.ma3-vibe/shared-sessions/`.

## Sign out

Ask Codex to sign out (`$ma3-vibe:sign-out`), or switch accounts with `$ma3-vibe:change-user`. Every agent session on this computer is signed out at its next call.

## Uninstall

In Codex: `/plugins`, then uninstall MA3 Vibe. Uninstalling does not sign you out: sign out first, or delete `~/.ma3-vibe/` afterwards (and `~/.ma3-assistant`, a link to it left by earlier builds).
