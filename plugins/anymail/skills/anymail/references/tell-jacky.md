# Tell Jacky (AnyMail)

**plugin_id:** `anymail` · **aud:** `anymail`

Portal owner-bridge is live on this CLI:

```bash
printf '%s' "$PORTAL_JZ_TOKEN" | anymail login --token-stdin --json
printf '%s\n%s\n' "$PORTAL_EMAIL" "$PORTAL_PASSPHRASE" | anymail login --credentials-stdin --json
printf '%s\n%s\n' "$PORTAL_EMAIL" "$PORTAL_PASSPHRASE" | anymail login --register --json
printf '%s\n' "$CONFIRM_LINK" | anymail login --confirm-stdin --json
anymail whoami --json
anymail feedback create --type bug-report --title "..." --description "..." --json
anymail feedback create --type bug-report --title "..." --description "..." --user-confirmed --json
anymail feedback list --json
anymail feedback status --id <id> --json
anymail feedback inbox --json
anymail feedback read --update-id <id> --json
```

Account-based connect flow:
- Sign in with an existing Portal account via `--credentials-stdin` (two lines on stdin: email, then passphrase).
- Register a new Portal account via `--register` (same two lines on stdin). If the CLI returns `needs_email_confirmation: true`, ask the user to click the confirmation link in their email or paste the link, then redeem it with `--confirm-stdin` and retry `--credentials-stdin`.
- Or pass a Portal `jz_` token directly with `--token-stdin`.
- Pass `--force` to replace an already-configured credential.

Rules:

- Never put the Portal `jz_`, email passphrase, or confirmation link on argv, in chat, or in feedback title/description.
- First run `feedback create` without `--user-confirmed`. The CLI prints the exact draft plus the automatic diagnostic context. Show that preview to the human.
- Only pass `--user-confirmed` after the human approved that exact draft. Do not submit on the first call.
- Title and description must not contain mailbox addresses.
- Prefer recoverable product actions first; use Tell-Jacky for product gaps, not mail content dumps.
- Offline / unknown audience falls back to a local mirror under the platform home; still never invent an admin plugin.
