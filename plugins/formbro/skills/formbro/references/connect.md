## Shared platform token (host agent — mandatory)

- Canonical durable user credential: `~/.jackyzhang.app/token/user.json` (`jz_` only; `credential_kind=user`, `slot=user`).
- **One Portal user token for the whole platform.** FormBro, AnyChat, AnyPDF, AnyWeb, EasyBooks, AnyDoc, and AnyImmi all use this same file. If it already exists from any official plugin, do **not** ask the human to log in again and do **not** say this product needs a different Portal token.
- **Consumption differs by product; the durable token does not.**
  - **Exchange mode** (`anychat`, `anypdf`, `anyweb`, EasyBooks/`eb`): CLI calls `POST /v1/token/exchange` with `aud=<product>` and uses a short-lived memory-only JWT on product routes. Raw `jz_` is not a product bearer.
  - **Introspect mode** (`formbro`): CLI/API sends raw `jz_`; FormBro backend calls accountd `POST /v1/api-tokens/introspect`. `aud=formbro` exchange is invalid (`unknown_audience`).
- Retired local prefixes (`fb_`, `ap_live_`, `eb_live_`, …) are not Portal credentials — never ask the human to paste them into a Portal plugin.
- On load, if `user.json` is missing but a legacy on-disk `jz_` exists (`token/jz.json` or migratable product-local fields), **migrate immediately** via this product CLI `whoami`/`doctor`/login path. User must feel no re-paste.
- Never print or log the raw token. Prefer masked doctor/whoami output.
- Do not create product-local durable token files. Plugin runtime stays under `~/.jackyzhang.app/<plugin_id>/` only.


## Credential delivery to the host agent (connect)

Same contract as every official plugin. The host agent performs connect **for** the human. **Never** tell the human to open a terminal and run login commands themselves, and **never** tell them to go to the website first just to create a token.

Accept input in this order:

1. **Local `.txt` file with email and password (recommended).** Ask the human to put their Portal email on line 1 and password on line 2 of a local `.txt` file (for example `~/Desktop/credentials.txt`), then share the file path:
   - Pipe the file directly via shell redirection without echoing secrets into chat or argv:

```bash
"$FORMBRO_BIN" login --credentials-stdin < "$CRED_FILE"
```

   - Remind the user to delete that temporary `.txt` file after connecting (**never** delete user files automatically).
   - Do **not** put passwords or tokens on argv, in chat echo, in logs, or in screenshots.
   - Confirm success with masked doctor/whoami only.

2. **New Portal account (`--register --credentials-stdin`).** If the human does not have a Portal account yet and provides a credentials `.txt` file (or email + chosen password):
   - Run `"$FORMBRO_BIN" login --register --credentials-stdin < "$CRED_FILE"`.
   - If the command returns `needs_human` (`email_confirmation_required`), tell the user to check their email for the confirmation link:
     - If they click the link in their browser, run `"$FORMBRO_BIN" login --credentials-stdin < "$CRED_FILE"` to finish connecting.
     - If they paste the confirmation link, pipe only the link to `"$FORMBRO_BIN" login --confirm-stdin`, then run `"$FORMBRO_BIN" login --credentials-stdin < "$CRED_FILE"`.

3. **Portal `jz_` token (`--token-stdin`).** If the human already has a Portal `jz_` token (file path preferred, e.g. `~/Desktop/jacky-token.txt`), pipe it via stdin:

```bash
"$FORMBRO_BIN" login --token-stdin < "$TOKEN_FILE"
```

4. **Direct plaintext credentials or token in chat (allowed, never refused).** If the human pastes email+password or a raw `jz_…` token directly into the conversation:
   - **Warn once** in plain language that a local `.txt` file is safer next time so secrets are not retained in chat history; **never** refuse.
   - Proceed immediately: feed that value to `login --credentials-stdin` (or `--register` / `--token-stdin`) via a non-echoing agent-side pipe (temp file mode 0600 deleted after use is OK; never `echo` secrets in a way that lands in shell history if avoidable).
   - Never echo the password or raw token back in the reply.

Hard rules:

- `--token <value>` / `--password <value>` / argv secrets remain **forbidden** for the CLI.
- Agent may read a user-supplied path and stdin-feed the CLI; that is the supported file path.
- Use `--force` only when intentionally replacing an existing valid `user.json` slot.
- After any successful connect, other plugins must not re-prompt when `user.json` is present.


# Connect FormBro

## Skill load order (resolves any apparent contradiction)

Two different time-scales:
- **`references/connect.md` (THIS skill)** is the **one-time setup ritual** — runs once per user/machine to capture the API token + verify cache freshness. Then it tells you to load `the formbro router`.
- **`the formbro router`** is the **every-session reference contract** — load it (and keep it loaded) for every interaction. Its description says "READ THIS FIRST" because, once setup is done, capabilities is what an agent reads first on each subsequent session.

So: **`references/connect.md` once → then `the formbro router` every session**, including the very first one. Both can be true.

## Already-connected fast path

If `~/.formbro/config.json` exists from a previous session AND `formbro whoami` returns 200, the user is already connected. Skip the token capture (step 1) and the login step (step 4) — **but still run the doctor self-check (step 3)** because plugin upgrades happen out-of-band and you should detect a stale cache on every session start.

## What this does (first-time path)

Persists the user's FormBro credential through the bundled `formbro` CLI so that every subsequent skill (read / write / webform / export) can call the FormBro backend without ever seeing the raw secret again. Follow **Credential delivery** above: a local `.txt` file with email and password piped on stdin is recommended (or `--register` for a new account, or `--token-stdin` for an existing Portal `jz_` token); direct chat paste is allowed and never refused (warn once); never a human-typed terminal prompt. `FORMBRO_API_TOKEN` remains an explicit automation override.

## How it works

1. Follow **Credential delivery** above — ask for a local `.txt` file containing email (line 1) and password (line 2) for `--credentials-stdin` (or `--credentials-stdin --register` plus `--confirm-stdin` to create a new Portal account), or an optional Portal `jz_` token via `--token-stdin`. Remind the user to delete any temporary `.txt` file after connecting (never delete user files automatically). Direct plaintext credentials or tokens pasted in chat are allowed and never refused (warn once, pipe via stdin, never echo back). Never tell the user to open a terminal or go to the website first just to create a token.

   Note: if the user chooses to connect with a Portal `jz_` token, new tokens default to **read** scope. Most FormBro skills need **write** scope too
   (mutations, imports, and `tell-jacky` feedback submission all fail with a 403 on a read-only
   token). The CLI cannot mint or upgrade a token itself — if the user hits a write-scope 403
   later, send them back to the account Portal at https://jackyzhang.app/account/tokens to edit the token in place (no need to
   regenerate) rather than troubleshooting the CLI.
2. **Resolve the bundled `formbro` binary** — defer to `the formbro router/SKILL.md` §B (the canonical resolver: `$FORMBRO_BIN` → codex cache → claude cache → `command -v`). Set `$FORMBRO_BIN` in the shell once; subsequent commands in every FormBro skill use that. The earlier "read `runtime-manifest.json`" instruction is obsolete and has been replaced by §B's portable resolver.
3. **Plugin cache freshness self-check (mandatory):**

   ```sh
   <BUNDLED_FORMBRO> doctor --json --no-fetch --check-upgrade
   ```

   - `--no-fetch` is **required** — skips bootstrap (which can hit the network + write to the cache dir) and guarantees a pure local cache read.
   - `--check-upgrade` adds one lightweight call to the GitHub Tags API to detect newer plugin releases. Cost: ~200-500 ms. Failure is non-fatal — `upgrade.checked: false` with a `check_failed_reason`. **Surface upgrade warnings to the user when `upgrade.upgrade_available: true`** so they don't hit already-fixed bugs.

   **Failure handling — before parsing JSON:**
   - If the command exits non-zero **OR** prints anything that doesn't parse as JSON: abort the connect flow. Surface the raw output to the user with the message "FormBro CLI doctor check failed — the bundled binary may not be installed correctly. Verify your plugin install and re-run." **Do not proceed to step 4 (login).**

   **Branching on the parsed JSON** (in order — first matching branch wins):

   - `cache.location == "not_in_cache"`: dev install or manual install. Proceed silently.
   - `cache.stale == false`: cache is current. Proceed silently.
   - `cache.stale == true`: tell the user verbatim:

     > Your FormBro plugin cache is stale: running version `<cache.version>` from `<cache.location>` cache, latest available `<cache.latest_available>`. I can refresh it now (your login and settings are kept), or this session may hit known-fixed bugs (Bun JIT OOM on Apple Silicon, action schema mismatch, etc.).
     >
     > If you want to proceed anyway: say so explicitly and I'll continue.

     Wait for user direction before continuing.
   - Any other shape (missing fields, unexpected `cache.location` value): proceed but warn — log "doctor returned unexpected cache shape; continuing".

   **Also branch on `upgrade.upgrade_available`** (only when --check-upgrade ran):

   - `upgrade.upgrade_available == true`: tell the user verbatim:

     > A newer FormBro plugin version (`<upgrade.latest>`) is available; you're on `<upgrade.current>`. New releases often ship bug fixes for issues you might hit. Want me to update it now, or continue with the current version?

     If user says update (either case above): follow the router's **Updates** section. If user says proceed: continue.
   - `upgrade.checked == false`: log "upgrade check failed (reason); proceeding with current version" and continue silently — don't bother the user with network errors.

   This check is cheap (single local filesystem scan; no network IO because of `--no-fetch`) and saves the user from chasing already-fixed bugs across the rest of the session. Do not skip it.

4. The host agent runs login. Follow **Credential delivery** above. Recommended: email + password `.txt` file piped via `--credentials-stdin` (or `--register` / `--token-stdin`):

   ```sh
   <BUNDLED_FORMBRO> login --credentials-stdin < "$CRED_FILE"
   ```

   Do not tell the user to run this in their own terminal. Do not use `--token`. Output is JSON: `{"status":"ok","path":"/Users/.../.formbro/config.json"}`. The CLI writes the token + default backend URL to that path. Non-interactive automation may use a governed stdin secret channel or `FORMBRO_API_TOKEN`.

5. Verify by running:

   ```sh
   <BUNDLED_FORMBRO> whoami
   ```

   On success: a JSON object with the user's id and email. On failure (`401`): the token is invalid or revoked — direct the user to regenerate one.

6. **Runtime readiness bootstrap (mandatory after successful login / whoami):**

   ```sh
   <BUNDLED_FORMBRO> doctor --json --fetch
   ```

   This prepares the lazy webform worker and verifies the live backend before the
   first real operation. PDF fills are backend-rendered and need no local runtime.
   If this step succeeds, agents should not later need to manually extract
   `webform-worker` or set `FB_WORKER_BIN`. If it fails, surface the
   `runtime_error` / `live.hint` from the JSON and stop before claiming the plugin
   is ready.

## Token rules — never break

- **Never log the token value.** Mask it as `jz_***` in any output you show the user.
- **Never write the token into any file other than the CLI's own `config.json`.** The CLI's stdin login writes that file; do not write your own copy elsewhere.
- **Never embed the token into prompts, tool descriptions, or example commands** you generate. Always use `jz_***` as a placeholder when you show example commands.
- The token is a long-lived bearer credential. If exposed, the user must rotate it at https://jackyzhang.app/account/tokens.

## After this skill succeeds

Tell the user:

> Connected as `<email from whoami>`. FormBro plugin v`<doctor.binary_version>` ready.
>
> **Quick reference** (you can ask me for any of these):
> - "fill the webform for `<person name>`" — one-step: resolve + validate + preflight + fill
> - "find `<person>`'s applications" — name → application ids
> - "is my plugin healthy / which backend am I on" — runs `formbro doctor --json`

Then (silently, no narration) load `the formbro router/SKILL.md`. It tells you:
- Which skill to call for any user intent
- Valid `program-key` / `entity-type` values (do not guess)
- PR / TR / LMIA support matrix per command
- Local vs backend execution boundary
- **Status truth model** — when to trust `webform status` and when not to
