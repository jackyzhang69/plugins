# When a command fails

Every failure prints a result with `status` `error` and an `error.code`. Say what the human can do about it, in one plain sentence; never show the code.

| Code | What it means | What you do |
|---|---|---|
| `E_UNAUTHENTICATED` | The sign-in is missing, expired or revoked, even after the command refreshed it once | Say AnyMatch needs the account connected again, connect as in [connect](connect.md), then repeat the command once. Do not loop. |
| `E_MEMBER_NOT_VERIFIED` | The licence is not verified yet, or the account is paused | Follow the member-not-verified steps in the router. Stop posting and matching until then. |
| `E_TERMS_REQUIRED` | This consultant has not agreed to the current AnyMatch terms yet | Follow the terms steps in the router: show the whole text, wait for their own yes, then repeat the command. Never agree for them. |
| `E_PROFILE_INCOMPLETE` | No way for matched peers to reach this consultant yet | Follow the profile-incomplete steps in the router. |
| `E_MISSING_REQUIRED` | A required field is missing; `fields` lists it | Ask for it, within the two-question limit in [post a card](post-card.md). |
| `E_VALIDATION` | Something in your own card document is not valid | Fix your document from the message and send it once more. Do not bother the human. |
| `E_PII_DETECTED` | The card text carries a name, contact or number; `field` and `pattern` say where | See [post a card](post-card.md). |
| `E_COMPLIANCE_GHOST_JOB` | The card text describes a job without real work | See [post a card](post-card.md): refuse, do not reword. |
| `E_FORBIDDEN` | This account may not do that | Say it is not allowed for this account and stop. |
| `E_NOT_FOUND` | The card or match is not this consultant's or no longer exists, or `match preference` is about a match that never became an introduction | List again (`card list` or `match list`) and retry once. |
| `E_CONFLICT` | The action is no longer possible (already answered, card already closed, or a card too long expired or closed to renew), the terms changed after you showed them, or a repeat key was reused for a different card | Read the item again and tell the human the current state. For a repeated card key see [post a card](post-card.md). |
| `E_IDENTITY_UNAVAILABLE` | The account service could not identify this account right now | Say AnyMatch cannot check the account at the moment and try again once later. |
| `E_NETWORK`, `E_INTERNAL`, or any other server failure | The service cannot be reached or failed | Say AnyMatch is unreachable for now, retry once, then stop and offer to try later. |
| `E_USAGE`, `E_BAD_INPUT` | Your command or the stdin JSON was wrong | Fix your own command. Never bother the human. |

A command that is not connected is not an error: see the typed not-connected result in [connect](connect.md).

A result with status `confirmation_required` is a preview: nothing changed yet. It is how an irreversible step makes you ask the human first: show the preview, wait for their yes, and only then repeat the command with the `--user-confirmed` flag.

If the human asks why something failed, explain the plain cause. Offer Tell Jacky only for a failure you cannot explain or fix, using [Tell Jacky](tell-jacky.md).
