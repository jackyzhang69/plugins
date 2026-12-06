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


# Fill IRCC IMM PDFs

Resolve the bundled CLI via `the formbro router/SKILL.md` §B before running any command. The examples below use `<formbro>` as shorthand for that resolved binary.

This is the only agent-facing PDF skill. Use `formbro fill`; do not route PDF intent to the legacy `formbro export pdf` transport.

## Quick router

| User intent | Run |
|---|---|
| "fill IMM5257 + IMM5645 for case X" | `<formbro> fill --app-id <id> --forms IMM5257,IMM5645 -o ./out/` |
| "generate the PDF for this PR application" | `<formbro> fill --app-id <id> --forms IMM0008,IMM5406 -o ./out/` |
| "I'm not sure which forms are available" | `<formbro> programs schema <key> --role applicant`, then run `fill` with the selected forms |
| "fill the LMIA paperwork" | Reject PDF intent and direct the user to `formbro webform start`; LMIA is webform-only. |

## Behavior and success contract

- The CLI auto-detects TR vs PR unless `--program-key` is provided.
- The authenticated FormBro backend renders the requested PDFs through its saved-application `fill-pdf` endpoint.
- A single backend PDF is saved to the output directory. A multi-file ZIP is safely extracted there; archive paths cannot escape the output directory.
- Existing files are never overwritten. Name collisions use ` (1)`, ` (2)`, and so on.
- Success is synchronous JSON: `ok: true` plus a non-empty `files[]` array. Each file has `path`, `form`, and `size_bytes`.
- LMIA is rejected with a `formbro webform start` hint. Nothing is submitted automatically.

Example success:

```json
{
  "ok": true,
  "engine": "backend",
  "engine_detail": { "rendering": "server" },
  "category": "tr",
  "program_key": "sp-out",
  "app_id": "abc123",
  "files": [
    { "path": "./out/IMM1294.pdf", "form": "1294", "size_bytes": 683949 },
    { "path": "./out/IMM5645.pdf", "form": "5645", "size_bytes": 1592349 }
  ],
  "elapsed_ms": 312
}
```

Treat `ok: true` and the files at `files[].path` as the source of truth. PDF fills have no separate status command.

## Form coverage starting points

If you do not know which forms a program needs, run `formbro programs describe <key>` first.

| Program category | Common form set |
|---|---|
| TR study permit (`sp-out`, `sp-in`) | `IMM1294` / `IMM1295`, `IMM5645`, `IMM5709`, `IMM5710` |
| TR work permit (`wp-out`, `wp-in`) | `IMM1295` / `IMM5710`, `IMM5645`, `IMM5709` |
| TR visitor visa (`visa-out`, `visa-in`) | `IMM5257`, `IMM5645`, `IMM5709` |
| TR visitor record (`visitor-record`) | `IMM5708`, `IMM5645` |
| PR general / express entry | `IMM0008`, `IMM5406`, `IMM5562`, `IMM5669` |
| PR spouse / parent sponsorship | `IMM0008`, `IMM5406`, `IMM5532`, `IMM1344` |
| LMIA (`hws`, `lws`, `ee`) | No PDF flow; use `formbro webform start`. |

Unsupported forms and validation failures are returned as structured errors. Surface the backend's remediation fields and hints rather than retrying with another transport.

## Reference

```sh
<formbro> fill --app-id <id> --forms IMM<id>,IMM<id>,... [-o <dir>] [--program-key <key>]
```

- `--app-id` (required) — application id.
- `--forms` (required) — comma-separated four-digit form ids; the `IMM` prefix is optional.
- `-o, --output` (default `.`) — directory for the resulting PDFs; created if missing.
- `--program-key` (optional) — normally auto-detected. LMIA keys are rejected.

The old `--engine` switch is not part of the agent contract. Current compatibility builds accept `auto` or `backend` as server-rendered aliases and reject `local` with an actionable error.

## Parallelism

Use one `formbro fill` call for multiple forms in the same application. Calls for different applications are independent and may run in parallel.

## Legacy export boundary

`formbro export pdf` remains a legacy transport. `pdf-async`, `pdf-status`, and `pdf-result` have been removed; the backend no longer provides async PDF task endpoints. Use `formbro fill` for all agent PDF requests.

## Version

This skill requires a plugin version whose `formbro fill` output reports `engine: "backend"` with `engine_detail.rendering: "server"`. If the command is missing, refresh the installed plugin.
