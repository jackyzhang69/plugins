## Shared platform token (host agent — mandatory)

- Canonical durable user credential: `~/.jackyzhang.app/token/user.json` (`jz_` only).
- **One connect for the whole platform.** If this file already exists from any other official plugin, do **not** ask the human to log in again.
- On load, if `user.json` is missing but a legacy on-disk `jz_` exists (`token/user.json`, product-local config token fields), **migrate immediately** by running this product's CLI `whoami`/`doctor`/any authenticated command (load-time migrate is built in). User must feel no re-paste.
- Only when no migratable `jz_` exists: complete connect once using the token-delivery rules below. After that, every registered plugin reuses the same slot.
- Never print or log the raw token. Prefer masked doctor/whoami output.
- Do not create product-local durable token files.

## Credential delivery to the host agent (connect)

The host agent performs connect **for** the human. **Never** tell the human to open a terminal and run login commands themselves, and **never** tell them to go to the website first just to create a token.

Accept input in this order:

1. **Local `.txt` file with email and password (recommended).** Ask the human to put their Portal email on line 1 and password on line 2 of a local `.txt` file (e.g. `~/Desktop/credentials.txt`), then share the path:
   - Pipe it to the CLI on stdin: `login --credentials-stdin < "$CRED_FILE"`.
   - Remind the user to delete that temporary `.txt` file after connecting (**never** delete user files automatically).
   - Do **not** put passwords or tokens on argv, in chat echo, in logs, or in screenshots.
   - Confirm success with masked doctor/whoami only.

2. **New Portal account (`--register --credentials-stdin`).** If the human does not have a Portal account yet, pipe the two-line email/password `.txt` file (or stdin lines) to `login --register --credentials-stdin`. If `email_confirmation_required` is returned, ask the user for the confirmation link from their email, redeem it with `login --confirm-stdin`, then finish with `login --credentials-stdin`.

3. **Portal `jz_` token (`--token-stdin`).** If the human already has a Portal `jz_` token (file path preferred), pipe it via stdin to `login --token-stdin`.

4. **Direct plaintext credentials or token in chat (allowed, never refused).** If the human pastes email+password or a raw `jz_…` token into the conversation:
   - **Warn once** in plain language that a local `.txt` file is safer next time so secrets are not retained in chat history; **never** refuse.
   - Proceed immediately: feed that value to `login --credentials-stdin` (or `--register` / `--token-stdin`) via a non-echoing agent-side pipe (temp file mode 0600 deleted after use is OK; never `echo` secrets in a way that lands in shell history if avoidable).
   - Never echo the password or raw token back in the reply.

Hard rules:

- `--token <value>` and `--password <value>` / argv secrets remain **forbidden** for the CLI.
- Agent may read a user-supplied path and stdin-feed the CLI; that is the supported file path.
- After any successful connect, other plugins must not re-prompt when `user.json` is present.


# FormBro webforms — LOCAL MODE

Resolve the bundled CLI via `the formbro router/SKILL.md` §B before running any command. The examples below use `<formbro>` as shorthand for that resolved binary.

**`--debug-events` sensitivity warning**: events may include in-flight portal field values + IRCC session ids. Portal password values are masked (`***`) in events, console lines and error text, but every other field value is still PII-equivalent. Treat output as PII-equivalent.

**Daemon socket security**: `~/.formbro/runtime/formbro-worker-<user>.sock` mode 0600; only the owning user can connect. No cross-user attach surface.

## ⚠ THIS RUNS ON THE USER'S MACHINE

- `webform start*` spawns Playwright + Chromium **locally**. The browser opens on the user's screen, not in the cloud.
- The fill stops at "Ready to submit". **The CLI never clicks final submit** — the user does.
- If the agent is running on a different machine than the user's desktop (e.g. remote SSH), tell the user this and ask them to invoke from their own desktop.

## Why the first call is slow — DO NOT assume stuck

The first `webform runtime-check` (or first `start*`) on a fresh machine / fresh plugin version takes **20–60 seconds**. This is expected, not a bug. It does two one-time things:

1. **Unpacks the bundled Chromium** into `~/.formbro/runtime/chromium-<rev>/` (one tarball per plugin version).
2. **Starts the long-lived `webform-worker` daemon** — listens on `~/.formbro/runtime/formbro-worker-<user>.sock`.

Subsequent calls reuse the cached Chromium + warm daemon; they respond in ≤2 s.

**Progress signal during slow startup**: the worker emits a log line every ~5 s while initialising. If your harness can tail the daemon log, you'll see steady output.

**What "actually stuck" looks like**:
- No log line for **≥90 s**, AND
- `~/.formbro/runtime/formbro-worker-*.sock` is missing, AND
- `formbro webform daemon status` errors / hangs.

If all three are true, suspect a real bug — run `formbro webform daemon restart`, then re-try. If still stuck, capture `formbro doctor --json` and ask the user to file an issue.

Under 90 s with no socket, just **wait** — it's the one-time unpack.

## Timing — a full fill is slow, do NOT kill it

- A full PR fill takes **~5–10 minutes** (observed ~6.5 min headless). Other programs vary but are in the same range.
- The per-action timeout is **120 s**: a missing button or an unopenable portal case fails within ~2 min with a clear message, not after a long stall.
- The CLI blocks for up to **30 minutes** waiting for the worker. Agent harnesses must set a command timeout above that and must not kill the process early — killing it mid-fill is what can leave a created portal case unlinked (rule 6).

## Routing table (for non-happy-path intents)

| User intent | Command |
|---|---|
| "fill the webform for <person>" | `webform start --query <name> --program-key <key> --confirmed` |
| "fill the webform for application <id>" | `webform start --app-id <id> --program-key <key> --confirmed` |
| "update / overwrite existing PR portal case <case id>" | `webform start --app-id <id> --program-key <pr key> --case-id <6 or 7 digits> [--form 0008\|5406\|5669\|5562] --confirmed` — see **PR portal cases** |
| "create a brand-new PR portal application (another IRCC email)" | `webform start --app-id <id> --program-key <pr key> --new --confirmed` |
| "invite Job Bank candidates for posting <id>" | `webform jobbank-invite --job-post-id <id> --rcic-id <rcic_id> --minimum-stars 2|4 [--max-invites 3] --confirmed` — `<rcic_id>` comes from `formbro rcic list` (account-level RCIC profile id, NOT the CICC number / user id / email) |
| "is this case ready to fill?" | `validate by-id --entity-type <T> --entity-id <id>` AND `webform preflight --app-id <id> --program-key <key>` (see Sequencing rule 3). `webform start` without `--confirmed` is a static dry-run envelope: it makes NO backend call and validates nothing. |
| "can my machine even run webform fills?" | `webform runtime-check` |
| "what's the status of the last fill on case X" | `webform status` — but see **Status truth model** below |
| "resolve a name to an application id" | `applications resolve --query <name> --program-key <key>` (or just use `webform start --query` directly) |

## Status truth model — KNOWN LIMITATION (read this)

When a webform fill runs in **local mode**, the **authoritative final status** is one of:

1. **The local runner's own exit code + final JSON it printed to stdout.** Trust this first.
2. **What the IRCC portal page itself shows after the run** (e.g., "Ready to submit"). The user can confirm this in their browser.

`<formbro> webform status --app-id …` calls the **backend** and returns whatever was last persisted there. The backend may be:

- ahead (something posted progress mid-run that hasn't synced back),
- **behind** (the local runner finished but never reported back — common after a CLI kill, network hiccup, or backend hot-reload),
- stale from an earlier abandoned run.

**Do not treat `webform status` output as the ground truth in local mode.** When the user asks "is the webform fill done?", consult the local runner's last output OR ask the user to confirm what the browser shows. Only if neither is available, fall back to `webform status` — and label it "(backend-persisted, may be stale)".

This is a known limitation of the `cli-rs` thin client; documenting it, not silently working around it.

## Sequencing rules

1. **First time on a machine:** run `runtime-check`. If Chromium hasn't been fetched yet, the bundled worker downloads it (~336 MB once, into `~/.formbro/runtime/chromium-<rev>/`). Subsequent calls reuse the cache.
2. **For a normal fill:** call `webform start --query ...` or `webform start --app-id ...` directly after confirmation. `start` already performs resolve, validation, preflight, compute-actions, and only then opens the browser.
3. **Use standalone `preflight` only for inspection/debugging:** run it when the user asks "is this ready to fill?" or when a previous `start` returned a structured blocking error. **`preflight` alone confirms portal-fill mechanics only — it is NOT a substitute for `validate`** (see `the formbro router` Rule 6): a case can pass `preflight` and still fail `validate`'s data-model/business-rule checks. Before telling a user or agent a case is fully ready, run BOTH `validate` and `preflight`. Do NOT use `start` without `--confirmed` for this: it returns a static dry-run envelope and checks nothing. `start --confirmed` itself runs the backend compute-actions preflight (application + applicant + RCIC cascade) before opening the browser; do not add a mandatory extra `preflight` call in front of every `start`.
4. **Confirm before `start`:** `webform start` opens a browser, navigates to IRCC, and **types into a real portal session**. Confirm with the user once.
5. **Headless default depends on who's driving:**
   - **Interactive user, first fill of a new program** → `--headless false` (visible Chromium so the user can watch).
   - **Agent-driven / unattended / repeat fills** → `--headless true` (no browser window, no user observing). This is the safe default for AI agents that are running tasks without a human at the keyboard.
   - You may always override by asking the user. When in doubt for an unattended run, choose `--headless true` — completion semantics are identical, just no visible window.
6. A fill killed mid-run is not resumed inside the run, but the portal case id is usually not lost: a **desktop** run links the created case id live (a `portal_case` progress event, seconds after the portal application is created), and re-running the same `webform start` continues the linked case (all forms) without creating another application or sending another IRCC email. A **CLI** run that is killed mid-fill (or whose daemon crashes) can leave a created case unlinked: look up the case id in the IRCC portal or in the client's IRCC email, then re-run with `--case-id <id>`. Nothing is auto-created; only `--new` creates a second application. If a run died before the portal case existed, nothing is linked and the next run creates it (check the IRCC portal first). If a linked case no longer opens (deleted or submitted), the run fails fast with a `hint` — re-run with `--new` only if the user accepts another IRCC email.

## PR portal cases: continue the linked case, or create a new one

Same rule as FormBro Desktop's pre-fill dialog. PR programs `general`, `express-entry`, `caregiver`, `spouse-sponsorship`, `parent-sponsorship`, `renewal`:

- **First run** (no linked case) creates the portal application and links its case id to the FormBro application — also when that run fails after the portal case was created (the result then carries `case_id` and `case_linked`). IRCC emails the client once, at creation.
- **Later runs without `--case-id`** continue the linked case (all forms) and send **no** new IRCC email. The result carries `portal_case` (`mode` = `new` | `resume` | `update`, plus `case_id`).
- `--case-id <6 or 7 digits>` alone → continues that case and re-fills all forms.
- `--case-id <6 or 7 digits> --form <0008|5406|5669|5562>` → opens that existing portal case and re-fills ONLY that form, overwriting its current answers. Success JSON carries `updated_form` and `case_id`. (Not for `renewal`; TR and LMIA do not accept `--form`.)
- `--new` → forces a NEW portal application even when a case is linked (the client receives another IRCC email). It is the only way to create a second application, and cannot be combined with `--case-id` / `--form`. PR only.
- PR `renewal` follows the same linked-case rule: `--case-id` (or the linked case) resumes the renewal case; `--new` starts a fresh one.
- If the server cannot continue a case yet, `--case-id` without `--form` returns `portal_case_resume_unsupported` and fills nothing; use `--form`, or upgrade the backend.
- The Case ID is the 6- or 7-digit number in the portal URL `.../application/case/<id>`. Never guess it; ask the user.

## Bundled worker daemon (v1.3.0+)

As of plugin v1.3.0, the webform pipeline is **fully self-contained**:
- The `formbro` CLI auto-spawns a long-lived `webform-worker` daemon. The worker ships as a renamed **platform Node binary** plus a sibling `cli.js` (ESM, built via `bun build --target=node`) and a `package.json` marker; the daemon is spawned as `node cli.js daemon` (D1-a Node-runtime contract — not a Bun-compiled exe).
- Daemon listens on a per-user Unix socket / Windows named pipe (`~/.formbro/runtime/formbro-worker-<user>.sock`).
- BrowserContext is fresh per fill (no cookie leakage); Chromium binary stays warm; daemon idles out after 15 min.
- You do NOT need to install Node separately — the plugin bundles the platform Node binary alongside the worker's `cli.js`. Do not run `~/formbro/desktop` for this pipeline.

Daemon management (rarely needed; mostly debugging):

| Command | Use case |
|---|---|
| `formbro webform daemon status` | "Is the daemon running? Which Chromium rev?" |
| `formbro webform daemon stop` | Before uninstalling the plugin; force a clean reload |
| `formbro webform daemon restart` | After upgrading Chromium revision |
| `formbro webform daemon prune-chromium` | Reclaim disk space — deletes non-current Chromium revs |

The worker daemon binary is resolved in this order: `$FB_WORKER_BIN` (env override, for dev) → sibling to `formbro` in the same `bin/<platform>/` directory (production). There is **no** other fallback path; references to a legacy `FORMBRO_WEBFORM_RUNNER` env var in old docs were removed — that variable was never implemented in v1.3.0+.

## Program coverage (which portals are wired)

| Program category | Portal driven | Supported `--program-key` values |
|---|---|---|
| TR | IRCC online (study / work / visitor) | `sp-out`, `sp-in`, `wp-out`, `wp-in`, `visa-out`, `visa-in`, `visitor-record` |
| PR | IRCC PR (general intake / EE / sponsorships) | `general`, `express-entry`, `spouse-sponsorship`, `parent-sponsorship`, `caregiver`, `renewal` |
| LMIA | Service Canada Job Bank + LMIA portals | `hws`, `lws`, `ee` |

LMIA webform fills still go through `webform start` with `--program-key hws|lws|ee`. Job Bank employer invites are now a separate local-worker path: `webform jobbank-invite`.

## Reference (full subcommand list)

```sh
<formbro> webform runtime-check                                      # local, no --app-id
<formbro> webform preflight  --app-id <id> --program-key <key>
<formbro> webform status     --app-id <id> --program-key <key>       # BACKEND-persisted; see truth model
<formbro> webform start      --app-id <id> --program-key <key> \
                             [--case-id <id> [--form 0008|5406|5669|5562] | --new] \
                             --confirmed \
                             [--headless false] \
                             [--print-pages true]                 # default true; see Page Record
<formbro> webform jobbank-invite --job-post-id <id> --rcic-id <rcic_id> \
                                 [--minimum-stars 2|4] \
                                 [--max-invites 3] \
                                 --confirmed \
                                 [--headless false]
```

### Page Record (`--print-pages`, default TRUE)

Every `webform start` captures each portal page as a PDF at the moment it is
left (fully filled), merges them in fill order into one record PDF, and deletes
the intermediate per-page files. The success JSON carries `record: { path,
pages, partial }`; on a failed fill the same object rides on the error payload
(`error.data.record`) covering whatever was captured (`partial: true`).

- Records land in `~/.formbro/records/<PROGRAM>-<key>-<app_id>-<timestamp>.pdf`.
- Retention: 30 days, pruned when the worker starts and before each fill.
- Pass `--print-pages false` to disable (e.g. disk-constrained machines).
- Capture failures NEVER abort the fill — the record degrades, the fill proceeds.

`--rcic-id` / `case.rcic_id` value source: `formbro rcic list` returns the account's RCIC profiles; use the listed `id`. RCIC profiles are account-level (web: Settings → RCIC) — `persons create` cannot make them, and backend validation rejects anything that is not the profile id (no CICC number, portal UUID, user id, or email).

`webform start` uses the linked profile's saved credentials when the selected portal requires them. When another filler (for example AnyWeb) or the user needs to log in, get the profile's portal username/password from `formbro rcic list`. If credentials are missing, have the profile owner update them in FormBro → Settings → RCIC, then retry.

## What this skill does NOT do

- Does not click the final IRCC submit button. Ever.
- Does not run server-side. Browser runs on the **user's** machine.
- Does not modify the application's case data. Only reads from FormBro + types into the portal. For data mutations, use `references/write.md`.
- Does not provide a reliable "is the fill done" signal via `webform status` in local mode — see the truth model above.
