# Connect

Run `anyweb doctor --json` first. If the shared user credential is configured,
do not ask again.

The host agent performs connect for the human. Accept one of:

- **Portal token (`--token-stdin`):** prefer a file containing the Portal token and pipe it to `anyweb login --token-stdin --json` (add `--force` to replace an existing token). A chat paste is allowed after one warning that a file is safer.
- **Email + password sign-in (`--credentials-stdin`):** pipe `{"email":"...","password":"..."}` JSON (or two lines: email then password) to `anyweb login --credentials-stdin --json`.
- **New account registration (`--register`):** pipe `{"email":"...","password":"..."}` JSON (or two lines) to `anyweb login --register --json`. If email confirmation is required, ask the human for the confirmation link or code and pipe it to `anyweb login --confirm-stdin --json`.

Never pass a token or password on argv (`--token`, `--password`), print it, log it, or tell the human to open a terminal. Confirm with masked `anyweb whoami --json`; `logout` removes only the shared documented user slot.

AnyWeb exchanges `aud=anyweb` and keeps the short-lived JWT only in memory. Its
stable opaque account binding contains no account identifier and lives only in
the AnyWeb runtime directory.
