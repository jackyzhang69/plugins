# Local case files (AnyCase)

A case file is a small JSON record kept in the user's own `Cases` folder
(`~/Cases/<case-id>/case.v2.json`, or the folder named by `ANYCASE_CASES_ROOT`).
It records a program pin, a template and the user's answers to case inputs.
The `case` commands are offline, deterministic and local; nothing is sent to a
server and no model is called. A case file holds client facts: never paste it
into feedback or a pair session.

## Order of work

1. Open the case:
   `anycase case init --program <code> --template <name> --case-id <id>`.
   For `<code>` use the pathway id shown by `anycase programs list` (needs
   sign-in). There is no list of templates: `<name>` is a label you and the user
   choose, and `<code>` is recorded as given, without checking. The id is
   lowercase letters, digits and dashes, for example `case-2026-vr-001`. It
   refuses to overwrite an existing case.
2. `anycase case show --case-dir <dir>` prints the whole case document. `<dir>`
   is the case folder; the path of `case.v2.json` also works.
3. Record answers one at a time with
   `anycase case update --case-dir <dir> --set <key> <value>` (the value is
   stored as text), or merge many with `--intent <file>`, a JSON object whose
   top-level keys are added or replaced (the two cannot be combined). There is
   no fixed list of keys: choose clear names and reuse them.

No command turns a case file into forms or task lists.

## Talking to the human

Say what was saved in plain words ("I recorded the purpose of the visit"), list
open questions in the user's language, and never read raw JSON keys aloud.
