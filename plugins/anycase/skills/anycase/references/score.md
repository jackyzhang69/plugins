# Policy-grid scoring (AnyCase)

Scores an applicant's facts against a published points grid (for example a
provincial or federal selection grid). Scoring runs on the AnyCase server: the
applicant's inputs file (and, for `score diff`, the saved result files) is sent
to the server over HTTPS, and every scoring command needs sign-in (except that
`score diff` still runs without it, see step 7). Tell the user
this before running a score on a real applicant, and send only the fields the
grid asks for. A score compares an applicant with a grid. It is not an
eligibility finding and not a success rate.

## Order of work

1. `anycase score policies --json` lists the published grids: id, name, rule
   version, revision, verification state and effective date. `--changed-since <revision or date>`
   keeps only grids that changed. Needs sign-in; if the envelope says the user
   is not connected, follow [connect](connect.md).
2. `anycase score inputs <policy-id> --json` prints the fields that grid needs.
   Fill them from the user's own documents. Do not invent a field and do not
   guess a missing answer.
3. Write the answers to a local JSON file: one object whose keys are the `id`
   values from step 2, each value shaped as that input describes, for example
   `{"<input-id>": <value>}`. Then
   `anycase score evaluate --policy <policy-id> --inputs <file> [--as-of <YYYY-MM-DD>] --json`.
   The result is the score breakdown and coverage. `--as-of` picks the grid
   revision that was in force on that day.
4. If facts are missing, evaluation stops with a `missing_inputs` result that
   lists them and a resume token. Ask the user for those facts, add them to the
   same file, and run again with `--resume <token>`. Pinning an exact revision
   with `--revision <n> --payload-sha256 <hash>` cannot be combined with
   `--resume`.
5. `anycase score rank --inputs <file> --json` takes the same kind of file with
   the inputs of several grids merged into it, evaluates every grid that the
   inputs fully cover and lists them by score. Say plainly that the order is a
   comparison of grid scores, not a ranking of chances.
6. `anycase score whatif --policy <policy-id> --inputs <file> --changes <file> --json`
   re-scores after changes. The changes file is a JSON list of
   `{"field": ..., "value": ...}` objects.
7. `anycase score diff <old-result> <new-result>` compares two result files
   saved earlier from `score evaluate --json`. When signed in, the server
   returns the full comparison (both files are sent to it); without sign-in or
   a connection the command still runs but only says whether the two files are
   identical.
8. `anycase score draws <policy-id> [--stream <text>] [--since <YYYY-MM-DD>] --json`
   lists recent official invitation rounds for that grid, newest first: date,
   stream or category, lowest score invited and number invited. `--stream`
   keeps only rounds whose stream contains the text. Rows are kept in the
   order the service sends them. A row's `conditions` says who that round was
   limited to. `before_grid_effective_date: true` only means the round is
   dated before the effective date AnyCase records for the current grid
   edition (`grid.effective_date`); it does not say the rules were different
   then. A `no_history`
   result means no round history is available here for that grid. Grids with
   a fixed pass mark have none; for other programs, point the user to the
   official program page. Needs sign-in.

## Talking to the human

Give the total and the main components in plain words, name the grid revision
date, and repeat that the score is not an eligibility decision. Never print the
inputs file back to the user unless they ask for it.

When showing invitation rounds:

- Compare the applicant's score only with rounds of the same stream or
  category. A general round and a category round are different lists.
- A row's `conditions` says who that round was limited to (occupations,
  diploma, region, language and so on). Its cut-off applies only to applicants
  who meet those conditions. Several rows with the same date and stream are
  separate lists, not one. Never present a targeted round's cut-off as the
  stream's general cut-off.
- A past cut-off is history. Do not turn it into a chance of being invited or
  a forecast of the next round.
- Say the date of the latest round shown and the date the data was fetched.
  If `stale` is true, say the data may be out of date.
- If a row has `before_grid_effective_date: true`, say only that the round is
  dated before the effective date AnyCase records for the current grid
  edition (`grid.effective_date`); the scoring rules may or may not have been
  different then. Check the grid's disclaimer (in `score policies --json` or
  the evaluation result) before comparing, and do not tell the user the rules
  were different unless that disclaimer or the official source says so. If the
  grid date is unknown, say that instead of guessing.
