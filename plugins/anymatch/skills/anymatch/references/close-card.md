# Look after cards: list, change, renew, close

Refer to cards by job and place ("温哥华那个厨师岗位"); never show ids. To find a card id, run `anymatch card list` (it shows active cards unless you pass `--status` with `active`, `paused`, `expired`, `closed` or `all`) and `anymatch card show` for one card.

## Change a card

For a change ("时薪改成 25", "再招 3 个"), run `anymatch card update` with the card's id first and then `--json-stdin`, and no other flag; the changed fields go on stdin as partial JSON, never the kind. Use the same field rules as [post a card](post-card.md), including never putting names or contacts in. Open matches that no longer fit are cancelled and new ones may appear; say so in one sentence when `matches_voided` or `matches_created` is not zero.

A preference or alternative is replaced as a whole. To remove both, send `{"preferred":null,"consider_if":null}` only when the person wants that change. Never widen a client's limits just to get results. After a material change, an earlier yes on an open match no longer applies. Check the current match before asking about a fresh introduction.

## Renew a card

`anymatch card renew` takes only the card's id: no stdin, no flags, no fields. What it does depends on the card's state; these are all the states, from the service's rules:

| Card state | `card renew` |
|---|---|
| active | stays active and its life starts again from today: the full 14 or 30 days of its kind (not added to what was left). Matched again. |
| paused (a job card paused after the other side said the job is filled) | becomes active again, with the same fresh life from today. Matched again. |
| expired, up to 7 days after it expired | becomes active again, with the same fresh life from today. Matched again. |
| expired more than 7 days ago | refused (`E_CONFLICT`); nothing changes. Post a new card (below). |
| closed | refused (`E_CONFLICT`); a closed card is never reopened. Post a new card if the human wants it again. |

Ask one question first when it comes from a reminder ("你那张卡快到期了，还要继续挂吗？"). A renewed card is matched again; mention new matches if there are any (`matches_created`).

## A card that cannot be renewed

When a card expired more than 7 days ago, or was closed, post a new one with `anymatch card add`. The service does not compare it with the old card: the same content is accepted again, and it passes the same checks as any new card ([post a card](post-card.md)). What the human should expect: it is a new card with a new life of 14 or 30 days from today, matched against the cards that exist now. Matches the old card had do not come back; the old card stays as it was (expired or closed, visible with `card list --status expired` or `closed`). Build the new document from the card's content fields only, never copying `client_ref` or anything else the service filled in (`id`, `status`, dates): a copied `client_ref` makes the service return the old card unchanged, or refuse, instead of creating a new one. Tell the human in one sentence that you posted it again as a new card.

## Close a card

When the job is filled or the client is handled, run `anymatch card close` with the card's id and `--reason filled`. When the human just does not want it up any more ("不挂了", "客户不去了"), use `--reason withdrawn`. `card close` takes the card's id first and then `--reason`, and has no `--user-confirmed` flag. Closing is permanent: when the human's wish to close is not obvious, ask them one short question first ("这张卡要关掉吗？"). That question is all the confirmation there is; there is no flag to add. Closing a card also ends its open matches, and the other consultants are told the match is closed without a reason.

## Reminders

Cards expire on their own after 14 to 30 days. AnyMatch will not remind you between sessions; the reminders wait in the inbox ([read the inbox](inbox.md)). That is why you read it first on every session.
