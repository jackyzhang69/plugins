# Draft and confirm-send

Local drafts never create cloud drafts by themselves; `mail draft push-cloud`
uploads one when the user asks for it.

## Draft JSON input

`mail draft create`, `reply`, `forward`, and `update` read this bounded JSON
object from stdin. Unknown fields are rejected. The same schema is published on
`anymail commands` for `mail draft create|reply|forward|update`.

Required fields:

- `from`: string
- `to`: array of strings
- `body`: string

`from` is the account's own email address: `email_address` from the result of
opening the account (Gmail: also `mail profile-get`), which is also the
`account_id` unless a custom `--account-id` was chosen.

No command lists local drafts, so keep the draft id that `mail draft create`
returns.

A saved signature is not added automatically: read it with
`mail signature-get` and pass it as `signature`.

## Reply and forward on Gmail and Outlook

`mail draft reply` and `mail draft forward` work only on standard mailboxes.
For Gmail and Outlook, `mail fetch` the message and use `mail draft create`
with your own recipients, `Re:` or `Fwd:` subject and quoted text; add files
with `mail attachment` then `mail draft attach`. Tell the user it goes out as a
new message, not inside the original conversation; leave out `in_reply_to` and
`references`, because no command returns the header they need for these accounts.

Optional fields:

- `cc`, `bcc`, `references`: arrays of strings
- `subject`, `in_reply_to`, `signature`: string or `null`
- `attachments`: array of attachment objects

Each attachment requires string fields `id` (any short text you choose, unique in
the draft), `filename`, and `data_base64`;
`data_base64` contains the attachment bytes encoded as Base64. Optional
`content_type` is a string and defaults to `application/octet-stream`.

Minimal local-draft example using reserved test addresses:

```bash
anymail mail draft create --account ACCOUNT_ID <<'JSON'
{
  "from": "sender@example.test",
  "to": ["recipient@example.test"],
  "body": "Draft text"
}
JSON
```

A syntactically valid object that does not match this schema fails with
a field-specific error, for example that `to` must be an array of
strings or that required field `from` is missing. Only unparseable
bytes are reported as malformed JSON. Errors do not echo submitted
values or unknown field names.

## Confirmed send flow

1. Create from bounded JSON on stdin:

```bash
cat draft.json | anymail mail draft create --account ACCOUNT_ID
```

2. Optional read/update/delete with exact revision checks.
3. Freeze and preview:

```bash
anymail mail draft prepare --account ACCOUNT_ID --draft-id DRAFT_ID
```

4. Show the human the exact preview fields (from, to, subject, body,
   attachments). Keep `challenge_token` between tools.
5. After explicit confirmation, consume the token once on stdin:

```bash
printf '%s' "$CHALLENGE_TOKEN" | anymail mail draft confirm-send --operation-id OPERATION_ID
```

6. Report the durable `result` (`accepted` / `failed` / `unknown`). Do not
   invent a provider message id for Graph `accepted`. Do not auto-retry
   `unknown`. Use `mail draft status` / `dispatch-confirmed` only for an
   already confirmed operation that still needs dispatch.

The account must already be send-ready through the explicit upgrade command.
