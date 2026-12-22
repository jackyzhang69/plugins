<!-- generated-by: assert-skill-surface.py ; do not edit -->
# anymatch command reference

Generated from `anymatch commands --json` (version `0.1.4`). Every public command is listed.

## `anymatch commands`

List every command with its arguments (local, no connection needed)

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `--json` | flag | yes |  | Print JSON (the only format) |

## `anymatch login`

Connect this computer through the shared Portal connection (input on stdin only)

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `--token-stdin` | flag | no |  | Read a Portal token from stdin |
| `--credentials-stdin` | flag | no |  | Read an email and its sign-in phrase from stdin |
| `--register` | flag | no |  | Create the account first (with --credentials-stdin) |
| `--confirm-stdin` | flag | no |  | Read an email confirmation link or code from stdin |

## `anymatch logout`

Remove the shared connection from this computer

No arguments.

## `anymatch whoami`

Show which account this computer is connected as

No arguments.

## `anymatch status`

Readiness: connection, service health and your member profile

No arguments.

## `anymatch doctor`

Reinstall this package as the only installed copy (local, no network)

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `--repair-install` | flag | yes |  | Make this package the only installed copy |

## `anymatch schema`

Print the card taxonomy and enums

No arguments.

## `anymatch terms show`

Print the current terms (version, link, Chinese and English text) to show the human word for word

No arguments.

## `anymatch terms accept`

Record that the human agreed to the terms they were just shown

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `--terms-version` | option | yes |  | Version of the text the human read, as printed by `terms show` |
| `--user-confirmed` | flag | yes |  | Required: the human read the full text and said yes to it |

## `anymatch me show`

Show your profile

No arguments.

## `anymatch me set`

Set how matched peers reach you (contact JSON on stdin)

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `--json-stdin` | flag | yes |  | Read the JSON request body from stdin |

## `anymatch card add`

Post a card (JSON on stdin)

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `--json-stdin` | flag | yes |  | Read the JSON request body from stdin |

## `anymatch card list`

List your cards

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `--status` | option | no |  | active \| paused \| expired \| closed \| all (server default: active) |

## `anymatch card show`

Show one card

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `<ID>` | positional | yes |  | Card id |

## `anymatch card update`

Change fields of a card (partial JSON on stdin)

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `<ID>` | positional | yes |  | Card id |
| `--json-stdin` | flag | yes |  | Read the JSON request body from stdin |

## `anymatch card renew`

Extend a card's life and match again

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `<ID>` | positional | yes |  | Card id |

## `anymatch card close`

Close a card for good

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `<ID>` | positional | yes |  | Card id |
| `--reason` | option | yes |  | filled \| withdrawn |

## `anymatch inbox`

Read new notifications

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `--ack` | flag | no |  | Mark the returned notifications as read |
| `--limit` | option | no |  | Maximum notifications, 1..200 |

## `anymatch match list`

List your matches

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `--state` | option | no |  | open \| introduced \| closed \| all (server default: open) |

## `anymatch match show`

Show one match

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `<ID>` | positional | yes |  | Match id |

## `anymatch match accept`

Say yes to an introduction; without --user-confirmed only previews what will be revealed

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `<ID>` | positional | yes |  | Match id |
| `--user-confirmed` | flag | no |  | The human said yes after seeing the reveal preview |

## `anymatch match decline`

Say no to an introduction

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `<ID>` | positional | yes |  | Match id |
| `--reason` | option | no |  | region_mismatch \| not_suitable \| already_filled \| other |

## `anymatch match outcome`

Report what happened after an introduction

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `<ID>` | positional | yes |  | Match id |
| `--result` | option | yes |  | connected \| deal \| no_deal \| filled \| no_response |

## `anymatch match preference`

Answer whether you would work with this introduced peer again (one answer per peer, yours alone)

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `<ID>` | positional | yes |  | Match id |
| `--choice` | option | yes |  | prefer \| normal \| avoid (normal takes your answer back) |

## `anymatch feedback`

Tell Jacky: preview a feedback draft (JSON on stdin), send it with --user-confirmed

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `--json-stdin` | flag | yes |  | Read the draft from stdin |
| `--user-confirmed` | flag | no |  | The human approved the draft shown in the preview |

## `anymatch feedback-list`

List your Tell Jacky feedback and its status

No arguments.

## `anymatch feedback-status`

Show one Tell Jacky feedback item

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `--id` | option | yes |  | Feedback id (32 hex characters) |

## `anymatch pair request`

Request a support session with Jacky after explicit user consent; returns the request ID. Reuse the key after uncertain delivery

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `--request-key` | option | yes |  | Stable key for this request; reuse it when retrying |
| `--user-confirmed` | flag | yes |  | Required: the user agreed to the support request |

## `anymatch pair request-status`

Read approval state of a support request, optionally waiting; bounded waiting never consumes or renews the request

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `--request-id` | option | yes |  | Request ID returned by `pair request` |
| `--wait-seconds` | option | no |  | Seconds to wait for approval, 0 to 25 |

## `anymatch pair status`

Read the current open session or one exact session, including closed state

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `--session-id` | option | no |  | Session to read; omit for the current open session |

## `anymatch pair send`

Send reviewed prose from a local UTF-8 file or stdin through A2A; delivers one message to Jacky

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `--session-id` | option | yes |  | Session to send into |
| `--message-file` | option | yes |  | UTF-8 message file path, or `-` for stdin |
| `--idempotency-key` | option | yes |  | Stable key for this message; reuse it when retrying the same message |
| `--phase` | option | no | `question`, `progress`, `answer`, `needs_human`, `offline` | Kind of message: question, progress, answer, needs_human or offline |
| `--reply-to` | option | no |  | Task reference of the peer update being answered |

## `anymatch pair receive`

Wait for durable peer updates without acknowledging them

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `--session-id` | option | yes |  | Session to listen on |
| `--timeout-seconds` | option | no |  | Seconds to wait for an update, 0 to 7200 |

## `anymatch pair ack`

Acknowledge only a peer update already handled by the host

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `--session-id` | option | yes |  | Session the update belongs to |
| `--ack-ref` | option | yes |  | Acknowledgement reference returned with the update |

## `anymatch pair close`

Close a support session when the user asks or the agreed task ends; returns the terminal state

| Argument | Kind | Required | Values | Meaning |
|---|---|---|---|---|
| `--session-id` | option | yes |  | Session to close |
| `--reason` | option | yes |  | Short reason for closing |
