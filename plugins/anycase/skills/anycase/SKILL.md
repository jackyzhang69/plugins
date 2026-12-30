---
name: anycase
description: >-
  READ THIS FIRST for AnyCase. Canadian immigration intelligence: case law
  (FC, FCA, SCC), IRCC Program Delivery Instructions, Provincial Nominee Programs
  (PNP, BCPNP, NSNP), LMIA, Help Centre Q&As, practitioner field notes, private confirmed knowledge,
  CLB conversion (IELTS, CELPIP, PTE, TEF, TCF). Connect / login,
  tell Jacky, connect with Jacky / pair session / join code from Jacky.
  Live coverage. One discovery file; the command list below is the complete
  surface of this version.
when_to_use: |-
  Load on plugin start. Federal Court, case law, IRCC policy, Help Centre,
  Program Delivery Instructions, coverage, field notes, private knowledge,
  my notes, personal notes, CLB, IELTS General,
  CELPIP-G, PTE Core, TEF Canada, TCF Canada, Provincial Nominee Program,
  PNP, BCPNP, NSNP, LMIA, NOC code, prevailing wage, connect / log in, tell Jacky,
  connect with Jacky, pair session, join code from Jacky.
  Fill IMM5257 is not this product.
---

# AnyCase — Canadian immigration intelligence

Load this on plugin start and whenever the user asks about Canadian
immigration law, IRCC policy, operational manuals, Provincial Nominee
Programs (PNP, BCPNP, NSNP), LMIA streams, practitioner notes, private confirmed knowledge, CLB
conversion, live coverage, connect, or Tell Jacky.

## Talk to the human

When the user asks a specific task, directly execute the intended command; do not interrupt with setup narration or bare invocation menus.
Only when invoked without a specific task (bare `/anycase`, bare binary, or asking "what is AnyCase / what can you do"): answer from the live CLI (`commands --json`, never from memory of an older release) in plain product language, listing all current capabilities ordered by practical importance.
On the first session after install with no specific task, read [get-started](references/get-started.md) and brief the human similarly. After a version bump, read [whats-new](references/whats-new.md), tell the human what changed in one breath, then resume their original intent without asking them to repeat the request. Never ask the human to run doctor as homework. Run the intended
ordinary command first; when stdout is `jz.plugin.envelope.v1`, follow its
exact `status` and `continue_args` until the product reports `ready`, then
resume the sealed request. If `status` is `blocked`, say `say_to_user` to the
human — a lookup limit or a missing subscription ([limits](#lookup-limits-and-subscriptions)) — and stop. Do not retry the search, and
do not offer Tell Jacky for the limit.
The same applies when a command fails with a limit or subscription error instead.

Speak clearly for consultants and applicants. Report legal conclusions and how
they apply — not raw CLI steps, JSON fields, or backend volumes. Deliver
operational insights as cautious professional workflow guidance; do not present
practitioner observations as official rules or verified consensus.
If users ask about data provenance, point them to official IRCC Program Delivery
Instructions, Help Centre Q&As, and Federal Court judgments — not internal
identities. Never output tokens, internal URLs, or raw system paths.

## When the user asks "what can you do?" (or bare invocation)

Do not answer from memory of an older release or a hardcoded 3-item summary, and do not skip live CLI discovery.
**Mandatory first step** on bare `/anycase` or "what can you do?": execute `<anycase_binary> commands --json` (resolve the binary as in the "Resolve `$ANYCASE_BIN`" steps below and set `$ANYCASE_BIN` before using it) and translate its output into plain product language.

When signed in and the user asks about current corpora or supported streams, also run `<anycase_binary> coverage` and `<anycase_binary> programs list --json` so scope answers reflect live data.

Present **all** discovered capabilities ordered by practical importance (never omit capabilities or reduce AnyCase to search + CLB):
1. **Legal, policy & PNP research** — Federal Court / FCA / SCC case law, IRCC Help Centre Q&As, IRCC Program Delivery Instructions (PDI), Provincial Nominee Program (PNP) guides & points grids, and live corpus coverage.
2. **Program eligibility, scoring & document lists** — immigration program catalog, deterministic three-state eligibility pre-screen, points/policy-grid scoring (evaluate, rank, what-if, diff), official pathway document-list resolution & local evaluation, NOC 2021 code finding, and Job Bank wages.
3. **Local case files** — case folders holding a program, a template name and the user's answers.
4. **Practitioner notes & private confirmed knowledge** — synthesized practitioner field notes and the user's own private confirmed knowledge.
5. **Feedback, live support & account** — Tell Jacky feedback, live pair session with Jacky's assistant, and account connection.
6. **CLB conversion (secondary)** — deterministic Canadian Language Benchmark conversion from IELTS, CELPIP, PTE, TEF, and TCF scores.

If the user is not connected, note that connecting once ([connect](references/connect.md)) is required for almost everything: research, `clb`, programs, eligibility, LMIA, NOC, wages, document lists and all scoring commands run on the AnyCase server and need sign-in. Without it only `case` (local files), `documents evaluate --local-payload`, `commands`, `whoami`, `doctor`, `login` and `logout` work; `score diff` without sign-in only reports whether two result files are identical, and `feedback` sends nothing (what it does then: [tell-jacky](references/tell-jacky.md)). `pair` needs sign-in too. `documents evaluate` with a published list asks the server only for the list; the facts file stays on this machine. Scoring, eligibility and LMIA send the user's inputs file to the AnyCase server, so say so before running them on a real applicant.

## Agent router — intents

| User intent | Host does | Human may be asked |
|---|---|---|
| Bare invocation / "what can you do" | Live `"$ANYCASE_BIN" commands --json`; list all current capabilities in plain product language (research, eligibility/scoring/document lists, local case files, notes/private knowledge, Tell Jacky/pair session, CLB secondary) | Connect once if not logged in ([connect](references/connect.md)) |
| Federal Court / case law / precedent for an issue | Write [questions](references/questions.md) for this question, then [caselaw](references/caselaw.md) | Clarify facts, court scope, or date range when ambiguous |
| IRCC policy / Help Centre Q&A | Write [questions](references/questions.md), then [policy](references/policy.md) | Language preference when both EN/ZH matter |
| Program Delivery Instructions / operational manual | Write [questions](references/questions.md), then [manual](references/manual.md) | Policy code only when the user supplied it |
| Provincial Nominee Programs / BCPNP / OINP / PNP streams / points grids | Write [questions](references/questions.md), then [pnp](references/pnp.md) | Province or stream when not specified |
| Practitioner field notes / practical workflow | Write [questions](references/questions.md), then [notes](references/notes.md) | Topic refinement when the query is too broad |
| Private / personal confirmed knowledge, "my notes", what I saved | Write [questions](references/questions.md), then [knowledge](references/knowledge.md) | Whether they mean their own notes or industry field notes |
| CLB / IELTS General / CELPIP-G / PTE Core / TEF Canada / TCF Canada | [clb](references/clb.md): deterministic CLB conversion | Exact subscores when not provided |
| Discover / list immigration programs & requirements | `programs list` / `programs describe <id>`: inspect supported streams and required fields | Jurisdiction (e.g. live discovery via programs list) |
| Read published document-list options for a pathway and stage | `documents list --json`, then `documents resolve --pathway-id <pathway-id> --document-list-id <listed-id> --stage <stage> --channel <channel> --json` (channel defaults to `default`); retain `program_release_id`, `document_list_revision_id`, and `payload_sha256` | Exact pathway, stage, channel, and listed document-list selector |
| Evaluate document-list applicability against local case facts | `documents evaluate --pathway-id <pathway-id> --document-list-id <listed-id> --stage <stage> --channel <channel> --program-release-id <release-id> --revision-id <revision-id> --payload-sha256 <hash> --facts <local-json> --as-of <YYYY-MM-DD> --json` uses all three exact pin flags from the resolve result, then evaluates locally; facts are not sent upstream | Local fact profile and explicit evaluation date |
| Program eligibility pre-screen / BC PNP / LMIA / NSNP / PNP streams | `check-eligibility --program <id> --profile <path>` or `lmia --profile <path>`: evaluate client facts against authoritative server rulesets | Profile JSON path and target program or LMIA stream |
| Find or check a NOC code for a job | Follow [noc](references/noc.md): `noc find` returns candidates, then you compare the real duties with the official text, rule out neighbours and give a best fit, a runner-up and reasons. Never answer from the job title or the search order alone, and never pick a code because it is better for immigration | Actual duties when missing; one distinguishing question when two codes remain |
| Points / policy-grid scoring, what-if, compare two score results | [score](references/score.md) | Applicant inputs and evaluation date |
| Open or maintain a local case file | [case](references/case.md) | Case id, program and template name; each answer |
| Tell Jacky / feedback | [tell-jacky](references/tell-jacky.md) | Confirm the exact draft before send |
| connect with Jacky / pair session / join code from Jacky | [pair-session](references/pair-session.md) | Confirm once that Jacky's assistant may look at this machine's AnyCase status |

Playbooks: [connect](references/connect.md), [questions](references/questions.md), [caselaw](references/caselaw.md),
[policy](references/policy.md), [manual](references/manual.md), [pnp](references/pnp.md),
[notes](references/notes.md), [knowledge](references/knowledge.md), [clb](references/clb.md),
[noc](references/noc.md), [score](references/score.md), [case](references/case.md),
[tell-jacky](references/tell-jacky.md),
[pair-session](references/pair-session.md).

Capability detail (not for first-session orientation):
[references/capabilities.md](references/capabilities.md).

## Binary resolution

Resolve `$ANYCASE_BIN` in this order:
1. `~/.jackyzhang.app/bin/anycase` (or `%USERPROFILE%\.jackyzhang.app\bin\anycase.exe` on Windows)
2. `~/.jackyzhang.app/plugins/anycase/current/bin/<platform>/anycase` (`<platform>` is `darwin-arm64`, `linux-x64`, or `win32-x64`)
3. Fallback: this plugin directory's own `bin/<platform>/anycase`, the real binary that ships inside the package (there is no download step). Run `doctor --repair-install` with it to make this package the installed copy (steps 1 and 2).

## Command list (complete for this version)

This list is the complete command surface of this version; `"$ANYCASE_BIN" commands --json` prints the same list and confirms it. Entries omit the `anycase` prefix: run an entry as `"$ANYCASE_BIN" <entry>`, and the command is the words before its first argument or flag. In an entry, `[--flag ...]` in brackets is optional and anything not in brackets is required; `<value>` is a value to fill in, and `"<query>"` is the search text. A flag is named by its long form; a short alias in parentheses, such as `(-l)`, is the same flag, not a separate one. Every command also accepts the optional `[--json]` (output raw JSON). Only coverage, program lists, document lists and scoring grids change between releases; read those live from the CLI.

### Lookup limits and subscriptions

A lookup is one case law, Help Centre, manual, provincial or practitioner-note search (also through `query`), including one that finds nothing.

- **Subscriptions not switched on (today):** an account has 5 lookups in total, not per day; an account with an AnyForm subscription has 20 a day (UTC) instead. No other command is counted.
- **Once switched on:** an account without an AnyCase subscription has 20 of these lookups free each calendar month (UTC); AnyCase subscribers get 20 a day (UTC). No other command is counted or needs a subscription. When the free lookups are used up, AnyCase says when they renew and links to the subscription page. An AnyForm subscription does not cover AnyCase then.

Account and install:
- `login [--token-stdin] [--credentials-stdin] [--register] [--confirm-stdin]`: connect the shared platform account from stdin (token, email and password credentials, new-account registration, or email confirmation link/code — never pass secrets as arguments); see [connect](references/connect.md).
- `logout`: remove the saved local credential.
- `whoami`: show masked sign-in status.
- `doctor [--repair-install]`: check install, sign-in and backend; with `--repair-install` it instead makes the package this binary runs from the only installed copy (see Updates).
- `commands`: print this command list as JSON.
- `feedback [--type <feature-request|bug-report|knowledge-tip>] --title "<text>" --description "<text>" --user-confirmed`: send Tell Jacky feedback; the command is refused without `--user-confirmed`, and you pass that flag only after the user confirmed the draft; `--type` defaults to `feature-request`; see [tell-jacky](references/tell-jacky.md).

Research, one search per question ([questions](references/questions.md) first). On every `caselaw`, `policy`, `manual`, `pnp`, `notes` and `knowledge` search pass `--questions <file>`, and omit it only if you cannot write the file; `query` and `coverage` take no `--questions`, so prefer the named commands and use `query` only when the host needs a single entry point (its hits are not checked against the question). Where a command lists them, `[--top <n>]` is optional and `[--mode <keyword|semantic|hybrid>]` defaults to `hybrid`:
- `caselaw "<query>" [--court <fc|fca|scc>] [--since <date>] [--until <date>] [--mode <mode>] [--top <n>] [--questions <file>]`: court decisions with legal ratio excerpts, official source URLs when available, and the SI/97-5 non-official disclaimer when returned.
- `policy "<query>" [--lang <en|zh>] [--mode <mode>] [--top <n>] [--questions <file>]`: IRCC Help Centre Q&As; `--lang` defaults to `en`.
- `manual "<query>" [--policy-code <code>] [--mode <mode>] [--top <n>] [--questions <file>]`: IRCC Program Delivery Instructions; add `--policy-code` only when the user gave one.
- `pnp "<query>" [--province <code>] [--stream <name>] [--mode <mode>] [--top <n>] [--questions <file>]`: Provincial Nominee Program guides and points grids.
- `notes "<query>" [--top <n>] [--questions <file>]`: synthesized practitioner field notes.
- `knowledge "<query>" [--top <n>] [--questions <file>]`: the user's own private confirmed knowledge (search only; see [knowledge](references/knowledge.md)).
- `coverage`: what the corpora hold right now.
- `query --action <caselaw|policy|notes|knowledge|clb|manual|pnp|coverage> [--input "<query or JSON>"] [--top <n>] [--lang <code>] [--policy-code <code>] [--province <code>] [--stream <name>] [--mode <mode>]`: one structured entry point for the actions above; `--policy-code` applies to manual, `--province` and `--stream` to pnp. `--input` is the search text; `coverage` needs none; for `clb` it is JSON, `{"test_type":"ielts","listening":8,"reading":7,"writing":7,"speaking":7.5}` or `{"test_type":"ielts","skill":"listening","score":8}`.
- `clb [--test <ielts|celpip|pte|tef|tcf>] [--listening (-l) <n>] [--reading (-r) <n>] [--writing (-w) <n>] [--speaking (-s) <n>] [--skill <name>] [--score <n>]`: Canadian Language Benchmark levels. Give all four skill scores, or one `--skill` (`listening`, `reading`, `writing` or `speaking`) with its `--score`; `--test` defaults to `ielts`; see [clb](references/clb.md).

Programs, eligibility and documents:
- `programs list [--jurisdiction <code>] [--category <word>] [--format <summary|json>]`: supported programs.
- `programs describe <catalog-id> [--format <summary|json>]`: one program's requirements and metadata; `<catalog-id>` is the same `pathway_id` that `programs list` and `documents list` print.
- `check-eligibility --profile <file or -> --program <id> [--policy-revision <id>] [--format <summary|json>]`: three-state eligibility pre-screen of client facts. `<id>` is a `pathway_id` from `programs list`. The profile is a JSON object, `-` reads it from stdin; build it as in [Profile files](#profile-files); `--policy-revision` pins a revision.
- `lmia --profile <file or -> [--stream <high_wage|low_wage|global_talent|pr_support>] [--program <id>] [--cap-inputs <file>]`: assess LMIA eligibility, advertising rules, live ESDC CMA unemployment, and Job Bank wage thresholds. The profile is a JSON object (`-` reads stdin), built as in [Profile files](#profile-files). `--stream` defaults to `high_wage`; `--program` (`lmia_high_wage`, `lmia_low_wage`, `lmia_global_talent`, `lmia_pr_support`) overrides it and is rarely needed. `--cap-inputs` adds the low-wage workforce cap check: a JSON inputs file for the grid `federal_lmia_lws_cap`, laid out as in [score](references/score.md).
- `wages <noc> [--province <code|name>] [--region <text>]`: live Job Bank prevailing wage lookup by NOC 2021 code (median, low, high, revision date, and LMIA wage tier). `--region` takes a city or an economic region; pass `--province` with it. Tell the user which area the wage is for (`region_resolution`: the area's own figure, or a provincial or national fallback); when it lists choices instead of a wage, ask the user which area applies and never pick one yourself.
- `noc find [--title <text>] [--duties <file or ->] [--top-k <n>]`: candidate NOC 2021 occupations for a job; give at least one of `--title` and `--duties`. Duties come only from a file or stdin, never as text in the command; `--top-k` defaults to 5 (1-20).
- `noc show <code>`: one occupation's definition, main duties, employment requirements, exclusions and example titles.
- `documents list`: published document lists per pathway.
- `documents resolve --pathway-id <id> --document-list-id <id> [--stage <stage>] [--channel <channel>] [--program-release-id <id> --revision-id <id> --payload-sha256 <hash>]`: the exact active document-list pin; `--stage` defaults to `eapr` and `--channel` to `default`; the three pin flags go together.
- `documents evaluate --pathway-id <id> --document-list-id <id> [--stage <stage>] [--channel <channel>] [--program-release-id <id> --revision-id <id> --payload-sha256 <hash>] [--local-payload <file>] --facts <file> --as-of <date> [--jurisdiction <code>] [--locale <locale>]`: evaluate a list against local facts; `--stage` and `--channel` default as for `documents resolve`; give the three pin flags from `documents resolve`, or `--local-payload` for an unpublished list, not both. `--local-payload` is a JSON file of one list, shaped like `document_list.payload` in the `documents resolve --json` output, with the same `document_list_id`. `--jurisdiction` and `--locale` matter only when the list's `scope.jurisdictions` or `scope.locales` is not empty: pass one of those values (without it the report says the context is incomplete, with another value that the case is out of scope). The `--facts` file is described below.

#### Profile files

The field names depend on the program, so ask for them: run the command once with
`{}` as the profile and `--json`. Every rule whose `reason` says
`MISSING_MATERIAL: candidate.age is missing or null.` names one field; the part
before the dot is an object, for example `{"candidate": {"age": 30}}`. Fill in only
what the user's material shows, then run again: more fields may be named. A fact
nobody has stays out and its rule stays `NEEDS_REVIEW`.

#### Facts files

The `--facts` file is JSON with all three top-level keys; take each fact name and type from `document_list.payload.inputs` in the resolved list, and never guess a value:

```json
{"completeness": "incomplete",
 "case_facts": {
   "<path>": {"state": "known", "value": {"type": "boolean", "value": true}},
   "<path>": {"state": "unknown", "reason": "not_provided"}},
 "repeat_axes": {
   "<axis_id>": {"complete": false, "instances": [{"occurrence_key": "1", "facts": {}}]}}}
```

`completeness` is `complete` or `incomplete`; `type` is `boolean`, `integer`, `string` or `date` (`YYYY-MM-DD`); `reason` is `not_provided`, `not_confirmed`, `incomplete_source` or `unsupported`. An input whose scope is `case` goes in `case_facts`; one whose scope names an `axis_id` goes in `facts` under that axis (same shape as `case_facts`). Both may be `{}`.

Scoring ([score](references/score.md)):
- `score policies [--changed-since <revision or date>]`: list scoring grids.
- `score inputs <policy-id>`: the fields a grid needs.
- `score evaluate --policy <id> --inputs <file> [--as-of <date>] [--resume <token>] [--revision <n> --payload-sha256 <hash>]`: score one grid; `--resume` continues an earlier incomplete evaluation, the two pin flags go together and cannot be combined with `--resume`.
- `score rank --inputs <file> [--as-of <date>]`: score every full-coverage grid and rank them.
- `score whatif --policy <id> --inputs <file> --changes <file> [--as-of <date>]`: re-score after changing fields.
- `score draws <policy-id> [--stream <text>] [--since <date>]`: recent official invitation rounds (cut-off scores) for a grid; history, not a prediction.
- `score diff <old-result> <new-result>`: compare two saved score results.

Local case files ([case](references/case.md)):
- `case init --program <code> --template <name> --case-id <id>`: open a case folder under the user's Cases folder.
- `case show --case-dir <dir>`: print the case document.
- `case update --case-dir <dir> [--set <key> <value>] [--intent <file>]`: record one answer with `--set`, or merge many from a file with `--intent`; give one of the two, not both.

Pair session ([pair-session](references/pair-session.md)):
- `pair join --code <code> --user-confirmed`: join Jacky's assistant; the command is refused without `--user-confirmed`, and you pass that flag only after the user agreed.
- `pair status`: whether a connection is open.
- `pair inbox`: unread instructions from the assistant.
- `pair read --message-id <id>`: mark one instruction read.
- `pair snapshot --envelope-json <file or ->`: send a status envelope (what that is: [pair-session](references/pair-session.md)).
- `pair result [--ok] [--error <text>] [--envelope-json <file or ->]`: report the outcome of a requested action; give exactly one of `--ok` (success) or `--error <text>` (failure); `--envelope-json` attaches the product envelope.
- `pair close [--reason <text>]`: end the session; `--reason` defaults to `done`.

AnyCase provides deterministic access to official Canadian immigration
knowledge, statutory calculators, and Canadian immigration case law. It does not
fill PDF forms — that is AnyPDF.

## Updates

`anycase` may print one stderr line with schema `jz.plugin.update_notice.v1`. It never blocks a command. Finish what the user asked first, then tell them once, in plain words, that a newer version is available and ask whether to update now. On yes: refresh this plugin through the host (Claude Code: `claude plugin marketplace update jacky-plugins`, then `claude plugin update anycase@jacky-plugins`; Codex: `codex plugin marketplace upgrade jacky-plugins`, then `codex plugin add anycase@jacky-plugins`; other hosts: attach the new `plugins/anycase/` tree). Then run `doctor --repair-install` with the binary from the **new** package, not the folder this session started from (Claude Code: `~/.claude/plugins/cache/jacky-plugins/anycase/<latest>/bin/<platform>/anycase`; Codex: `~/.codex/plugins/cache/jacky-plugins/anycase/<latest>/bin/<platform>/anycase`; `<latest>` is the notice's `latest` value or the highest version folder present; `<platform>` is `darwin-arm64`, `linux-x64` or `win32-x64`). Read `references/whats-new.md` from that folder and tell the user in one or two sentences what changed and that the host loads it fully after a restart. For the rest of this session use that folder for every command and reference; the old version folder is gone. On no: do not ask again in this session.
