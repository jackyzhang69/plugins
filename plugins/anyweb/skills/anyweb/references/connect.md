# Connect

Use this page when the user asks to connect, or when a command answers that the
account is not connected. Start with `"$ANYWEB_BIN" doctor --json` ([resolve it](../SKILL.md#live-cli-discovery-fail-closed)). If the shared user credential is configured,
do not ask again.

The host agent performs connect for the human. Accept input in this order:

- **Local `.txt` file containing email + password or token (recommended):** ask the human to put their email on line 1 and password on line 2 of a local `.txt` file (or put their Portal token in a local `.txt` file) so the password or token stays out of chat history. Pipe stdin only:
  - Email + password sign-in (`--credentials-stdin`): `"$ANYWEB_BIN" login --credentials-stdin --json < "$CRED_FILE"`
  - New account registration (`--register`): `"$ANYWEB_BIN" login --register --json < "$CRED_FILE"` (same two-line file; if email confirmation is required, ask the human for the confirmation link or code and pipe it as plain text to `"$ANYWEB_BIN" login --confirm-stdin --json`)
  - Portal token (`--token-stdin`): `"$ANYWEB_BIN" login --token-stdin --json < "$TOKEN_FILE"` (add `--force` to replace an existing token)
  - After connecting succeeds, remind the user to delete that temporary `.txt` file themselves (never delete user files automatically).
- **Direct plaintext email+password or token in chat (allowed, never refused):** if the human pastes email+password or a Portal token directly in chat, accept it and never refuse. Warn once that a local `.txt` file is safer next time, pipe it via stdin only, and never echo the password or token back.

Never pass a token or password on argv (`--token`, `--password`), print it, log it, or tell the human to open a terminal. Confirm with masked `"$ANYWEB_BIN" whoami --json`; `"$ANYWEB_BIN" logout` removes only the shared documented user slot.

AnyWeb exchanges `aud=anyweb` and keeps the short-lived JWT only in memory. Its
stable opaque account binding contains no account identifier and lives only in
the AnyWeb runtime directory.
