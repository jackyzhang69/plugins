# Saved website login

Saving a website login stores an encrypted copy in two places so a later
local task can reuse it:

1. **This computer** — local executor vault under
   `~/.jackyzhang.app/anyweb/local-state/auth-material/`
2. **AnyWeb account service** — sealed envelope (best-effort PUT after the
   local write succeeds; local success is not rolled back if the cloud copy
   fails)

Do not copy a website username, password, or security answer unless the human
explicitly chooses to save that login for this site and role. A generic local
setup request is not consent to save a login. The `--hosted-custody-confirmed`
flag on `hosted-account set` is that consent for both stores.

Prefer a user-controlled local file for a website username, password, or
security answer. Redirect that file to the CLI without reading it. The CLI
accepts secrets only from redirected stdin and returns no stored value.

Do not recommend typing the secret into chat. If the human already pasted it
in this conversation, warn once that a file is safer, then still send it
through stdin and continue. Do not block, and do not ask them to start over
in a file. Never read, create, edit, summarize, log, or inspect a secret
file the human did not just identify.

For the first save, explain that AnyWeb will keep an encrypted copy on this
computer **and** a sealed copy with the AnyWeb account service for the same
site and role. After explicit approval run:

```bash
"$ANYWEB_BIN" hosted-account set --site ircc-ee-profile --role default --credentials-stdin --hosted-custody-confirmed --json < <USER_CONTROLLED_FILE>
```

For the ordinary user filling their own Express Entry profile, the site is
`ircc-ee-profile` and the role is `default`. Do not invent another role.
When one account works for several representatives on `ircc-pr-portal`, save
each representative's login under its own role (a short stable id for that
representative) and pass the same `"role"` in the `task start` request.
The credentials file must contain only `username` and `password`. Do not keep
or delete the user's file; its lifecycle remains the user's decision. Use
`hosted-account status --site ircc-ee-profile --role default --json` for
masked state and `hosted-account forget --site ircc-ee-profile --role default
--user-confirmed --json` only after separate explicit deletion approval.

When an active fill needs a website password, email code, or static security
answer, the host notice lists it as a `fact_ref`. Resume through MCP
`task_resume` with a `secret_ref` file path. Do not shell `task resume` as a
Codex hang-restart loop. Do not ask the human to type it in the website,
and do not use `hosted-account set` as the way to continue that live fill. Use `hosted-security-answer set
--challenge-ref <ref> --answer-stdin` only when the current notice includes
that opaque challenge reference for saving after the site already accepted the
answer. Never invent a question, send question text with the answer, or use
this path for a one-time code, MFA, CAPTCHA, recovery code, or unknown
challenge.

A new answer is not reusable until the current website proves it worked. If it
fails or the page changed, stop and ask the human; never retry automatically.
Use `hosted-security-answer status` for masked counts and
`hosted-security-answer forget --user-confirmed` for explicit deletion.
The host cache path is MCP `credential_cache_status`,
`credential_cache_set`, and `credential_cache_forget` after
`codex mcp add anyweb -- anyweb mcp serve`. Those tools wrap
`hosted-account` / `hosted-security-answer` (local vault sqlite) only.
Do not use Keychain `anyweb credential set` as the product cache.
Those tools only accept a `secret_ref` file path and never print a stored
password or answer. Host needs use `obtain=user_materials_first` or
`obtain=host_self_correct` — never `obtain=ask`.

When a task fails with `login_failure.code` of `bad_credentials` (the notice
also has `login_rejected: true`), tell the human the saved login was rejected
and ask them to re-save with `hosted-account set` before retrying. Do not
auto-retry the same password.

A `human_required` notice with `review: true` is not a question: the form is
filled and the page stays open for the human to check and submit. Send nothing
back; the task ends when they close the page.
