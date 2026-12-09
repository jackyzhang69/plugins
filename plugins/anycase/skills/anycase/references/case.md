# Local case files (AnyCase)

A case file is a small JSON record kept in the user's own `Cases` folder
(`~/Cases/<case-id>/case.v2.json`, or the folder named by `ANYCASE_CASES_ROOT`).
It records a program pin, a template and the user's answers to case inputs.
Everything here is offline, deterministic and local; nothing is sent to a
server and no model is called. A case file holds client facts: never paste it
into feedback or a pair session.

## Order of work

1. Pick the program and template. `anycase programs list` shows catalog ids.
   Then `anycase case init --program <code> --template <name> --case-id <id>`
   opens the case. The id is lowercase letters, digits and dashes, for example
   `case-2026-vr-001`. It refuses to overwrite an existing case.
2. `anycase case show --case-dir <dir>` prints the whole case document. `<dir>`
   is the case folder; the path of `case.v2.json` also works.
3. Record answers one at a time with
   `anycase case update --case-dir <dir> --set <key> <value>`, or merge a JSON
   file of answers with `--intent <file>` (the two cannot be combined).

## Talking to the human

Say what was saved in plain words ("I recorded the purpose of the visit"), list
open questions in the user's language, and never read raw JSON keys aloud.
