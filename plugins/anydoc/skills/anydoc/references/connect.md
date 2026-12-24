# Connect AnyDoc

## Shared platform token

- Canonical durable user credential: `~/.jackyzhang.app/token/user.json` (`jz_` only; `credential_kind=user`, `slot=user`).
- **One Portal user token for the whole platform.** FormBro, AnyChat, AnyPDF, AnyWeb, EasyBooks, AnyDoc, and AnyImmi share this file. If it already exists from any official plugin, do **not** ask the human to log in again and do **not** say AnyDoc needs a different Portal token.
- AnyDoc is **exchange mode**: the CLI calls `POST /v1/token/exchange` with `aud=anydoc` and keeps a short-lived JWT in memory. Raw `jz_` is not a product bearer.
- Never print or log the raw token. Confirm with `"$ANYDOC_BIN" doctor --json` (`credential.configured`) or a masked `"$ANYDOC_BIN" whoami --json`.
- Do not create a product-local durable token file. Runtime stays under `~/.jackyzhang.app/anydoc/`. The public package lives at `~/.jackyzhang.app/plugins/anydoc/current`.
- After a marketplace install or update, run `"$PACKAGE_BIN" doctor --repair-install --json`, then resolve `ANYDOC_BIN` as in [SKILL.md](../SKILL.md#live-cli-discovery-fail-closed).

## Already connected

Run:

```bash
"$ANYDOC_BIN" doctor --json
```

If `credential.configured` is true, stop. Do not ask for another token. `login` will return `already_configured` and will not overwrite `user.json` unless the human explicitly asks to replace it (`--force`).

`whoami` may return `unknown_audience`. That is an exchange fact, not a reason to collect a second token: say the account features are not available right now, continue with what works offline, and offer [Tell Jacky](tell-jacky.md).

## Manual assemble does not need login

`doctor` / `inspect` and an explicitly approved `manual_plan` work without connect. Resolving, saving, replacing, exporting, or forgetting the user's private assembly model, and fetching a Public Guide, require connect. Never collect a second token.

## Credential delivery (host agent — mandatory)

Same contract as every official plugin (LOCKED 2026-08-24). The host agent performs connect **for** the human. Never tell them to open a terminal and run login themselves.

Accept input in this order:

1. **Already connected.** If `"$ANYDOC_BIN" doctor --json` shows `credential.configured: true`, continue without asking again.
2. **Have account email and password, no token yet (recommended `.txt` file).** Ask for a local `.txt` file containing their email on line 1 and password on line 2 (or `email:` / `password:` lines). Pipe it directly **without reading the password into model context**:

```bash
"$ANYDOC_BIN" login --credentials-stdin --json < "$CRED_FILE"
```

After connection succeeds, remind the user to delete that temporary `.txt` file (never delete user files automatically).

3. **No account yet.** Ask for the email and password they want to use (same `.txt` file preferred; direct chat input allowed with one safety reminder). Run:

```bash
"$ANYDOC_BIN" login --register --credentials-stdin --json < "$CRED_FILE"
```

If it returns `email_confirmation_required`, ask the user in plain language to click the confirmation link in their email (or paste the link here) and tell you when done:
- If they clicked the link in their browser, run `"$ANYDOC_BIN" login --credentials-stdin --json < "$CRED_FILE"` to finish connecting.
- If they pasted the confirmation link, pipe only the link to `"$ANYDOC_BIN" login --confirm-stdin --json`, then run `"$ANYDOC_BIN" login --credentials-stdin --json < "$CRED_FILE"`.

If the email was already registered, `--register` automatically signs in with the supplied password.

4. **Already have a Portal `jz_` token.** Read the token file path in the agent tool channel and pipe stdin only:

```bash
printf %s "$(cat -- "$TOKEN_FILE")" | "$ANYDOC_BIN" login --token-stdin --json
```

5. **Plaintext credentials or token in chat (allowed, never refused).** Warn once that a local `.txt` file is safer next time, then immediately pipe via stdin (`printf '%s\n%s\n' ... | "$ANYDOC_BIN" login ...`). Never echo the password or token back.
6. **No file, credentials, or token yet.** Ask for a `.txt` file path (or direct input) with email and password, or an existing `jz_` token. Still do not ask them to run terminal commands.

Hard rules:

- `--token <value>` / `--password <value>` / argv secrets are **forbidden**.
- Never put a real `jz_` or password in skill text, logs, screenshots, or JSON the human sees.
- After a successful connect, other official plugins must not re-prompt when `user.json` is present.
- A failed verification does not write `user.json`.

## Talk to the human

Plain language: “需要先登录一次免费账号（提供邮箱和密码即可，建议写在本地 txt 文件里发给我，如果没有账号我也可以直接帮你注册）” / “这台机器已经登录过，不用再登录”. After connecting from a `.txt` file, remind them to delete the temporary file. Do not paste full CLI JSON.
