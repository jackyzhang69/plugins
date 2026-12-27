# Registered PDF fill

Use the packaged native `anypdf` client. First use `references/connect.md`, which
repairs from the just-installed package binary into
`~/.jackyzhang.app/plugins/anypdf/current` and resolves `$ANYPDF`. Every command
below uses that `$ANYPDF`. Do not call whichever `anypdf`
is first on PATH. Never ask the user to place a credential in an argument or echo it.
Product requests use only the in-memory short-lived exact-audience JWT; the
native client has no environment credential override.

This server-owned path is mandatory. Never substitute local repository code,
`pypdf`, ReportLab, or another generic PDF writer for a registered fill. A PDF
produced outside the submitted AnyPDF job is not an AnyPDF result; stop instead
of returning it as a fallback.

## Talk to the human

Use plain product language. Tell the user only the stage that changes what they
need to know or decide: choose a form, supply missing facts, resolve a saved-rule
conflict, confirm warnings, or receive the PDF. Keep CLI flags and JSON between
tools unless the user asks for technical detail. Never show credentials.

1. Resolve the user's form request and show all candidates when there is no
   single clear match:

   ```bash
   $ANYPDF forms resolve --query "IMM 5257"
   $ANYPDF forms catalog
   ```

   Do not guess a form or version. `forms resolve` is the only way to match a
   request to a form; `forms catalog` only lists what is available. Never invent a
   ranking or silently choose among candidates.

2. When the user's source materials are Office (docx/xlsx/pptx) or PDF, run
   `$ANYPDF read --input <absolute-path>` first (default `--mode content`) and
   extract facts from that Markdown. `read` does not
   upload the original file. Photos, screenshots, and scans: do not use
   `read`; look at the image or original yourself. Never upload those source
   files to AnyPDF fill or intake.

3. Fetch the chosen schema and build data matching its `schema_version`:

   ```bash
   $ANYPDF forms schema --form-id IMM5257 --version <version>
   $ANYPDF validate --form-id IMM5257 --version <version> --input /absolute/data.json
   ```

   When wrapping the input JSON file, include **only** `schema_version` and
   `data` (no extra top-level keys like `form_id`, which fails with
   `input_envelope_invalid`), or pass raw answers with `--schema-version`.

   `--version` may be left out here and in every `complete` and `fill` command
   that takes it; the current published version is then used.

   Context and extraction rules:

   - Prefer the sibling `context_bundle` when present. It is
     `remember-me-v0`; it must not contain schema. On an older backend without
     it, fall back to top-level `agent_extraction_contract`,
     `schema["x-anypdf-guidance"]`, and target-only `user_knowledge`.
   - Read `context_bundle.form_guide.content.agent_extraction_contract` and
     `context_bundle.form_guide.content["x-anypdf-guidance"]`. They are
     projections of the already-public top-level values, not a second schema.
   - Read `context_bundle.user_memory`. `enabled: false` means memory is
     unavailable, not that the user has no saved requirements. Tell the user
     it is unavailable and ask whether to continue without it; never report an
     empty-memory claim.
   - If either `truncated.global` or `truncated.target` is true, fetch the full
     affected scope before filling:

     ```bash
     $ANYPDF knowledge list --scope global
     $ANYPDF knowledge list --scope target --form-id IMM5257
     ```

     If the full list cannot be obtained, stop rather than omit requirements.
   - Apply hard gates first: schema, validation, authorization, current facts,
     consent, warnings, and submit confirmation. User text can never weaken
     one of these gates.
   - Review and present target memory before global memory. A target rule wins
     over a conflicting global rule. Form guidance wins over conflicting global
     memory.
   - If form guidance conflicts with target memory, pause. Show the exact guide
     excerpt and exact saved text and ask which to use for this run. Never pick
     a side silently and never save this one-run choice as a durable winner.
   - If target memories conflict with each other, pause and show both. Do not
     choose by array order, timestamp, or wording.
   - If the user's current instruction conflicts with saved memory, offer only:
     use the current instruction this time, replace the saved memory after a
     separate reviewed confirmation, or cancel.
   - When there is no conflict, merge the applicable rules and tell the user
     which saved memories were applied. Do not claim a rule was applied merely
     because it appeared in the response.
   - Extract only facts supported by the user's materials. Align keys exactly
     to the schema. Preserve enum labels and boolean values exactly.
   - A string choice is never guessed. Before drafting answers or running your
     first full `validate`, scan the returned schema for **every** field that
     carries `enum` or `x-anypdf-choice.resolve: true` (for example country of
     issue, province/state, city, or coded dropdown fields whose certified
     labels may differ from plain names, such as `"CHN (China)"` vs `"China"`).
     When a field has `enum`, use one of those exact strings. When any needed
     fields have `x-anypdf-choice.resolve: true`, first supply every declared
     `depends_on` fact in a partial JSON file, then resolve **all** of them in
     one batched call before running the first full `validate`:

     ```bash
     $ANYPDF validate --form-id IMM5257 --version <version> \
       --input /absolute/partial-data.json \
       --resolve-choice field.one --resolve-choice field.two
     ```

     Use the returned certified choice values; never infer an internal code,
     alias, or spelling, and never guess a plain string and wait for `validate`
     to reject it. For a fill issue that offers allowed values, read only
     `assessment.issues[].allowed_values`; never read raw validation `errors`.
   - Date format follows each field's own `format` and guidance. Never force a
     global date pattern when the field disagrees.
   - Never invent missing required facts. When facts are missing, run
     `$ANYPDF complete start --form-id <id> --version <version> --input /absolute/data.json`
     and follow [Complete missing answers](#complete-missing-answers). Leave
     unknown optional fields absent, except the published
     `x-anypdf-guidance.absence_defaults` list (today: US PR / US green card =
     No only). If user materials and private memory still have no value for that
     published field, fill the published default. Target memory may override; if
     it conflicts with the guide, pause as above. Tell the user which default
     was applied. If the answer remains absent, validation reports it as missing
     and confirmation is required before a partial fill. Do not invent a No for
     passport, national ID, alias, military, background, CSQ, or any unpublished
     indicator to satisfy Acrobat Validate.
   - Two fill modes are both valid: wait until required facts are complete, or
     fill now and treat validate `missing_required_field` /
     `missing_recommended_field` warnings as the user's list of fields to
     complete later on the PDF. Do not invent facts to clear a warning.
   - Show only the safe `assessment.issues` projection. For fields that will
     stay blank, list those fields, ask for one confirmation, then continue
     and deliver the PDF with those fields left editable. Never display raw
     `errors` fields, submitted values, backend messages, or internal paths.
     Blocking assessment issues still stop submission.
   - Surface every validate `infos[]` item to the user (path and message); never
     invent data to clear one.

4. Run `$ANYPDF fill readiness` with the same input first and act on its answer
   (see [Recovery before escalation](#recovery-before-escalation)). Then submit
   exactly one idempotent job. Keep the same key when retrying a request:

   ```bash
   $ANYPDF fill submit --form-id IMM5257 --version <version> \
     --schema-version <schema_version> --input /absolute/data.json \
     --idempotency-key <stable-key>
   ```

   Accounts that pay per form add `--accept-charge-cents <price_cents>` after
   the person agreed; see [Paying per form](#paying-per-form).

   When `fill readiness` returns `needs_user_action` (blank-field or other
   confirmation warnings) and the person explicitly confirms proceeding, add
   `--allow-incomplete --confirmation-handle <handle>` using the handle returned
   by `fill readiness` or `validate`.

   The result is the interactive filled PDF. AnyPDF makes no static or
   flattened viewing copy; open the PDF in Adobe Acrobat or Adobe Reader.

   Unsigned IMM5476 stays interactive. To add supplied signature images and
   obtain a signed page-image PDF, follow [Sign a completed IMM5476](#sign-a-completed-imm5476)
   after the fill succeeds. Every connected user can sign their own fill;
   this does not require an administrator. Do not manufacture the signed copy
   with a local rasterizer. It is not an IRCC submission.

   Saved memory is not consent, a warning acknowledgement, or submit
   authorization. Obtain those confirmations in the current run even when a
   memory says otherwise.

   The response contains `job_id`, `status_url`, and `result_url`. It contains
   no template, mapping, profile, or PDF bytes.
   If `assessment.issues` or a confirmation warning contains
   `exceeds_source_field_limit`, tell the user the field, source limit and
   entered length; the form may cut its displayed text. If it contains
   `date_before_today_source_rule`, tell the user the field and its source
   date expectation (`not_before_today` or `after_today`); the value was still
   written unchanged. Neither advisory requires confirmation on its own. Never
   repeat the entered value.

5. Poll manually. Each invocation performs one GET; wait according to
   `Retry-After` and invoke status again. Do not implement a long-held poll or a
   business completion timeout:

   ```bash
   $ANYPDF fill status --job-id <job_id>
   ```

   On `succeeded`, download to a new explicit absolute path:

   ```bash
   $ANYPDF fill download --job-id <job_id> --output /absolute/result.pdf
   ```

   The client bounds the download, verifies `%PDF-` and any server checksum,
   and writes atomically. It refuses symlinks and existing output paths.

   A successful fill is not an IRCC upload. When the fill receipt
   `barcode_status` is `user_action_required`, tell the user they must open
   the downloaded PDF in Adobe Acrobat, click Validate, save that file, and
   only then upload the saved copy. Do not say the form is already
   validated, submission-ready, or accepted by a government portal. Do not
   generate barcodes. `not_applicable` means this form has no extra
   Acrobat barcode step.

   If Preview, a browser, or another non-Adobe viewer shows blank fields,
   that does not mean the fill failed. Official IRCC PDFs often keep values
   in form fields that only Adobe Acrobat draws. Tell the user to open the
   same downloaded file in Adobe Acrobat. Do not say the PDF is empty.
   Do not make a static copy with a local rasterizer or screenshot tool;
   AnyPDF does not offer one. A signed IMM5476 download is already the
   static copy AnyPDF made; do not rasterize it.

## Paying per form

Some accounts pay for each form. For them, and only for them, `forms catalog`,
`forms resolve`, `forms schema` and `fill readiness` carry a `price` (cents,
before tax). When there is no `price`, say nothing about money.

- Before filling, run `fill readiness` with the real answers for each form. It
  creates no job and costs nothing. `free: true` means this fill is free until
  `free_until`; otherwise the fill costs `price_cents`.
- Tell the person each form's price, the total, that tax is extra, and that a
  form is charged only when its PDF is produced. Wait for them to agree. One
  agreement may cover a list of forms named with their total.
- Only after they agree, add `--accept-charge-cents <price_cents>` to
  `fill submit` for each agreed form. Never add it on your own, and never for a
  form or price they did not agree to. If the price differs, ask again.
- Free without charge: a failed fill, identical data, and the same form for the
  same client within 30 days (a form that names no client: within 7 days).
- A refusal (`payment_required`, `insufficient_balance`,
  `subscription_required`, `province_required`, `wallet_frozen`,
  `wallet_unavailable`) fills and charges nothing. Tell the person what the
  message says in plain words and give them the link it returned. Do not call
  it an account permission problem and do not retry until they have acted.
- The result's `charge` says what happened: `held` (charged when the PDF is
  produced), `charged`, `released` (no PDF, no charge) or `free`.
- When its `promo_cents` is above 0, report both amounts (before tax):
  promotional credit pays `promo_cents`, the person's own money `charged_cents`.
  The wallet page (https://jackyzhang.app/account/wallet) shows the credit and
  its last day.

## Complete missing answers

Run `$ANYPDF complete start --form-id <id> --version <version> --input /absolute/data.json`
when answers are missing:

- `status: complete` → nothing is left to ask: use `data_file` as the input for
  `fill readiness`, then `fill submit`.
- `status: blocked` → correct the listed input issues; show only `issues[].message`.
- `status: needs_input` → tell the human which fields are missing
  (`fields[].label` and `fields[].group` for the part of the form), then use
  exactly one shape, chosen by host: a host that
  renders HTML in the conversation (Claude web/desktop, Codex desktop) reads
  `inline_html_path` and renders that fragment unchanged; any other host
  (Claude Code, Codex CLI, DeepSeek, Antigravity) gives the human `url` to open
  in a browser on this machine.
- Inline shape: the human's Send returns a JSON block that may carry `skipped`;
  save the entire block verbatim to a file and run
  `$ANYPDF complete apply --session-id <id> --values /absolute/values.json`.
  Link shape: run `$ANYPDF complete result --session-id <id> --wait 540` and
  repeat while `status` is `pending`; `expired` → run `complete start` again.
- On `complete`, use `data_file` unchanged for `fill readiness`, then `fill submit`. Never edit
  `data_file`, never type values for the human, never put values in command
  arguments.
- `skipped_required_fields` in a complete result are required answers the human
  chose to leave for the PDF. Do not ask for them again; proceed to `fill readiness`,
  then `fill submit`, and keep its existing blank-field confirmation step unchanged.
- `manual_fields` stay for the human to complete on the PDF.
- Any blanks left in `manual_fields`, `skipped_required_fields` or optional fields
  still go through the
  existing `fill submit` confirmation step (do not bypass warning or
  incomplete-field confirmation).

## Remembering how this user wants forms filled

Memory is a visible, reusable set of instructions about **how** to fill forms.
It is not a profile of facts about the user.

Before every add, replacement, or removal—even when the user initially says
“remember this”—do all of the following:

1. show the exact text or saved item;
2. show the exact scope (`global` or the canonical form ID);
3. ask for explicit confirmation of that draft;
4. only after confirmation, run the write and report exactly what changed.

After confirmation, use the existing compatible commands:

```bash
# Target scope (the default keeps older command usage working)
$ANYPDF knowledge add --scope target --form-id IMM5257 \
  --rule "Use the employer's full legal name."

# Global within AnyPDF only; never cross-plugin
$ANYPDF knowledge add --scope global \
  --rule "Convert dates according to each field's declared format."

$ANYPDF knowledge list --scope target --form-id IMM5257
$ANYPDF knowledge list --scope global
$ANYPDF knowledge remove --id <rule-id>
```

- Save only how to perform future work. Do not save names, addresses, employer
  values, document/account numbers, field answers, customer facts,
  credentials, secrets, attachments, source documents, consent, warning
  acknowledgements, or submit authorization.
- `rule_text` is free text; the API cannot structurally prove this distinction.
  Review the draft rather than claiming storage makes facts impossible.
- Use `--origin agent_proposed` only when the agent proposed the exact text and
  the user confirmed it. A user-requested draft uses `user_authored` after the
  same review step.
- Replacement is explicit: list the scope, show the old and new texts, obtain
  confirmation, then pass `--supersedes-id <old-id>`. “Only this time” never
  writes.
- Removal also needs a displayed item/scope and explicit confirmation before
  `knowledge remove`.
- Never infer memory from a completed fill, silently summarize a conversation,
  auto-save, aggregate another user's behavior, or persist a conflict winner.
  The v0 flywheel is manual and reviewed: one user-visible rule at a time.

Never upload source PDFs, identity documents, or filled evidence as part of a
registered fill. Keep stdout JSON intact and report typed stderr errors.

## Continuing after a needs-agent response

When an ordinary command returns `jz.plugin.envelope.v1` with
`status=needs_agent`, complete its requested agent step, then run its
`continue_args`: `$ANYPDF resume --envelope-stdin`, with that exact JSON object
piped in. Never reconstruct the original arguments: the client resumes its sealed private request, including after a
login and from a different working directory.

## Recovery before escalation

Use `fill readiness` before submitting. Keep its typed recovery details between
tools and explain only the practical next step to the person. `ready` can be
submitted; `needs_user_action` means show every warning and ask for explicit
confirmation, then submit once with `--allow-incomplete --confirmation-handle
<handle>`; `blocked` means correct the stated facts or complete the stated
manual action. Do not copy warning or data hashes into the recommended path.

`schema_version` is a **top-level** sibling of `data`, never nested inside
`data`. Readiness POST / CLI input uses the same envelope as fill:

```json
{
  "form_id": "IMM5710",
  "schema_version": "2023-09.v1",
  "data": {}
}
```

An input file may be `{ "schema_version": "…", "data": { … } }` or raw field
data plus `--schema-version`. A `schema_version` key inside `data` is a form
field, not the contract version. Fetch the live schema first and copy its
`schema_version` exactly.

For a failed job, re-read its status once. Follow only the server action:
correct input, rerun readiness once, wait, reconnect through
[connect](connect.md) after transport authentication has already been exhausted,
or retry the same request at most once with the same idempotency key. Continue
unopened independent forms only when `continue_independent_forms` is true; a
completed PDF is always retained. Never blind-loop, change facts, weaken a
gate, or claim a PDF exists when it was not delivered.

Suggest [tell-jacky](tell-jacky.md) only after a reportable typed action or an exhausted,
reproducible supported recovery. Draft a plain, redacted report with no field
values, PDF files, credentials, local paths, raw output, or stack traces; send
it only after the person explicitly confirms the draft. Never send feedback automatically.

## Sign a completed IMM5476

Use only the current user's succeeded IMM5476 fill job. Signing is separate
from filling; never treat a request to fill as permission to sign. The host
agent locates the supplied images and prepares JSON files for the human.
Do not ask the human to run commands or transcribe paths.

1. Save the explicit signing context to an absolute JSON path:

   ```json
   {"request_type":"appointing","submission_mode":"paper"}
   ```

   `request_type` is `appointing`, `updating`, `cancelling`,
   `cancel_and_appointing`, or `withdrawing`, matching this form's purpose.
   Include `representative_is_supervised_trainee`,
   `sponsorship_with_spouse_included`, and `applicant_signature_unavailable`
   only when those facts apply; absent means false. Ask about an unknown fact
   that changes the required signers; do not guess or omit a required signer.

   ```bash
   $ANYPDF signatures create --job-id <succeeded_job_id> --input /absolute/context.json
   $ANYPDF signatures status --session-id <session_id>
   ```

   Keep the returned one-time `nonce` for confirmation. The response supplies
   the required `slot_id` and `signer_role` pairs; do not invent slots.

2. Explain that the selected signature images will be sent to AnyPDF for this
   document. Locate the images the user supplied; never search unrelated
   people's signatures or fabricate handwriting. PNG, JPEG and HEIC images
   may be supplied, up to 6 MiB each; unreadable images are refused.

   ```bash
   $ANYPDF signatures add-asset --session-id <session_id> --image /absolute/signature.png
   ```

   For each returned requirement, write an assignment JSON:

   ```json
   {"slot_id":"section_e_applicant","subject_id":"applicant-1","role":"applicant","asset_id":"<uploaded_asset_id>","date":"2026-11-07"}
   ```

   Use the signer's agreed identifier and signing date, never a future date.
   Match each person's own image to their role. Reusing one image for different
   people needs explicit approval and `"allow_shared_asset":true`; never add
   that flag merely to clear an error.

   ```bash
   $ANYPDF signatures assign --session-id <session_id> --input /absolute/assignment.json
   $ANYPDF signatures preview --session-id <session_id> --expected-version <current_version>
   ```

3. Show the human all signer/image/date matches and any shared-image warning.
   Obtain approval for this exact preview before confirming. Put the returned
   current version and the session's one-time nonce in a private JSON file:

   ```json
   {"expected_version":1,"nonce":"<one_time_nonce>"}
   ```

   ```bash
   $ANYPDF signatures confirm --session-id <session_id> --input /absolute/confirmation.json --user-confirmed
   ```

   The flag records the human's approval; it is not permission to skip asking.
   Never reuse approval for a different preview. A stale version or consumed
   nonce is refused. A failed session requires a fresh preview and approval;
   retain any newly returned nonce rather than retrying the consumed one.

4. Only when `state` is `succeeded`, save to a new absolute path:

   ```bash
   $ANYPDF signatures download --session-id <session_id> --output /absolute/signed.pdf
   ```

   The signed file is a static page-image PDF with the supplied signatures;
   the original unsigned filled PDF remains separate. It is not a certificate-
   based digital signature, an issuer upload, or a government submission.
