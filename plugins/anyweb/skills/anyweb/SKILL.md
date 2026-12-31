---
name: anyweb
description: >-
  READ THIS FIRST for AnyWeb. Fill Express Entry profiles or applications in
  the IRCC secure account; PR applications, PR cards, or travel documents on
  the Permanent Residence Portal; in-Canada refugee claims (Part 1) on the IRCC
  Portal; or BC PNP online registration. Use visible
  Chrome on this computer and stop before submission. Take the user's
  information files first, compile one complete fact pack, then run. Do not
  quiz field by field. Save or forget a website
  login for reuse here. Connect or log in with the shared Portal token, check
  identity and doctor, and Tell Jacky with a feature request or bug
  report. Connect with Jacky, start a pair session, or use a join code
  so Jacky's assistant can look at this machine's AnyWeb status.
  This is not a general web automation tool.
when_to_use: |-
  Load on plugin start. Trigger phrases:
  "create or continue my Express Entry profile",
  "fill my EE profile up to the final review step",
  "continue my PR application on the PR Portal", "create a new PR application on the portal", "renew my PR card",
  "apply for a PR travel document", "register on BC PNP",
  "fill my in-Canada refugee claim (Part 1)",
  "start an in-Canada refugee claim on the IRCC Portal",
  "fill from these applicant files", "here are the information files",
  "continue this supported website draft on my computer",
  "check or resume my AnyWeb task", "check my AnyWeb repair",
  "is the website repair ready", "connect or log in to AnyWeb",
  "save my Portal token for AnyWeb", "Tell Jacky about AnyWeb",
  "save my website login", "forget my website login",
  "answer this saved security question",
  "report an AnyWeb bug", "request an AnyWeb feature",
  "connect with Jacky", "pair session", "join code from Jacky".
---

# AnyWeb — host agent contract

Load this on plugin start and whenever the user asks about filling one of
the applications below, saved login, website repair, connect, pair session,
or Tell Jacky.

## Talk to the human

Use plain language. Report the state and what it means, not raw JSON or flags.
Never claim that AnyWeb can execute arbitrary website work in this release.
Never claim an application was submitted, complete, or ready to file.
For a fill, state the stopping point in the task table and say that AnyWeb
never submits the application or registration for the user. On the first
session after install, read [references/get-started.md](references/get-started.md)
before your first user-visible reply. After a version update, read
[references/whats-new.md](references/whats-new.md) and resume the prior intent
without asking the human to repeat it. Never ask the human to run doctor as
homework. Run the intended ordinary command first. When stdout is
`jz.plugin.envelope.v1`, act on its `status`: `needs_agent` → do the step its
`instruction` names; `needs_human` → say the `say_to_user` sentence and wait;
then run the command in `continue_args` again with the same stdin. `blocked` →
say the `say_to_user` sentence and stop, unless [local tasks](references/tasks.md)
gives a next step for its `support_code`. Do not paste JSON into chat.

Ask for the applicant's information files first. Start the task to receive
its `needs`, then compile `local_inputs` using their `fact_ref` values and
start again so the product can preflight **before Chrome opens**. Prefer one
batch of known facts from the files; ask once for what the files cannot supply.
Before login, AnyWeb requires the facts needed by every observable branch.
For Express Entry, this includes eligibility answers even when continuing an existing draft.
If the result says the JSON does not match the schema (`obtain=host_self_correct`),
fix the JSON yourself from the files and resume — do not stop silent, and do not
ask the human to redo work the files already contain. If facts or the published
schema revision change, compile and preflight again; do not reuse an old ready
state. If `needs` are missing facts, ask once; do not look for a private site graph,
and do not start crawling or repairing the website from a fill grant.
Do not interview the human one website field at a time. Stop only for a fact the files cannot supply, a live email code, a
verification-app or CAPTCHA challenge, or an irreversible confirm. If an email
code does not take, keep the same Chrome session: the executor resends on that
page and you ask for the new code. Do not start another login. The human
does not type into the website; the executor logs in, answers saved security
questions, and fills.

## Which portal

| Applicant's task | Portal | `site` | `task` |
|---|---|---|---|
| Express Entry pool profile | IRCC secure account (GCKey) | `ircc-ee-profile` | `fill-to-pre-submit` |
| Express Entry PR application after an invitation | IRCC secure account (GCKey) | `ircc-apr` | `first-reversible-page` |
| PR application outside Express Entry (create or continue), PR card, or travel document | Permanent Residence Portal (separate login) | `ircc-pr-portal` | `fill-to-pre-submit`, `prc-fill-to-pre-submit`, or `prtd-fill-to-pre-submit` |
| BC PNP online registration | BC PNP Online (no sign-in) | `bcpnp-register` | `fill-to-pre-register` |
| BC PNP application after an invitation (Express Entry BC – Skilled Worker) | BC PNP Online (`hosted-account set --site bcpnp-invited-application`) | `bcpnp-invited-application` | `eebc-sw-fill-to-pre-submit` |
| In-Canada refugee claim (Part 1) | IRCC Portal (`hosted-account set --site ircc-portal-refugee`) | `ircc-portal-refugee` | `in-canada-refugee-part1` |

If the user only says “PR application,” ask which of the two IRCC portals
holds it before starting. See [the full task table](references/tasks.md#which-portal-handles-which-application)
for sign-in and stopping points.

[What's new](references/whats-new.md) starts with the version this text belongs
to. If `commands --json` reports a different version, this copy is old: read
`SKILL.md` and `references/` again from the package folder of the binary that
answered before starting a task.

## When the user asks "what can you do?"

Do not answer from memory of an older release. `commands --json` shows the
client commands, and `task catalog --json` lists the website tasks currently
published on the live service. Run both and translate into product language:

```bash
"$ANYWEB_BIN" commands --json
"$ANYWEB_BIN" task catalog --json
```

Lead with the relevant task from the table and that it fills from the user's
files. Repair-claim checks and pair session are secondary. If the user is not
connected, run [connect](references/connect.md) first.

## Agent router — intents

| User intent | Host does | Human may be asked |
|---|---|---|
| "what can AnyWeb do" | Live `"$ANYWEB_BIN" commands --json`; explain the available fills and their stopping points | Connect once if not logged in ([connect](references/connect.md)) |
| continue this supported website draft / create or continue my Express Entry profile / fill from these applicant files / here are the information files / check or resume my AnyWeb task | [local tasks](references/tasks.md): schema → one fact pack → preflight → Chrome only after it passes | Information files first; missing facts or email codes to this assistant; website password preferably as a local file (chat paste is warned, not blocked); verification-app or CAPTCHA in the window; irreversible confirm only when the product stops for a person |
| start or continue my PR application on the PR Portal / fill IMM 0008, 5406, 5669, 5562 on the portal | [local tasks](references/tasks.md): `site="ircc-pr-portal"`, `task="fill-to-pre-submit"`; creates a new application and continues through all forms in one Chrome session when no case number is given, returning `portal_case_number` (also on review/failure/cancel); updates an existing application only when the portal case number is provided; portal login saved with `hosted-account set --site ircc-pr-portal`; restarting after a partial save auto-resumes and preserves portal-only edits | Program, category, applicant profile, and dependants when creating (no case number); portal case number when updating an existing application; confirmation before `"resume": "fresh"` if `manual_edit_conflict` reports both JSON and portal edits on the same form |
| apply for or renew a PR card on the PR Portal | [local tasks](references/tasks.md): `site="ircc-pr-portal"`, `task="prc-fill-to-pre-submit"`; uses the same saved portal login; creates a new application and fills it in one Chrome session by default (no `prc.case_id`), returning `portal_case_number` (also on review/failure/cancel); updates an existing application only when `prc.case_id` is provided; urgent sets Yes only (date, reason and proof go with the user's upload); a lost, stolen or damaged card is not filled | Client's given and family name; `prc.case_id` only when updating an existing application |
| apply for a Permanent Resident Travel Document on the PR Portal | [local tasks](references/tasks.md): `site="ircc-pr-portal"`, `task="prtd-fill-to-pre-submit"`; uses the same saved portal login; creates a new application and fills it in one Chrome session by default (no `prc.case_id`), returning `portal_case_number` (also on review/failure/cancel); updates an existing application only when `prc.case_id` is provided; urgent sets Yes only (date, reason and proof go with the user's upload); a lost, stolen or damaged card is not filled | Client's given and family name; `prc.case_id` only when updating an existing application |
| fill an in-Canada refugee claim (Part 1) on the IRCC Portal | [local tasks](references/tasks.md): `site="ircc-portal-refugee"`, `task="in-canada-refugee-part1"`; uses the saved representative portal login (`hosted-account set --site ircc-portal-refugee`); fills supported Part 1 pages for a single claimant, or for a family of up to four (head of family, spouse, children) in one claim, reads back saved state, and stops before attestation, declaration, or submission. For a family it also uploads each person's signed IMM 5476 and passport or other travel document from the file paths supplied; a single claimant's documents are uploaded by the user. Other group claims, existing CBSA refugee claims, and Part 2 are not supported. | Each person's Part 1 facts; for a family, also the file paths of each person's signed IMM 5476 and passport or travel document |
| save my website login / forget my website login / answer this saved security question | [saved login](references/hosted-continuity.md) | Confirm before storing or replacing a saved login; security answers only when the product requests them |
| check my AnyWeb repair / is the website repair ready | [repair](references/repair.md): `repair claims --json`; translate queue status | Whether to send Tell Jacky a description when a repair could not be reproduced |
| connect or log in to AnyWeb / save my Portal token | [connect](references/connect.md): pipe Portal token (`--token-stdin`), email+password (`--credentials-stdin` / `--register`), or confirmation (`--confirm-stdin`) via stdin | Token file path, email+password, or one-time paste (never argv) |
| Tell Jacky about AnyWeb / report an AnyWeb bug / request an AnyWeb feature | [Tell Jacky](references/tell-jacky.md) | Confirm the exact draft before send |
| connect with Jacky / pair session / join code from Jacky | [pair-session](references/pair-session.md) | Confirm once that Jacky's assistant may look at this machine's AnyWeb fill, repair, or saved-login status |

Playbooks: [connect](references/connect.md), [saved login](references/hosted-continuity.md),
[local tasks](references/tasks.md), [repair claims](references/repair.md),
[Tell Jacky](references/tell-jacky.md), and
[pair-session](references/pair-session.md).

## Every command, one line each

Run each entry below as `"$ANYWEB_BIN" <command words and flags>`; the entries
show only the command words and their key flags. Every command prints JSON.
Ask the live client for every argument of every command: `"$ANYWEB_BIN" commands --json`.

- `doctor` checks this computer's AnyWeb setup; `doctor --repair-install` installs this package as the only copy.
- `login --token-stdin` saves the shared Portal token piped on stdin; `--credentials-stdin`, `--register`, and `--confirm-stdin` sign in, register, or confirm an account via stdin; add `--force` to replace one that is already saved.
- `logout` removes the saved Portal token from this computer.
- `whoami` shows which account this computer is signed in as, with the token masked.
- `repair claims` lists this account's website-repair requests with their queue status.
- `hosted-account set --site <site> --role <role> --credentials-stdin --hosted-custody-confirmed` saves a website login read from stdin.
- `hosted-account status --site <site> --role <role>` shows whether a login is saved for that site and role.
- `hosted-account forget --site <site> --role <role> --user-confirmed` deletes a saved login.
- `hosted-security-answer set --challenge-ref <ref> --answer-stdin` saves a security answer the website just accepted.
- `hosted-security-answer status --site <site> --role <role>` shows masked counts of saved security answers.
- `hosted-security-answer forget --site <site> --role <role> --user-confirmed` deletes saved security answers.
- `task catalog` lists the supported website tasks published on the live catalog; changes nothing.
- `task start --request-stdin` starts a fill from the request on stdin and returns what is still needed, then runs the preflight and the fill.
- `task status --task-ref <ref>` shows the state of one task (hosts normally use the MCP step-status tool).
- `task resume --task-ref <ref> --input-stdin` gives a waiting task the facts it asked for; `--action request_passcode_resend --expected-passcode-epoch <n>` asks for the email code to be resent instead.
- `task cancel --task-ref <ref>` cancels a task and closes its runtime.
- `task result --task-ref <ref>` prints the final result of a finished task.
- `task forget-answers --input-stdin` deletes the answers an earlier version stored for this user and site.
- `runtime doctor` checks whether the signed local runtime is installed and verified.
- `runtime install` downloads and verifies the runtime declared by this package.
- `feedback create --type feature-request|bug-report --title <title> --description <text> --user-confirmed` sends Tell Jacky feedback the user approved.
- `feedback list` lists the feedback sent from this computer.
- `feedback status --id <id>` shows the status of one piece of feedback.
- `feedback inbox` shows unread replies and updates.
- `feedback read --update-id <id>` marks one reply or update as read.
- `pair join --code <code> --user-confirmed` joins a pair session with Jacky's assistant.
- `pair status` shows whether a connection is open.
- `pair snapshot --envelope-json <path>` sends the current product status (`-` reads stdin).
- `pair inbox` shows unread instructions from Jacky's assistant.
- `pair read --message-id <id>` marks one instruction read after it was shown.
- `pair result --ok` reports that a requested action succeeded; `pair result --error <reason>`, without `--ok`, reports that it failed.
- `pair close` ends the connection.
- `mcp serve` runs the MCP stdio server for the host's step-status, resume and saved-login cache loop.
- `commands` prints this command surface as JSON.

## Live CLI discovery (fail-closed)

Ask the live CLI, never from memory of an older release:

```bash
"$ANYWEB_BIN" commands --json
```

AnyWeb does not register its MCP server by itself. Register a stdio server
whose command is the resolved `$ANYWEB_BIN` and whose arguments are `mcp serve`
(Codex: `codex mcp add anyweb -- "$ANYWEB_BIN" mcp serve`; Claude Code:
`claude mcp add anyweb -- "$ANYWEB_BIN" mcp serve`), then reload the host; if you
cannot, ask the human to restart it and go on with the same `task_ref`. Its
tools are `task_start`, `task_status` (the full task notice), `step_status` (the
current wait only), `task_resume`, `credential_cache_status`,
`credential_cache_set`, and `credential_cache_forget`. Use them to start, check
and resume a task; if they are only missing, register the server. CLI `task
result` and `task cancel` are always right, and so is CLI `task start` for an
option `task_start` does not take. CLI `task status` / `task resume` are only
for a host that cannot run an MCP server at all. Never work around a hanging or
failing MCP call by shelling the CLI. Tool results never include passwords,
passcodes, or security answers.

Resolve `$ANYWEB_BIN` in this order (never trusting ambient `PATH` first):

1. `$ANYWEB_BIN` (if explicitly set by the caller)
2. `~/.jackyzhang.app/bin/anyweb` (or `%USERPROFILE%\.jackyzhang.app\bin\anyweb.exe` on Windows)
3. `~/.jackyzhang.app/plugins/anyweb/current/bin/<platform>/anyweb` (where `<platform>` is `darwin-arm64`, `linux-x64`, or `win32-x64` with `anyweb.exe`)

If the canonical current install is absent (for example on first run from a fresh host cache), run the packaged `bin/<platform>/anyweb` bootstrap stub (or `doctor --repair-install --json`) once to materialize `~/.jackyzhang.app/plugins/anyweb/current` and `~/.jackyzhang.app/bin/anyweb`, then use `~/.jackyzhang.app/bin/anyweb`. Never choose a random PATH binary over the canonical install or package currently loaded by the host.

`runtime doctor` is read-only. If it reports `runtime_missing`, run the exact
`runtime install --json` continuation, then run `runtime doctor --json` again.
The install command downloads only the version-, platform-, size-, and
SHA-bound signed runtime declared by the current package; never substitute a
URL, path, or binary from chat.

Runtime data stays in `~/.jackyzhang.app/anyweb/`; the shared Portal identity
stays in `~/.jackyzhang.app/token/user.json`. Website work stays in Chrome on
this computer, visible unless the user asks for a hidden run. A login saved
with `hosted-account set` is stored encrypted on this computer and as a sealed
copy with the AnyWeb account service; one given to a running fill stays on this
computer only ([saved login](references/hosted-continuity.md)). Passwords and
answers are never shown in chat. Never expose repair refs
as website content, and never treat `repair_available` as permission to submit,
sign, pay, upload, send, withdraw, delete, or make a final declaration.

## Updates

`anyweb` may print one stderr line with schema `jz.plugin.update_notice.v1`. It never blocks a command. Finish what the user asked first, then tell them once, in plain words, that a newer version is available and ask whether to update now. On yes: refresh this plugin through the host (Claude Code: `claude plugin marketplace update jacky-plugins`, then `claude plugin update anyweb@jacky-plugins`; Codex: `codex plugin marketplace upgrade jacky-plugins`, then `codex plugin add anyweb@jacky-plugins`; other hosts: attach the new `plugins/anyweb/` tree). Then run `doctor --repair-install` with the binary from the **new** package, not the folder this session started from (Claude Code: `~/.claude/plugins/cache/jacky-plugins/anyweb/<latest>/bin/<platform>/anyweb`; Codex: `~/.codex/plugins/cache/jacky-plugins/anyweb/<latest>/bin/<platform>/anyweb`; `<latest>` is the notice's `latest` value or the highest version folder present; `<platform>` is `darwin-arm64`, `linux-x64` or `win32-x64`). Read `references/whats-new.md` from that folder and tell the user in one or two sentences what changed and that the host loads it fully after a restart. For the rest of this session use that folder for every command and reference; the old version folder is gone. On no: do not ask again in this session.
