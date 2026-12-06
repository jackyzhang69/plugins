# Connect AnyCase

## Shared platform account

- Canonical durable user credential: `~/.jackyzhang.app/token/user.json` (`jz_` only; `credential_kind=user`, `slot=user`).
- **One Portal account for the whole platform.** FormBro, AnyChat, AnyPDF, AnyWeb, EasyBooks, AnyDoc, and AnyCase share this file. If it already exists from any official plugin, do **not** ask the human to log in again and do **not** say AnyCase needs a different Portal token.
- AnyCase exchanges the saved credential for a short-lived product session in memory; raw durable tokens are never used as product bearers.
- Never print or log raw credentials. Confirm with `anycase doctor --json` or a masked `anycase whoami --json`.
- Do not create a product-local durable token file. Runtime stays under `~/.jackyzhang.app/anycase/`.

## Already connected

Run:

```bash
anycase whoami --json
```

If authenticated, stop. Do not ask for another token or password.

## Connect flows (host agent — mandatory)

The host agent performs connect **for** the human. Never tell them to open a terminal and run login themselves.

### Option A: Account sign-in or registration (stdin only)

- **Recommended — local `.txt` file:** ask the human to put their email on line 1 and password on line 2 in a local `.txt` file (so the password stays out of chat history), then pipe it directly without reading the password into model context:
  - **Existing account:**
    ```bash
    anycase login --credentials-stdin --json < "$CRED_FILE"
    ```
  - **New account registration:**
    ```bash
    anycase login --credentials-stdin --register --json < "$CRED_FILE"
    ```
  After connecting from a `.txt` file, remind the user to delete that temporary `.txt` file (never delete user files automatically).

- **Direct plaintext email+password or token in chat (allowed, never refused):** warn once that a local `.txt` file is safer next time, then immediately pipe via stdin (`printf '%s\n%s\n' "$EMAIL" "$PASSWORD" | anycase login --credentials-stdin --json` or `--register`). Never echo the password or token back.

- **Email confirmation:** if registration returns `needs_email_confirmation`, ask the human for the confirmation link or code from their email and pipe it on stdin:

```bash
printf '%s\n' "$CONFIRM_LINK_OR_CODE" | anycase login --confirm-stdin --json
```

Then run `anycase login --credentials-stdin --json < "$CRED_FILE"` (or pipe via stdin) to complete sign-in and save the durable credential.

### Option B: Direct platform token (stdin only)

Accept input in this order:

1. **File containing the token (preferred).** Read the path in the agent tool channel. Pipe stdin only:

```bash
printf %s "$(cat -- "$TOKEN_FILE")" | anycase login --token-stdin --json
```

2. **Plaintext token in chat (allowed, discouraged).** Warn once that a file path is better. Feed stdin. Do not echo the token back.

3. **No token yet.** Use Option A (account sign-in or registration) or ask for a file path / paste. Still do not ask them to run terminal commands.

Hard rules:

- `--token <value>`, `--password <value>`, and any argv secrets are **forbidden**.
- Never put a real `jz_` token or password in skill text, logs, screenshots, or JSON the human sees.
- After a successful connect, other official plugins must not re-prompt when `user.json` is present.

After login, confirm with masked output:

```bash
anycase whoami --json
anycase doctor --json
```

`whoami` returns only masked token metadata, never raw tokens. `doctor` checks local backend resolution and credential safety. `logout` removes the saved local credential.

## Connection failures

- `dns_failure`: the lookup failed. Check DNS settings and the host agent's
  current network access before retrying. This code alone does not establish
  a service outage or a sandbox restriction.
- `network_permission_denied`: the operating system denied a network operation.
  Check firewall or sandbox permissions; the host agent should request the
  required network access before retrying.
- `network_unreachable`: check the network connection, VPN and routing before
  retrying. Changing DNS alone may not restore connectivity.

Do not reset credentials or claim the service is down based only on these
connection failures. If a restriction has no explicit operating-system evidence,
the result may remain a DNS failure rather than a permission diagnosis.

## Talk to the human

Plain language: “需要先登录一次免费账号（提供邮箱和密码即可，建议写在本地 txt 文件里发给我，如果没有账号我也可以直接帮你注册）” / “这台机器已经登录过，不用再登录”. After connecting from a `.txt` file, remind the user to delete that temporary file. Do not paste full CLI JSON. Never give a terminal login command.
