# Saved website login

A website login saved with `hosted-account set` is stored encrypted in two
places (one given to a running fill stays on this computer only):

1. **This computer**, under
   `~/.jackyzhang.app/anyweb/local-state/auth-material/`; fills use this copy.
2. **AnyWeb account service**, as a sealed copy.

`hosted-account set` sends the sealed copy first; if that fails, nothing new is
saved on this computer.

Do not copy a website username, password, or security answer unless the human
explicitly chooses to save that login for this site and role. A generic local
setup request is not consent to save a login. The `--hosted-custody-confirmed`
flag on `hosted-account set` is that consent for both places.

Prefer a user-controlled local file for a website username, password, or
security answer. Redirect that file to the CLI without reading it. The CLI
accepts secrets only from redirected stdin and returns no stored value.

Do not recommend typing the secret into chat. If the human already pasted it
in this conversation, warn once that a file is safer, then still send it
through stdin and continue. Do not block, and do not ask them to start over
in a file. Never read, edit, summarize, log, or inspect a secret file of the
human's that they did not just identify.

For the first save, explain both places for that site and role. After explicit
approval run:

```bash
"$ANYWEB_BIN" hosted-account set --site ircc-ee-profile --role default --credentials-stdin --hosted-custody-confirmed --json < <USER_CONTROLLED_FILE>
```

For the ordinary user filling their own Express Entry profile, the site is
`ircc-ee-profile` and the role is `default`. Do not invent another role.
When one account works for several representatives on `ircc-pr-portal`, save
each representative's login under its own role (a short stable id for that
representative) and pass the same `"role"` in the `task start` request.
The credentials file is a JSON object with only `username` and `password`. Do not keep
or delete the user's file; its lifecycle remains the user's decision. Use
`hosted-account status --site ircc-ee-profile --role default --json` for
masked state and `hosted-account forget --site ircc-ee-profile --role default
--user-confirmed --json` only after separate explicit deletion approval.

## Login missing during a fill

With no saved login, the notice lists the username and password as `fact_ref`
needs; email codes and security answers arrive the same way. Before taking a
username and password, tell the human that giving them to the fill also saves
that login, encrypted, on this computer (not with the account service), and
continue only if they agree (`hosted-account forget` removes it later). Resume
through MCP `task_resume` with one `secret_ref` file per value
([file rules](tasks.md#resume-values)). Do not ask the human to type it in the
website, and do not use `hosted-account set` as the way to continue that live
fill.

## Security answers

An answer given during a fill is saved on this computer by the program itself
once the website accepts it; you do nothing. Only when the human asks to keep it
with the account service too, and the security-question need carried a
`challenge_ref`, use `hosted-security-answer set --challenge-ref <ref>
--answer-stdin` after the site accepted the answer: stdin is
`{"answer":"..."}`, and add `--site` and `--role` unless they are
`ircc-ee-profile` and `default`. Never invent a question, send question text
with the answer, or use this path for a one-time code, MFA, CAPTCHA, recovery
code, or unknown challenge.

A new answer is not reusable until the current website proves it worked. If it
fails or the page changed, stop and ask the human; never retry automatically.
Use `hosted-security-answer status` for masked counts and
`hosted-security-answer forget --user-confirmed` for explicit deletion.
The MCP `credential_cache_status`, `credential_cache_set`, and
`credential_cache_forget` tools ([setup](../SKILL.md#live-cli-discovery-fail-closed))
wrap `hosted-account` / `hosted-security-answer`: status reads this computer,
set and forget act on both places. Do not use Keychain `anyweb credential set`
as the product cache. `set` takes a `secret_ref` file path holding the JSON the
CLI reads (`username` and `password`, or `answer`) and never prints a stored
password or answer. Host needs use `obtain=user_materials_first` or
`obtain=host_self_correct` — never `obtain=ask`.

When a task fails with `login_failure.code` of `bad_credentials` (the notice
also has `login_rejected: true`), tell the human the saved login was rejected
and ask them to re-save with `hosted-account set` before retrying. Do not
auto-retry the same password.

A `human_required` notice with `review: true` is not a question: the form is
filled and the page stays open for the human to check and submit. Send nothing
back; the task ends when they close the page.
