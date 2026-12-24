# AnyDoc assemble — host agent contract

AnyDoc organizes the final forms and supporting documents that the user intends
to submit to IRCC or another receiving institution. Its native reader inspects
every supported source first, extracts available page text, and records previews
and protection facts before the host makes semantic decisions. Consume that
batch evidence; do not reopen every normally readable document. Use the active
host's already-authorized vision/OCR only for scans or images with no usable
text, encrypted/unsupported content, XFA placeholder-only pages, or remaining
identity/meaning ambiguity. Never send customer material to a second model,
subagent, reviewer, feedback, telemetry, or another product. Never say a package
is ready to submit.

The binary does not classify documents or run OCR. The host records the semantic
decision and its evidence basis; AnyDoc then enforces exact source accounting,
person/claim consistency, and approval freshness.

Resolve `ANYDOC_BIN` once per session as described in [SKILL.md](../SKILL.md#live-cli-discovery-fail-closed): the canonical tree (`~/.jackyzhang.app/plugins/anydoc/current`, restored with `doctor --repair-install`), never an `anydoc` on PATH ahead of it.

Runtime data is `~/.jackyzhang.app/anydoc/`. Credentials are `~/.jackyzhang.app/token/user.json`. Never a second product token file.

## Talk to the human (mandatory)

When speaking to the person in the chat (not when writing tool args):

1. **Plain language.** Everyday words. Do not lead with flags, JSON, or file hashes.
2. **What / next, not how.** Say what you found and what they must confirm. Do not narrate every CLI flag.
3. **Major stages only.** inspect done → proposed packing list → waiting for their yes → files written → mechanical check done.
4. **They decide.** Names, page order, what to keep or drop, and whether the list is right. You never silently drop a file.
5. **JSON is for tools.** Translate results into one or two sentences. Never paste credentials.
6. **Forbidden claims.** Do not tell the user a package can be filed, that an application is complete, or that a required document is missing. If the Office converter is missing, say: export Word/Excel/PowerPoint to PDF first. If a file has macros or remote links, say: this version will not convert it. If an iPhone photo is HEIC, say: export JPEG or PNG first.

## Non-negotiable rules

1. **All packing goes through the AnyDoc CLI.** Do not copy files yourself to “help.”
2. **Workflow commands are only AnyDoc.** Do not resolve or execute another product's binary. (Looking up public guide ids with the AnyCase plugin is a separate request under that plugin's own skill: finish it before packing starts and give it no client files or facts. Without those ids, say a public guide cannot be looked up here.) Use only the active host's already-authorized reading/vision/OCR capability to understand files; do not delegate customer content to another model or agent.
3. **Login follows the chosen authority.** Inspect and an explicitly user-provided `manual_plan` stay offline. Resolving or changing a saved private model, or fetching a Public Guide, requires [connect](connect.md). If `token/user.json` already exists from any official plugin, do not ask them to log in again.
4. **Approve before assemble.** Unapproved plans are refused. A file added,
   removed, renamed, or replaced after approval invalidates the old approval.
5. **Plan must be fully expanded.** Concrete `from` / `to` / page lists. No “merge the important ones.”
6. **Encrypted, form, or signed PDFs:** copy or rename only. Do not split, merge, rotate, compress, normalize, or put them on a photo sheet.
7. **Do not ask the AnyDoc binary to OCR.** Use its native text first; read only
   unresolved scans visually in this primary session. Do not invent a subject,
   caption, category, exclusion reason, or condition result.
8. **No packing list without a named authority.** Use a confirmed private
   model, a user-provided private list, an explicitly selected public-only
   guide, or a complete plan the user directly specifies. Never derive a plan
   from filenames or folder layout.

## No plan without a named authority (hard gate)

Never write an assembly plan, a draft packing list, or a "starter" set of
actions until you hold one named authority the human can see. Plan v4 accepts
exactly four `authority.kind` values: `private_model`, `manual_private_list`,
`public_guide`, and `manual_plan`. There is no fifth:

1. **A confirmed private model** — `models resolve` returned `model_found` for
   one exact `case_type`. The plan's `authority.kind` is `private_model`.
2. **A user-provided private document list** — the user's explicit list of the
   deliverables they want. The plan's `authority.kind` is
   `manual_private_list`; its typed definition and digest stay local. AnyDoc
   may suggest saving a reusable model, but saving requires a separate explicit
   confirmation and never happens automatically.
3. **A Public Guide chosen for public-only use** — the human explicitly opts in
   with `--public-only-confirmed`. Name its exact pathway, stage and
   document list; the result pins the revision. The plan's `authority.kind` is `public_guide`.
   For `pilot_partial` status or incomplete/unknown evaluated scope, also get
   the human's explicit confirmation, passed to `guides evaluate` as
   `--partial-scope-acknowledged`. A Guide
   chosen for comparison does not become authority: the saved private model or
   unsaved private list remains the plan authority.
4. **A complete manual plan** — the user directly supplies or explicitly
   approves the outputs as the basis. The plan's `authority.kind` is
   `manual_plan`.

If none of the four applies, stop. Say plainly that you have no basis for a
packing list yet and ask for the user's document list or explicit choice. Do
not guess one, produce a provisional plan, or start work "so they can correct
it."

These are the only four Plan v4 authority kinds. A Public Guide is a plan
authority only after the human's explicit public-only opt-in; comparison alone
does not change the selected private authority. Tell the human which guide id
you used and whether it was selected for comparison or public-only planning.

An optional `official_case_specific` reference uses
`local-case:<relative-path>` to point to a regular file inside the case input
folder. AnyDoc checks that file and its SHA-256 on each validate, approve,
assemble, and verify. It stays outside `authority`, does not change Public Guide
facts, and is not itself an official public rule or proof that an account
requires anything. A typed `jz.anydoc.case_checklist_overlay.v1` can record
user-provided local slots and additional requests; synthetic fixtures must be
labelled synthetic. AnyDoc shows unresolved local items separately as
`case_specific_pending`. Unknown stays unresolved, and a local observation never
changes an official requirement's status or becomes `not_applicable`. The CLI
does not access an IRCC account or upload the local overlay. Its pinned SHA-256
is included in approval checks, so changing the source after approval refuses
assembly or verification until the user reviews and approves a new plan.

### Filenames and folders are not authority

A folder listing is not a document list. None of the following ever justifies an
action, a deliverable, an exclusion, a page order, an owner, or any statement
about completeness:

- a file's name, its extension, or words inside the name;
- folder names, subfolder structure, or nesting depth;
- alphabetical, numeric-prefix, or modified-time order;
- a previous `anydoc-output/vNNN` snapshot, or a folder copied back from one;
- a file being the only one of its apparent kind in the folder.

Treat all of it as a hint to show the human, never as a decision. Content
evidence decides subject and meaning; the named authority decides the
deliverable list.

### Check the private model first

For a model-bound case, identify one exact `case_type` and check the user's accountd-hosted private model:

```bash
"$ANYDOC_BIN" models resolve --case-type <exact-case-type> --json
```

Treat the returned state literally:

| State | Required host action |
|---|---|
| `model_found` | Show its name and revision. Use that exact model: copy the `model` object of this output unchanged into the plan as `authority.model`, and bind its `model_id`, `revision`, and `model_hash`. Only here may you say the work follows the user's saved habit. Do not Teach Me, and do not replace the model because this folder looks different. |
| `model_absent` | Ask for the user's document list. If they want it remembered for this case type, start **Teach Me** below; this is the only state that permits Teach Me. If they want it for this case only, use the list as `manual_private_list` and save nothing. |
| `model_unavailable` | Stop the model flow. Say the saved model cannot be checked now. Do not call it absent, do not Teach Me, and do not silently switch to another authority. |
| `model_invalid` | Stop. Say the saved model response failed validation. Do not use it or Teach Me. |
| exact case type is ambiguous | This is the host state `model_ambiguous`: show the concrete choices and ask the human. Do not guess and do not Teach Me. |

Model lookup errors never authorize automatic fallback to a manual plan, unsaved private list, or public guide. Stop and report the error. If the human then explicitly chooses a different available authority, make a new plan under its matching `authority.kind`; do not relabel the failed model path. A complete `manual_plan` remains available when the user directly supplies or approves it, independent of an automatic fallback.

## Teach Me (only after `model_absent`)

Preconditions. All of them, every time:

- You actually ran `models resolve` in this session and it returned the literal
  state `model_absent`. Never open Teach Me without that call.
- A non-zero exit, a timeout, a network or auth error, unparsable output, or any
  server error is **not** `model_absent`. Treat it as `model_unavailable` and
  stop the model flow.
- No other state starts Teach Me: not `model_found`, not `model_ambiguous`, not
  `model_invalid`, not `model_unavailable`. Not to "improve" a model that
  already resolved, not because the folder disagrees with it, and not because
  the user said "just learn it" — a model that exists changes only through
  [models](models.md).
- The teachable source is a document list the user provides, and nothing else. A
  finished package, an `anydoc-output` snapshot, a folder listing, or a Public
  Guide is not a teachable source.

Never ask the human to open, edit, or paste JSON. Never tell the human to run a command.
Drafts stay in host scratch and are deleted after save, a refusal, or a stop. Later
changes to a saved model use [models](models.md).

Then convert the list, show it, get confirmation, and save the abstract model —
in that order:

1. Ask for one representative **document list** from the same case type. Do not infer a reusable model from the current messy folder, a finished package, or a Public Guide alone.
2. Locally extract only the reusable structure: ordered final deliverables, what content each deliverable contains, which role needs it, and the named condition for when it applies.
3. Remove RCIC receipt/check marks, provided/missing status, customer names, file paths, current-case facts, role bindings, condition results, and execution actions. These never go to accountd.
4. In host scratch, build a strict `anydoc-assembly-model-v2` draft — the first required field is `"contract": "anydoc-assembly-model-v2"`, and the complete draft shape plus a minimal valid example are in [models](models.md#draft-json-the-only-accepted-shape) — and run `"$ANYDOC_BIN" models validate --model <scratch-draft.json> --json` offline. Explicitly choose `single|per_person`, the exact filename template, `shared|per_person` content ownership, and `case|subject` condition scope. Never hand that file to the human.
5. Show the **entire** model to the human in plain language: every ordered output filename pattern, included content, role, and named condition. Ask for explicit confirmation; partial summaries are not confirmation.
6. Only after that yes, run `"$ANYDOC_BIN" models save --model <scratch-draft.json> --user-confirmed --json`. The plan needs the whole saved model: read it back with `models resolve` as in the table above. Then tell the human in one plain sentence that the model is saved and which revision it is, then delete scratch. Later full replacements and forget follow [models](models.md).

The saved asset is an abstract model, never a case record. Do not upload the document list itself or any client document.

## End-to-end

Work inside the user’s folder. Keep all local intermediate artifacts (`document-map.json`,
`assembly-plan.json`, `approval-receipt.json`, and `scratch/`) inside the `work_dir`
returned by `inspect` (under `~/.jackyzhang.app/anydoc/workspaces/<key>/`), never inside
the client folder. Default `output_dir` to `suggested_output_dir` from `inspect`:
`<input>/anydoc-output` first, then `anydoc-output-2`, `anydoc-output-3`, and so on
(legacy `anydoc-output/v001` stays supported; allowed forms are in
[plan-v4](plan-v4.md#root-fields)). Never overwrite a delivered folder or alter
the user's originals.

### Source paths and roots

- `--input` selects an existing local directory and may be absolute. With it,
  write `"input_root": "."` unless deliberately selecting a child directory.
  A child `input_root` is relative to `--input` and must stay inside it after
  resolving filesystem links.
- Without `--input`, `input_root` is relative to the **plan file's directory**,
  not the shell cwd or workspace. Always pass `--input <input>` with
  `"input_root": "."` when the plan lives in `work_dir`. Never use `..` to
  reach out of the plan directory.
- Every action `from`, photo item source, exclusion `from`, and exclusion
  `related_source` is relative to that resolved source root. Use the literal
  `path` reported by `inspect`, with `/` separators on every platform:
  `"from": "资料/Passport scan.pdf"`, not `/Users/.../Passport scan.pdf`,
  `C:\\Users\\...`, or a UNC share. Native Windows relative backslashes are
  accepted on Windows, but are literal filename characters on macOS/Linux.
- Spaces, Chinese text, and literal `%` sequences are not URL-encoded.
  Do not expand `~` or pass `file://` URIs in plan paths. Do not add leading
  or trailing whitespace. Filesystem-equivalent case/Unicode spellings and
  harmless `./` or repeated separators resolve to the actual inventory entry;
  they do not permit nonexistent aliases on a case-sensitive disk. Use one
  spelling per file across all actions and `action_mappings`; two spellings of
  the same file are refused so per-person reuse checks stay exact.
- Symlinks inside the source tree remain refused. Download iCloud/OneDrive
  files locally first; AnyDoc does not hydrate placeholders or guess another
  file when a provider/read fails.

For `path_traversal` or `invalid_path`, keep the selected root and replace the
source with its relative inspection path; never broaden the root just to bypass
a refusal. For `source_not_found`, inspect that same root again and correct the
source spelling or base. `io` means a filesystem/provider/permission error,
not proof the source is absent. These errors do not authorize dropping a file.


```bash
"$ANYDOC_BIN" doctor --json
"$ANYDOC_BIN" inspect --input /absolute/folder --json
```

Read the inspection JSON first. For a page with usable native text, use that
evidence directly. Open/render only unresolved pages (`render-page`, or
`extract-existing-text` for one page's full text layer). For every per-person
source, record the stable local `person_id` actually supported by the content
and `subject_evidence=native_text|host_vision_ocr|user_confirmed`. A filename is
not proof of ownership. Office text produced through the sandboxed converter is
reported as converted native evidence with the converter identity. Conversion
failure stays unreadable/pending; it never becomes permission to exclude.

Write `document-map.json` (`generated_by=host_agent`) with summaries, suggested
splits, and observed subjects. It is your own working note: AnyDoc never reads it,
so it has no required structure. For new plans, write a fully expanded Plan v4.
Plan v3 is a historical format that remains readable for existing
`private_model` and `manual_plan` plans; it cannot carry `public_guide` or
`manual_private_list` authority or Plan v4 Public Guide context.

In Plan v4, `authority.kind` is exactly one of the four values listed above.
For `private_model`, embed the complete validated v2 model plus local `people`,
scoped `condition_results`, `scope`, and `action_mappings`. Each source mapping
binds pages to one model claim and, for per-person claims, records both
`subject_person_id` and the host's `observed_subject_person_id`. For
`manual_private_list`, include the locally typed list and its digest. For
`public_guide`, include the pinned evaluation context and any explicit
acknowledgment required by status/scope. For `manual_plan`, use only outputs
the user directly supplied or approved.

For the exact Plan v4 field tables, digest rules, and complete authority examples,
see the [Plan v4 contract](plan-v4.md#plan-v4-contract).

Plan v4 also has required `excluded_sources[]`. Actions are the included set;
anything else currently in the folder is pending unless it appears in this
explicit exclusion list or is reported as deterministic OS metadata. Reasons
are only `information_collection`, `superseded_editable_source`, `duplicate`,
or `user_excluded`:

- **Client intake questionnaires never reach an assembly output, in any
  format.** Reason `information_collection`, no `related_source`. The class is
  intake and information-collection material: intake forms, client information
  sheets, data-collection worksheets, checklists, internal notes, and working
  drafts. Format is irrelevant — PDF, a filled-in PDF form, DOC/DOCX, XLSX,
  PPTX, RTF, ODT, a photo or scan of a completed paper questionnaire, an
  exported email or chat, anything else. Form fields, a signature, an
  official-looking layout, or an official-looking filename never promote intake
  material into a deliverable. Excluded means excluded from every output: never
  an action target, never a page inside a merged or combined PDF, never a
  photo-sheet item, never renamed into a deliverable filename. Set `evidence` to
  what you actually used — `native_text` for readable PDF/Office (the binary
  refuses that claim when there is no usable native text, and always refuses it
  for an image), `host_vision_ocr` for a scan or photo you read in this session,
  `user_confirmed` when the user identified the file. Unreadable stays pending;
  it never becomes permission to exclude. Only an explicit per-file request from
  the user includes one, and you then say in plain language that it is
  collection material, not a submission document.
- An editable Office source for an already-final PDF is excluded by default
  only when it points to that included final PDF and the evidence basis is
  recorded. A flattened or wet signature is valid evidence; a digital-signature
  field is not required.
- Exact duplicates must have identical SHA-256 and point directly to the
  included canonical source.
- `user_excluded` requires the user's explicit confirmation.

If the user specifically asks to include one of these files, put it in an
action instead; included and excluded can never overlap. Exclusion never
deletes, moves, or edits the original and never claims legal irrelevance.

For `private_model`, every produced action unit is mapped exactly once. The
compiler checks exact output count/name, per-person conditions, role
cardinality, subject identity, claim ownership, and cross-person reuse.
Uncollected model material is `model pending`, not an invalid case: validate/show
may succeed while it is pending; `scope=selected` can finish one known person's
output without pretending absent materials were collected. A file that is
actually present but neither included nor excluded is separately `source
pending` and always blocks approval. Plan v1/v2 is rejected and regenerated,
never silently upgraded.

### Show the whole model before the yes

This applies to every saved model, whatever its size or case type.

- **"Assemble by the model" means the whole model.** When the user asks for the
  complete or whole model, write `authority.scope` as `{"kind":"all"}`. Use
  `selected` only when the user explicitly names the part they want; then finish
  exactly that part without waiting for the rest.
- **Report the whole model, not only this batch.** Before asking for the yes on
  any `private_model` plan, read `model_coverage` from `plan show` and tell the
  human in one short block: how many deliverables the model has
  (`model_deliverables`), how many this batch writes (`planned_deliverables`),
  and every `not_planned` output with its reason in plain words. A count such as
  "10 of 10 checked" describes this batch only; never present it as the model.
- **Name material that is present but left out.** For each `not_planned` output,
  check the inspection and document map. If the folder already holds related
  material, list that output as "has material, not in this batch" and say why.
  Material that covers only one of several expected items is still listed.
- **Same kind is not the same file.** Judge duplicates by content and by the
  period or scope each file covers. Statements for different months, or
  different items of one kind, complement each other and are all listed. The
  `duplicate` exclusion stays reserved for byte-identical files.
- **"Not this time" is a deferral, not a decision.** When the user holds a file
  or an output back for now, record it as deferred for this batch only: the file
  is `user_excluded`, the output stays outside this batch's `selected` scope,
  and the summary says "deferred this batch". Never record a deferral as a
  condition result, and never describe it as not needed or not applicable. Its
  applicability stays open; raise it again in the next batch.

```bash
"$ANYDOC_BIN" plan validate --input /absolute/folder --plan /absolute/assembly-plan.json --json
"$ANYDOC_BIN" plan show --input /absolute/folder --plan /absolute/assembly-plan.json --json
```

Show the human the packing list in plain language, including estimated pages/size when the tool gave numbers, and `unknown` when it did not. Wait for an explicit yes.

```bash
"$ANYDOC_BIN" plan approve --input /absolute/folder --plan /absolute/assembly-plan.json --receipt /absolute/approval-receipt.json --json
"$ANYDOC_BIN" assemble --input /absolute/folder --plan /absolute/assembly-plan.json --receipt /absolute/approval-receipt.json --json
"$ANYDOC_BIN" verify --input /absolute/folder --plan /absolute/assembly-plan.json --receipt /absolute/approval-receipt.json --json
```

If assemble was interrupted: `resume --input …`.

### Scratch files and cleanup after delivery

Put every throwaway file you create for this case under `<work_dir>/scratch/`
(inside the `work_dir` returned by `inspect`) and nowhere in the client folder:
OCR text, rendered review images, and superseded plan or map drafts. Packing-model
drafts are the exception: they go where [models](models.md) says.

After verify passes and you have told the human the result, run
`clean --input …` once. It wipes the entire temporary `work_dir` and any
staging files, leaving zero intermediate files in either the client folder or
the local runtime workspace. Abandoned workspaces auto-expire after 7 days;
tiny hash-only output history stays separate and auto-expires after 90 days.
Sources and all delivered `anydoc-output*` folders are preserved. Do not clean
while verify has not passed or the human is still reviewing pages.
Re-inspection skips AnyDoc output roots and flags copied-back prior outputs.

## Plan actions this version can execute

| op | Meaning |
|---|---|
| `copy` / `rename` / `copy_and_rename` | Preserve bytes into a new flat output folder such as `anydoc-output` (legacy `anydoc-output/v001` stays supported) |
| `select_pdf_pages` / `split_pdf` / `merge_pdf` / `reorder_pages` / `rotate_pages` | Unencrypted, unsigned, non-form PDFs only |
| `image_to_pdf` | JPEG, PNG, WebP, TIFF. JPEG is not recompressed. HEIC is refused |
| `office_to_pdf` | DOC, DOCX, RTF, XLSX, PPTX, ODT when the Office converter is present. Macros and remote links are refused. Encrypted Office is copy-only. No text-reflow fallback. |
| `compress_to_explicit_budget` | Unencrypted, unsigned, non-form PDFs only. Requires `max_bytes`. Optional `clarity_tier`: `clarity_priority` (default), `balanced`, or `max_shrink`. No unlimited tier. Rewrites embedded rasters using the longest edge (the longer of width and height) plus JPEG quality, and never crosses that tier's floor (clarity_priority: longest edge ≥ 1280 / JPEG ≥ 70; balanced: ≥ 768 / ≥ 55; max_shrink: ≥ 512 / ≥ 40). Already under the budget is copied as-is. Before approval, read `expected_quality_loss` and say that worst case. If the floor is reached but the size is met, `delivery_status` is `at_clarity_floor` (`clarity_floor_reached`). If the floor file is still over the budget, deliver it with `delivery_status` `over_budget_at_floor` (`compress_floor_over_budget`) and do not split. |
| `normalize_page_size` | Unencrypted, unsigned, non-form PDFs only. Requires `width_pt` and `height_pt`, or `paper` (`letter` = 612×792, `a4` = 595.28×841.89). Fits each page into that box, keeps aspect ratio, letterbox, no crop, no auto-rotate. |
| `render_photo_document` | Photo sheet. `layout` is 1, 2, or 4 cells; extra photos wrap to the next page with the same grid. `fit` is `fit` only (keep aspect ratio, letterbox, no crop). Order and captions as written. Caption overflow is a preview warning; it does not change the approved cell count. JPEG/PNG/WebP/TIFF. HEIC is refused. PDFs are not photo items. Same approve hash as any other action. |

`constraints.max_file_bytes` is required, and AnyDoc never supplies a number of its own. Cite the byte cap the portal or guide states, or write `null` to record that no cap is cited; a plan without the key is refused as `missing_max_file_bytes`. With a cited cap, a result over it fails unless the overage came from `compress_to_explicit_budget` (then it is a warning, not a hard stop). With `null`, no output size limit is checked and every preview says so. Compression defaults to `clarity_tier: clarity_priority`. Before the user approves, show `expected_quality_loss` (worst-case longest edge and JPEG quality for the selected tier). Never cross that floor to chase size, and never offer a no-floor mode. After assemble or verify, read `delivery_status`. `complete` means the size was met above the floor. `at_clarity_floor` means the size was met only at the floor (`clarity_floor_reached`) — say the floor numbers. `over_budget_at_floor` means the floor file is still too big (`compress_floor_over_budget`): the file is delivered, but this is not an ordinary ready-to-submit result. The user chooses whether to split it, drop content, lower the tier, or accept the portal's size risk. `over_budget` means a cited cap was still missed without stopping on the floor; same decision. Do not report a floor hit or an over-budget delivery as quiet success.

## Honesty table (say this to the human)

| Situation | What to say |
|---|---|
| Word / Excel / PowerPoint | This version can convert Office to PDF when the converter is installed. Files with macros or remote links are refused. Encrypted Office is copied as-is. If the converter is missing, export PDF yourself. |
| HEIC photo | This version cannot convert HEIC. Export JPEG or PNG first. |
| Encrypted official PDF | It will be copied as-is. It will not be split. |
| Client intake questionnaire (any format) | This is how their information was collected, so it stays out of the package — PDF, Word, Excel, or a photo of the paper form makes no difference. Tell me explicitly if you want it in anyway. |
| No document list yet | I have no basis for a packing list. Give me your document list for this case type, or let me check your saved model. I will not guess one from the file names. |
| File over a portal size | Compression runs only when the packing list names an explicit byte budget and a clarity tier (default: clarity priority). Before it runs, say the worst-case longest-edge and JPEG-quality floor. AnyDoc will not go below that floor to hit the size. If the floor file is still too big, you get that file and a status that is not a normal success — you decide whether to split it, drop content, pick a smaller tier, or accept the portal's risk. |
| Scan / photo, no text | You must inspect it with the active host's authorized vision/OCR in this primary session. The AnyDoc binary does not read the picture, and customer content cannot go to another agent/model. |
| Relationship photos | The packing list names the order, captions, and 1/2/4 grid. The tool fits each photo in its cell and does not crop or invent captions. If a caption is too long, that is a warning — the grid stays as approved. |
| Verify ok | The pack matches the approved list. That is not permission to file anything. |

## Self-intro

- Inspect a messy folder of PDFs, photos, and Office files.
- It plans nothing until there is one of the four named authorities above. File
  and folder names are never the list.
- You and the user choose names, order, and what to keep.
- After you approve the list, AnyDoc builds a new folder of copies and assembled PDFs.
- Explicit manual plans are offline-capable. Saved private models are accountd-hosted and require `references/connect.md` to resolve. Not a lawyer. Not a form filler.
