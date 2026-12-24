# Search mail

Use the typed agent entry, not free-form guessing:

```bash
printf '%s' '{"mailbox":"INBOX","filter":"subject","query":"...","account":"ACCOUNT_ID"}' \
  | anymail mail search-intent
```

## Request fields

No other fields are accepted (besides those an envelope tells you to send back).

- `filter`: `all` (default), `seen`, `unseen`, `from`, `subject` or `text`;
  the last three need `query`.
- `mailbox`: default `INBOX`. On Gmail, `anywhere` searches all mail, spam and
  trash included. Outlook accepts only `INBOX`, although a search
  with a `query` there covers all mail.
- No paging or limit: Gmail and Outlook return one page of at most 50 messages.
  For more, use `mail search --account ACCOUNT_ID` with `--page-token` and
  `--page-size` (1 to 50).

## Coverage

- Default `coverage` is `one`: search exactly one account. If several accounts
  are ready and `account` is omitted, the envelope asks for account selection.
- For every ready account without claiming a false total, set
  `"coverage":"all_ready"` and omit `account`. The ready result includes
  `complete_for_ready_accounts` and per-account `status` values. If any ready
  account failed, say the search is incomplete.

## Envelope

When stdout is `jz.plugin.envelope.v1`, follow `status`, `needs`, and
`continue_args` exactly. Put protected continuation fields on stdin only.
Never put mailbox secrets in argv, environment, or chat.

## Receipt and invoice candidates

To pull a read-only JSON projection of receipt or invoice candidate messages
together with bounded inline base64 attachments (for example, when handing off
receipt candidates to bookkeeping):

```bash
anymail mail receipt-candidates --json
```

Options:

- `--account ACCOUNT_ID` — local account id from `account list`. Omit to use
  the sole active Gmail account; for Outlook or a standard mailbox, always give it.
- `--mailbox MAILBOX` — folder or label scope; defaults to `INBOX` (use `ALL`
  to search across all Gmail folders).
- `--query QUERY` — provider search query; defaults to `receipt OR invoice`.
- `--limit N` — maximum candidate messages per page (`1` to `50`).
- `--page-token TOKEN` — continuation token from a prior page.
- `--max-attachment-bytes BYTES` — per-attachment decoded byte ceiling for
  inline base64 payloads.
- `--json` — select the machine-readable JSON output contract
  (`anymail.mail.receipt-candidates.v1`).

This command is read-only and never modifies mailbox state or exposes account
credentials. Attachments that exceed the size ceiling are omitted cleanly with
an `omitted_reason` instead of failing the page.
