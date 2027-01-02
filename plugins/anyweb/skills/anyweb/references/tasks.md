# Local tasks

## Which portal handles which application

| Application | Portal and address | Sign-in | `site` | `task` | What it does |
|---|---|---|---|---|---|
| Express Entry profile (enter or update the pool profile) | IRCC secure account, opened from `canada.ca` | GCKey; save once with `hosted-account set --site ircc-ee-profile --role default` | `ircc-ee-profile` | `fill-to-pre-submit` | Creates or continues the profile; stops before the final Continue |
| Express Entry application for permanent residence, after an invitation (e-APR) | IRCC secure account, same GCKey sign-in | GCKey; saved logins are per site, so save it under `--site ircc-apr` too | `ircc-apr` | `first-reversible-page` | Opens the application and fills its first page only |
| PR application outside Express Entry: IMM 0008, 5406, 5669, 5562 | Permanent Residence Portal, `prson-srpel.apps.cic.gc.ca` (representative portal) | The portal's own username and password, not GCKey; `hosted-account set --site ircc-pr-portal --role default` | `ircc-pr-portal` | `fill-to-pre-submit` | Creates a new application (default when no case number is given) and fills all forms in one Chrome session, or updates the existing application when the case number is given; returns `portal_case_number` on creation |
| PR card, new or renewal | Permanent Residence Portal | Same portal login | `ircc-pr-portal` | `prc-fill-to-pre-submit` | Creates a new application (default when no `prc.case_id` is given) and fills it in one Chrome session, or updates the existing application when `prc.case_id` is given; returns `portal_case_number` on creation |
| Permanent Resident Travel Document | Permanent Residence Portal | Same portal login | `ircc-pr-portal` | `prtd-fill-to-pre-submit` | Creates a new application (default when no `prc.case_id` is given) and fills it in one Chrome session, or updates the existing application when `prc.case_id` is given; returns `portal_case_number` on creation |
| BC PNP online account registration | BC PNP Online, `www.pnpapplication.gov.bc.ca` | None | `bcpnp-register` | `fill-to-pre-register` | Fills the registration form; stops before Register |
| BC PNP application after an invitation to apply (Express Entry BC – Skilled Worker) | BC PNP Online, `www.pnpapplication.gov.bc.ca` | BC PNP Online username and password (`hosted-account set --site bcpnp-invited-application --role default`) | `bcpnp-invited-application` | `eebc-sw-fill-to-pre-submit` | Signs in, opens the bound Active Express Entry BC – Skilled Worker application, fills the form tab by tab, saves the Attachments tab, reads back all 7 tabs, and holds for review; never declines the invitation or presses Submit |
| In-Canada refugee claim (Part 1) | IRCC Portal, `portal-portail.apps.cic.gc.ca` | IRCC Portal representative account username and password (`hosted-account set --site ircc-portal-refugee --role default`) | `ircc-portal-refugee` | `in-canada-refugee-part1` | Fills supported Part 1 pages for a single claimant through `/refugee/summary`, or for a family of up to four in one claim, uploading each person's signed IMM 5476 and passport or travel document, until every person shows Complete on `/refugee/group`; reads back saved state, and stops before attestation, declaration, or submission. Other group claims, existing CBSA refugee claims, and Part 2 are not supported. |

A request for a “PR application” is ambiguous: ask whether it is an Express Entry application in the IRCC secure account or an application on the Permanent Residence Portal before starting. `ircc-apr` never opens the Permanent Residence Portal, and `ircc-pr-portal` never opens GCKey. No other application is supported, including work permits, study permits, and citizenship.

Use this playbook only for a task listed by the live `commands --json` surface
and supported by the product service. Website browsing, login, and filling
stay on this computer in a separate Chrome profile, visible unless
`show_browser` is `false`. AnyWeb never
takes over the user's normal Chrome. Chrome opens only after the product has
the facts it can check without a page.

## Paying per application

Charging is not switched on today: nothing is charged. If it is switched on, an
account with an AnyForm or AnyCase subscription sees no change; an account
without one is told a subscription is needed (`subscription_required`). Paying
singly for one application on the Permanent Residence Portal (PR application, PR
card, travel document) is built but not on sale: it applies only when a reply
carries `payment_required` with a price.

In that case `task start` is `blocked` with `support_code` `payment_required`
and nothing was filled or charged. Tell the person the price from `say_to_user` and the
links in `extra`. Only after they agree, start again with the same request plus
`"accept_charge_cents": <extra.price_cents>` in `request` (MCP `task_start`:
`accept_charge_cents`). Never add it before they agree. The money is held, and
charged only when the fill reaches the review page with its saved values checked;
a failure or cancellation costs nothing, and the same application again within
30 days is free. Keep sending the agreed value on reruns of that application.
Task replies carry `charge` (`held`, `charged`, `released` or `free`). When
`charge.promo_cents` is above 0, promotional credit paid: report it together with
`charge.charged_cents`, what the person's own money paid.

For `insufficient_balance`, `province_required`, `wallet_frozen`,
`wallet_unavailable` or `subscription_required`, say `say_to_user` and give the
link in `extra` when there is one.

## Compile first, then run

This is the published user path, not a crawl. The host agent only compiles
the applicant pack and handles product-reported errors. Login, passcode,
security questions, clicks, and filling are executor work.

1. Collect the user's information files first (spreadsheet, PDF, Word, or
   other applicant records). If those files are not in the conversation yet,
   ask for the files. Do not start Chrome to go fishing.
2. Start the task to receive its `needs`. Compile one `local_inputs` object
   keyed by the returned `fact_ref` values. `needs` tells you what must be
   answered or corrected now. You may also include a top-level scalar listed
   in `compile_schema` but not in `needs`, if the files clearly give the
   answer for that exact question and person. Leave it out if absent,
   ambiguous, or conditional on an answer you don't know; don't guess, ask
   the user about it, or send `null` for it. Use only values the files support.
   Dates follow each field's label format in `compile_schema` (for example,
   `YYYY/MM` for month-only boxes such as IMM 5669/5562 `From`/`To`, and
   `YYYY/MM/DD` or `YYYY-MM-DD` for full-date boxes). ISO dates (`YYYY-MM-DD`,
   `YYYY-MM`, `{year,month,day}`, `{year,month}`) are normalized to the field's
   declared format before filling; missing days on a full-date box are rejected
   before Chrome opens. A field whose `value_shape`
   is `row_collection` takes an array of row objects. Use only the member
   `fact_ref` keys listed under its `row_collection` in `compile_schema`, one
   key per member and no other keys. A member with its own `row_collection`
   takes an array of those row objects inside the current row (for example,
   children inside one person's family row). Answer yes/no and choice questions
   for each row's person, not once for everyone. Use `[]` when the person has no
   rows to report. Do not invent answers or copy placeholder keys.
   A label marked `(spouse form)` asks about the spouse or partner; an unmarked
   label asks about the principal applicant.
3. If that first task is still waiting, cancel it (`task cancel --task-ref
   <ref>`): it was only for getting `needs`, and Chrome never opened. Then start
   once more with the whole compiled `local_inputs` object and a new
   `request_ref`. This second task is the real run: while it waits
   (`human_required`), send corrections and missing facts to it by resuming it;
   start another task only after it ended. Reuse a `request_ref` only when retrying the exact same
   request; MCP `task_start` makes its own. The product preflights without
   opening Chrome.
   Treat preflight outcomes in product language: wrong/incomplete pack → fix pack
   or ask once for missing facts; business end state → explain and stop (not a
   successful fill); graph insufficient → stop this fill (repair is a separate
   product path, not something you invent here); ready → only then may Chrome
   open for the supported fill. If materials, AnyWeb version, or the published
   schema change, recompile cleanly from the original files against the live
   `compile_schema` / `needs` — never reuse an earlier `local_inputs` pack or
   ready result.
   - **Structured facts over free text:** decide boolean branches (such as
     current residence, immigration status, or previous residence) from
     structured fields (`immigration_status`, `canada_entry`), never by guessing
     from a free-text address line. When structured fields and free text
     contradict, ask the user instead of opening a branch.
   - **Copy `fact_ref` programmatically:** always read `fact_ref` and
     `member_ref` keys directly from the JSON response (`needs` and
     `compile_schema.fields`); never retype 64-character `input:...` hashes by
     hand.
   - **Read `compile_schema.fields` on every response:** check
     `compile_schema.fields` whenever it appears (not only on the first call).
     When a `needs` entry is a `row_collection` / repeated-records field, read
     all of its column specs under `row_collection.members` (not `fields`),
     including dates and checkboxes, and fill every applicable member from the
     files instead of probing with `[{}]`. If a `task resume` unlocks a
     `row_collection` without returning `compile_schema` inline, fetch
     `compile_schema` via `task status` / `step_status`.
   - **Iterative offline compile:** answer absent `optional: true` fields with
     JSON `null` right away so they do not repeat, and continue the active
     waiting `task_ref` with `task resume` (or MCP `task_resume`) while
     gathering subsequent batches.
   - **Optional branches & disabled-button triage:** leave absent optional
     groups `null` or omitted (for example, no fax → `fax.na: null`, not
     `false`). When a portal button stays disabled or validation fails, check
     your own `local_inputs` for a mis-triggered branch before blaming source
     exports.
   - **Pre-run self-check:** (1) clean compile against the live schema,
     (2) matching `profile.dependants` and `dependants` counts plus each
     dependant's `current_residence`, and `Dependant Type` set on `Child` rows
     (omitted for spouse/common-law partner), (3) `IMM 5669` (`backgrounds`) has
     one row per person aged 18+ required by the portal (principal applicant,
     plus spouse/partner and dependants aged 18+), (4) IMM 5562 `Destination`
     includes both city and country (`Destination (city, country)`), (5) absent
     fax/phone/marital-date optionals left `null`/omitted, (6) `case_id` omitted
     for create or set for update, and (7) `page_pdf` passed as an object
     `{"path": "/absolute/file.pdf"}` (never a bare string).
4. If the result lists `needs` with `obtain=host_self_correct`, the JSON
   does not match the schema. Fix those items yourself from the files and
   resume. Do not stop silent, and do not ask the human to retype a value
   the files already contain.
5. If `needs` are missing facts (`obtain=user_materials_first`) and
   `runtime_active` is false, Chrome is still closed: ask once for what the
   files cannot supply, then resume. Batch known asks; do not re-ask facts
   already supplied from the files.
   JSON `null` semantics:
   - An `optional: true` scalar need answered with `null` is recorded as declined,
     never filled, and will not return.
   - A `host_self_correct` need for a value hidden by another answer is cleared
     by sending `null` (or correcting the answer it names).
   - A required scalar or required row cell cannot be `null` (preflight returns
     `host_self_correct`).
   - A `row_collection` (top-level or nested) cannot be `null`: send `[]` if
     confirmed empty, or omit if unknown.
   - An optional row cell may be `null` (omitted, or cleared in
     overwrite+partial-fill mode); `[null]` and `null` nested inside non-row
     objects are rejected as `invalid_request`.
   - On MCP `task_resume`, pass `null` directly in `inputs` (no `secret_ref`
     file needed for `null`).
6. For a task that needs website sign-in, the executor uses the Portal identity in
   `~/.jackyzhang.app/token/user.json` to look up the saved website login
   and security answers for this user. If no login is saved, follow
   [login missing during a fill](hosted-continuity.md#login-missing-during-a-fill).
   Email codes pause in this
   conversation; the executor types them. If that code does not take, stay on
   the same Chrome page: the executor clicks Resend once and asks for the new
   email code. Never start a second login, never kill Chrome, and never begin
   a new task to retry a passcode. Saved security answers are reused
   from the database; new ones are asked once, typed by the executor, and
   stored only after the website accepts them. The human does not touch the
   browser except for Authenticator or CAPTCHA. After start, poll and resume
   through MCP (`step_status` / `task_resume`). If `runtime_active` is true,
   Chrome stays with the local runtime until resume, timeout, or cancel.
   Login, passcode, and security questions are a fixed module the
   product attaches in front of the fill; do not invent a second login
   flow.

Start the fill with MCP `task_start` or `task start --request-stdin --json`. If the reply is a
`jz.plugin.envelope.v1` `needs_agent` for runtime or connect, do that step
yourself, then send the same start again. If it is
`needs_human` asking to install Google Chrome, tell the human that one
sentence, then send the same start again after they confirm Chrome is installed.
If Chrome cannot start because no graphical display is available
(`display_unavailable`), tell the user to run inside an active desktop session
(with `DISPLAY` or `WAYLAND_DISPLAY` set) and retry.
Do not ask the human to install a runtime or run doctor.

Supported requests are:

```json
{
  "request": {
    "request_ref": "a caller-generated stable id",
    "site": "ircc-apr",
    "task": "first-reversible-page"
  },
  "local_inputs": {
    "input:<64-hex from the live product schema>": "value taken from the applicant files"
  }
}
```

For Express Entry profile creation or continuation through the pre-submit
boundary:

```json
{
  "request": {
    "request_ref": "a caller-generated stable id",
    "site": "ircc-ee-profile",
    "task": "fill-to-pre-submit"
  },
  "local_inputs": {
    "input:<64-hex from the live requirements response>": "value taken from the applicant files"
  }
}
```

When continuing an existing Express Entry draft, each supplied list (identity
documents, additional citizenships, education history, work history — for the
applicant or accompanying spouse) must be the complete desired list for that
table: matching saved rows are kept, and when the supplied list has at least as
many rows as the draft already holds, changed rows are replaced automatically
by saving the new rows first, confirming them, and then deleting the old rows.
If the supplied list is shorter than what is already saved on the draft, the
run stops before typing into that table without deleting any rows (earlier tabs
remain saved). Leave a list out of
`local_inputs` to leave its saved rows untouched.

For an In-Canada refugee claim (Part 1) on the IRCC Portal:

```json
{
  "request": {
    "request_ref": "a caller-generated stable id",
    "site": "ircc-portal-refugee",
    "task": "in-canada-refugee-part1"
  },
  "local_inputs": {
    "input:<64-hex from the live requirements response>": "value taken from the applicant files"
  }
}
```

For BC PNP public registration, use `site="bcpnp-register"` and
`task="fill-to-pre-register"`. No website sign-in is needed. The runtime fills
and checks the supported form fields but does not enter a user ID, password,
security answers, or consent. It checks the unsaved form before Register.
With `after_fill="review"`, the page remains open for inspection; end the task
or close the page after checking it. Do not click Register.
Leaving the page does not mean it was submitted. If the browser cannot close,
the task reports that cleanup failed.

For an in-Canada refugee claim (Part 1 backbone) on the IRCC Portal, use
`site="ircc-portal-refugee"` and `task="in-canada-refugee-part1"`. Save the
representative portal username and password once with
`hosted-account set --site ircc-portal-refugee --role default`. The executor
signs in through the IRCC Portal hub and opens the refugee claim flow.
For a single claimant (`hasGroup = "02"`), it fills supported Part 1 pages
through `/refugee/summary`, reads back saved values, and stops before document
upload, attestation, declaration, or submission.

A family claiming together (`hasGroup = "01"`) is one task for up to four
people: the head of family, the spouse, and children. Never present it as
separate single-claimant applications. `compile_schema` shows four lists:

- `Head of family setup modal ...`: one row, the head's names.
- `Additional family member setup modal ...`: one row for each other person,
  with their names and relationship (`Spouse` or `Child`).
- `Confirmation modal locking the group member roster ...`: one row, `true`,
  once the family agrees that everyone is listed; the site then locks the list.
- `Ordered family members ...`: one row for each person in the same order, the
  head first, with all of that person's own answers and lists, and the paths on
  this computer of the PDF files of that person's signed IMM 5476 and passport
  or other travel document.

AnyWeb fills each person's application, uploads each file to its owner only, and
stops when everyone shows Complete on `/refugee/group`, before attestation,
declaration, or submission. The spouse's names, date of birth, move-in date,
country of birth and marital status must equal what the head's row says of them,
because the site copies them from there. Any other relationship, and a head or
spouse under 18, stops with `program_gap` before Chrome opens.

AnyWeb works out two answers itself, whatever is supplied: whether a person's
previous addresses are due (from their date of birth, the full move-in date and
today's date) and which pages a family member gets. Previous addresses that are
due and missing come back as a need. On the contact information page, manual
residential address entry (`manual_entry_residential`) is fixed to `true`: always
pass `true` (never `false`), because manual entry is the only supported
residential address mode. Existing CBSA refugee claims and Part 2 are
unsupported.

For a BC PNP Express Entry BC – Skilled Worker application after an invitation
to apply, use `site="bcpnp-invited-application"` and
`task="eebc-sw-fill-to-pre-submit"`. Store the BC PNP Online username and
password once with `hosted-account set --site bcpnp-invited-application --role default`.
The executor signs in at `/user/sign-in`, verifies
the bound Active case on the dashboard (see [case numbers](#case-numbers)),
asserts the `EXPRESS ENTRY BC - SKILLED WORKER` stream heading and Tab 1 locked
applicant identity before writing anything, fills and saves Tabs 1–7, reloads
and reads back all 7 tabs, and holds Tab 7 (`Attachments`) open for the user to
upload documents and submit on Tab 8; AnyWeb never declines the invitation or
presses Submit.

The application may already hold answers. This task runs in **overwrite mode** on the tabs it saves (never touching locked profile copies, uploaded documents, or the Submit tab): before Chrome opens, preflight reports which optional fields will be emptied and any optional fields the site cannot clear (which keep their existing value). For top-level optional fields, answering `""` or JSON `null` empties the box, resets a clearable select to its empty placeholder, or unticks a checkbox; leaving a top-level optional field out of `local_inputs` leaves it alone. In a list (jobs, studies, family members, work locations), existing rows are reused in place (any omitted optional cell on a row is cleared), missing rows are added, and surplus rows are removed — via the section's Yes/No driver question where the form has one, or via the observed in-form row remove control (client-side only, sending no request until the tab's Save); a rerun on its own saved result removes zero rows. If a driverless list has no observed remove control and the draft still holds more rows than the answers do, the task stops on that tab with `step_failed` without saving that tab and says which list: tell the user to remove the extra rows on the site, or to give the missing rows, and start again.

For a PR application on the IRCC Permanent Residence Portal, use
`site="ircc-pr-portal"` and `task="fill-to-pre-submit"`. The portal username
and password never go into `local_inputs`: save them once, before the fill, with
`hosted-account set --site ircc-pr-portal --role default`. If none is saved, the
running fill asks for them
([login missing during a fill](hosted-continuity.md#login-missing-during-a-fill)). When the portal case number (`pr.case_id`) is omitted or empty,
the executor **creates a new application by default** (program, category,
sub-category for Family, applicant profile, and dependants), captures the new
`portal_case_number` as soon as the portal opens the new case address, and
continues straight through filling IMM 0008, IMM 5406, IMM 5669 and IMM 5562 in
the **same** Chrome session without closing or re-logging in. The new
`portal_case_number` is carried on the notice whether the run completes, holds
for review, fails, or is cancelled so later runs can pass it and update the
same application instead of creating a duplicate. When `pr.case_id` is explicitly
provided, the executor opens and updates that existing application (never
creates a new one) and checks on the dashboard that the row for that case
number shows the applicant's family and given name; on any mismatch, a missing
row, or missing names it stops without writing. The dependants list holds only
family members other than the principal applicant. In create mode (when
`pr.case_id` is omitted or empty), you must send **both** `profile.dependants`
(added on the PA Profile page) and `dependants` (IMM 0008 Page 9) with the
exact same row count — send `[]` for both when there are no dependants.
Verified with these family shapes: a principal applicant with one accompanying common-law partner; and a
principal applicant whose spouse does not accompany, with an adult and a minor
child who do.
On IMM 5669 Section H, Address 1 (`To`, street, city, province, country, postal
code) is auto-filled and locked by the portal from the principal applicant's
profile / IMM 0008 current address, so any unit prefix or province there reflects
that profile address. Segmented runs that touch only single-URL multi-step forms
(IMM 5406, 5669, 5562) still check each box on fill and HTTP 200 save, while
URL-based automatic readback covers multi-page routes such as IMM 0008.

When a PR Portal General fill (`fill-to-pre-submit`) fails after saving earlier
forms, starting a new `task start` after fixing the JSON (`"resume": "auto"`,
the default) automatically skips unchanged saved forms
(`resume_summary.skipped_forms`), preserves forms manually edited in the portal
between runs (`resume_summary.portal_edited_kept_forms`), and resumes from the
first unfinished or changed form (`resume_summary.filled_forms`). If both the
JSON and the portal were edited for the same form, the run stops safely without
overwriting with `failure_code: "manual_edit_conflict"`
(`resume_summary.conflict_forms`); tell the user which forms conflict, and pass
`"resume": "fresh"` in `request` (or `resume="fresh"` on MCP `task_start`) only
when the user explicitly confirms overwriting the portal with the new JSON.

For a PR card renewal (`task="prc-fill-to-pre-submit"`) or Permanent Resident
Travel Document (`task="prtd-fill-to-pre-submit"`) on `site="ircc-pr-portal"`,
the stored portal login is the same one used for PR General
(`hosted-account set --site ircc-pr-portal --role default`). When
`prc.case_id` is omitted or empty, the executor
**creates a new application by default** and fills it in the same Chrome
session — note that a PR card or travel document application cannot be deleted
in the portal, and the portal refuses (without any message) a new application
for a client email that already has one, failing before anything is saved. As
soon as the portal opens the new application URL, `portal_case_number` is
captured and returned on completion, review, failure, or cancellation. Provide
`prc.case_id` only to update an existing application; the product then checks
the client's given and family name against the dashboard row before opening it.
The field names from here on stand for these `compile_schema` labels:
`prc.urgent` is `Application Prc Urgent`, `prc.prtd_card_issue.needs_details` is
`Lost, stolen, or damaged PR card (IMM 5444 Section 6 — not supported by AnyWeb); complete Section 6 and the solemn declaration manually in the portal`, and
`prc.history.additional_details` is `Application Prc History Additional Details`.
With `prc.urgent` true the product sets the application's Urgent answer to Yes;
the date of travel, the reason and the proof are saved by the portal only with
the urgent document upload, so tell the user to enter them with the upload in
the application's Urgency Request. A lost, stolen or damaged card is not filled:
after page 5 the portal requires section 6 of IMM 5444, which only the client's
own solemn declaration can save, so answer
`prc.prtd_card_issue.needs_details` true only for that situation and the product
then stops before opening Chrome; tell the user plainly that AnyWeb does not fill
this case and that section 6 and the declaration are theirs to complete in the
portal. The details box of IMM 5444 "3. Immigration History" is shown only when
one of 3.1–3.4 is Yes or a travel document was issued: only then is
`prc.history.additional_details` needed; otherwise answer it `null`. In
`4.1 Address History` and `4.2 Work and Educational History`, `To` is required
even for ongoing addresses or employment — supply today's date rather than
`null`. People the client accompanied abroad (5.6) are filled. On a travel document, "2.6 Current
residential address in Canada" is optional on the portal and takes only a
Canadian address: when the files hold none, answer its facts `null` and the
product leaves that block untouched; "2.8 Address outside Canada" is required
(street number, street name, city and country; its postal code is optional).

Put every bound fact in `local_inputs` before start. Keys must be the
schema `fact_ref` values. If the first compile still has gaps, start anyway only
after collecting the files you have; the product reports the remaining `needs`
without opening Chrome. The first start, made to get `needs` and
`compile_schema`, may carry an empty `local_inputs`.

## Case numbers

A case number is a fact in `local_inputs`, not a `request` field. Its key is the
`fact_ref` of the `compile_schema` field with this `label`:

- `pr.case_id` (PR application): `Jump to application`
- `prc.case_id` (PR card, travel document): `Application Prc Case Id`
- In-Canada refugee claim: `IRCC Portal application ID`
- Express Entry profile: `Express Entry draft number, to continue an existing draft`
- BC PNP invited application, only when the account lists more than one Active
  application: `Optional BC PNP Online case number ...`. If neither
  `compile_schema` nor `needs` lists it and the task stops with `case_mismatch`
  for that reason, offer [Tell Jacky](tell-jacky.md).

For an existing PR Portal application, add the number before the pack is
otherwise complete: without it a new application is created.

An Express Entry run returns the draft's `portal_case_number`, for a new draft
and for one it continued: send it on every later run, also after a failure.
AnyWeb then opens that draft or stops; it never creates another. Without it,
AnyWeb continues the one open draft with exactly this name, creates one when
there is none, and stops with `case_mismatch` when there are two or more. It
also stops, before writing, when the draft's name, date of birth, marital
status or accompanying-spouse answer differs from the facts.

The same holds for a refugee claim. When a run that started a new claim ends
without finishing, its notice carries `portal_case_number`: send that number
as `IRCC Portal application ID` on every retry, or a second draft is created.
AnyWeb opens that draft only if its dashboard row shows the applicant's whole
name (or no name yet); otherwise it stops with `case_mismatch`. For a family it
also checks the names in the group table and, before writing or uploading
anything for a person, that the application opened is that person's own (name
and date of birth); one mismatch stops the whole task.

Every list you supply for a refugee claim must be complete, on a retry too:
AnyWeb never edits or deletes a row that is already saved. On a retry a list
continues where every saved row equals a supplied row: the saved rows are left
alone and only the missing rows are added; rows the page hides are replaced by
the rows supplied. If a saved row was changed or is extra, AnyWeb stops before
touching that list. The user then corrects or deletes that row in the portal
and runs again with the same number. Do not retry without the case number.

## Expected `task start` input shape and rejection details

The CLI stdin JSON accepts exactly these `request` fields, plus
`accept_charge_cents` ([paying](#paying-per-application)); anything else is
rejected without opening Chrome:

```json
{
  "request": {
    "request_ref": "a caller-generated stable id",
    "site": "ircc-apr | ircc-ee-profile | bcpnp-register | bcpnp-invited-application | ircc-portal-refugee | ircc-pr-portal",
    "task": "first-reversible-page | fill-to-pre-submit | prc-fill-to-pre-submit | prtd-fill-to-pre-submit | fill-to-pre-register | eebc-sw-fill-to-pre-submit | in-canada-refugee-part1",
    "after_fill": "review",
    "role": "default",
    "resume": "auto",
    "show_browser": true,
    "page_pdf": { "path": "/absolute/folder/Client - PR Portal - 2026-12-17 1030.pdf" }
  },
  "local_inputs": {
    "input:<64-hex from the live requirements response>": "value from the files"
  }
}
```

`site` and `task` are accepted only in the pairs of the table at the top.
`after_fill` (optional) is `complete` or `review`; omitted, a `pre-submit` or
`pre-register` fill is held for review and `first-reversible-page` completes. AnyWeb cannot submit: never send
`after_fill: "submit"` or `register_submit: true`, which can only make the task
fail (BC PNP registration before Chrome opens, others after filling). `role` (optional, default
`default`) names which saved login to sign in with: the same `--role` the login
was saved under with `hosted-account set`. `resume` (optional, `"auto"` or
`"fresh"`, default `"auto"`) controls checkpoint resume on PR Portal General
fills; the CLI strips it before issuing the remote task and passes `"fresh"`
only when overwriting manual portal edits after user confirmation.
`show_browser` (optional boolean, default `true`): `false` runs the browser
without a window; then send `after_fill: "complete"` (`"review"` is refused,
nothing could be reviewed). The login, email code and security answers still
come back as `needs`. `page_pdf` (optional, exactly `{"path"}`): an absolute
path ending in `.pdf` in a folder that exists, where no file exists yet; the
product prints each page of the application it fills (never the sign-in, code,
security or dashboard pages) and writes them as one PDF there, once, when the
fill ends (at the review hold or at the task's end). The notice that reports it,
and every later one, carries `page_pdf: {"path", "pages"}`; without it nothing
was written. Tell the user where the file is. `local_inputs` holds at
most 512 entries; each value is a string, number, boolean, date
(following the field's `compile_schema` format: `YYYY/MM` for month-only boxes,
`YYYY/MM/DD` or `YYYY-MM-DD` for full-date boxes; ISO strings and
`{year,month}` / `{year,month,day}` objects are normalized to the declared format),
or an array/object of those up to six levels deep.

MCP `task_start` takes only `site`, `task`, `role`, `resume`,
`accept_charge_cents`, and `local_inputs_ref`, the path of a JSON file you write
holding the `local_inputs` object (`{}` when none yet). It holds pre-submit fills
for review. For `show_browser`, `page_pdf`, or `after_fill`, use the CLI.

When the input does not match this shape, the start fails before Chrome
opens. The CLI itself rejects, with a plain message: an unknown top-level
stdin field (`stdin invalid`), an unsupported `site` value (`task request
site is invalid`), a non-boolean `register_submit` or `show_browser`, a
`page_pdf` that is not an object with a `path`, an out-of-range
`after_fill` or `resume`, or a `local_inputs` entry that is out of bounds (`local
inputs invalid`). The executor rejects a `page_pdf` path it cannot use and a
hidden browser with `after_fill: "review"` before opening Chrome. The `site`/`task` pair and the remaining `request`
contents are checked by the product service at issue time; those failures
surface as generic blocked outcomes (`unsupported` or `invalid_request`)
without field-level detail. Rejections never open the browser and never
record a fill; the service may log a failed-attempt diagnostic for
support.

Task JSON that the host should read is `result` with
`kind=anyweb_host_task_notice`. Translate `status` and `user_message`. Use
`needs` as the complete current remaining list after compile; do not invent
extra questions and do not wait to ask only the first item.

When `status` is `human_required` and `runtime_active` is false, Chrome is
not open. The product is still compiling. Fill the `needs` from the files
and include any clearly supported extra scalar slots as in [Compile first,
then run](#compile-first-then-run). Do not tell the human to open or click
the website.

When `status` is `human_required` and `needs` has one or more items with
`fact_ref`:

1. Treat the list as one remaining gap, not a questionnaire.
2. If `obtain` is `host_self_correct`, fix those JSON items yourself from
   the files. Do not stop silent.
3. For the remaining items, fill every value from the files already
   collected. Ask the human once for what those files still do not contain.
   If `accepted_values` or `value_type` is present, keep the answer inside
   that shape. For a select, `accepted_values` are the option names the site
   shows (such as a country or Yes/No): answer with that name as a JSON
   string, never a code. Write numbers such as a year or day as strings too.
   A long list (an occupation as `21232 - Software developers and
   programmers`, a city of the province already answered) is offered whole:
   copy the one entry that names the person's value exactly, never a bare
   code such as `NOC21232` and never a city of another province.
   A language test score is a select with one list per test taken: a field in
   `compile_schema` whose options depend on another answer lists
   `keyed_accepted_values` (the test-type answer picks the list). Answer the
   score as a string from the list of the test the person took, as written
   (`"9"`, `"8.5"`, `"89-90"`), never a number and never another test's value.
   Row cells follow the same rule: a row member in `compile_schema` lists its
   `accepted_values` (a member whose list depends on another member, such as
   a city by province, lists `keyed_accepted_values` by key value), and a
   `host_self_correct` need for a row cell names the row (`row_index`, from 0)
   and the member, with the accepted values for that row.
   If the need's `fact_ref` names a nested list, `row_index` is within that
   list: check that index in every parent row's copy of the list. If
   `member_ref` names the nested list instead, `row_index` identifies the
   parent row.
4. Send every collected `fact_ref` through MCP `task_resume`
   ([resume values](#resume-values)). Do not paste secrets into the tool
   call or chat. When a `need` carries both `row_index` and `member_ref`,
   do **not** send `member_ref` as a top-level key and do **not** send a
   partial single-field array: resend the owning collection's `fact_ref` as
   the full row array with all previously supplied rows and cells preserved
   and `[member_ref]` set on `rows[row_index]`.
5. After resume, the product may return a new, shorter list only if a later
   choice opened questions that could not be known from the files. Collect
   that new list the same way: files first, self-correct first, one ask, one
   resume.

When `status` is `failed`, `runtime_active` is false, and `user_message`
lists places the website program does not cover, Chrome never opened and
nothing was written. The product reports where it stopped by itself:
which questions and why, never the answers. Tell the human which questions
are affected. If they want a confirmed delivery or want to add detail, offer
[Tell Jacky](tell-jacky.md) with that message as the draft, add nothing
from the applicant's answers, and wait for approval. Do not change answers
to get past it.

Every `failed` result (that one as `program_gap`) says why in `failure_code`, and where in
`failure_form` when known (`login`, `dashboard`, `case`, or a form such as
`imm5406`); when a step names the failing or blocking field(s), it may also carry
`failure_field_ref` and `blocking_field_refs` (opaque `input:` refs matching `compile_schema`). Tell the human by the code: `case_not_found` (the portal account
has no application with that case number: check the number), `case_mismatch`
(that case belongs to another applicant: check the number and the name),
`case_list_unreadable`, `portal_error` (the portal showed its own error: try
later), `step_failed`, `site_slow`, `login_rejected`, `login_locked` (wait the
lock out), `login_failed`, `readback_mismatch` (check the listed fields in the
portal), `manual_edit_conflict` (both the JSON and the portal changed for the
forms in `resume_summary.conflict_forms`: ask the user before starting a new
task with `"resume": "fresh"` to overwrite the portal), `answers_refused`, `program_gap` (offer [Tell Jacky](tell-jacky.md)),
`wait_expired` (start again), `executor_error`. On a refugee claim,
`draft_has_more_rows_than_bound_data` means a list already holds more saved
rows than were supplied, `draft_rows_differ_from_bound_data` that a saved row
was changed or is extra, and `rows_not_saved` that the server refused a save
or a list's saved-row count could not be read; no row was changed or deleted
([refugee retries](#case-numbers)). For `case_not_found`,
`case_mismatch` and `login_*` nothing was filled in that task. Never retry a `login_rejected` or
`login_locked` task with the same login.

## Resume values

In MCP `task_resume`, `inputs` maps each `fact_ref` to `null` (decline an
optional fact) or to a `secret_ref`: the path of a file holding that one value,
never the value itself. The file holds the plain text, or JSON: put a value made
only of digits (such as a code) in quotes, and write a list as an array of row
objects. For facts you compiled from the applicant files, and for a value the
human typed in chat, write your own temporary file and delete it after the call.
A secret the human keeps in their own file (holding just that value, in quotes if
it is only digits) is passed by its path, unread.

## Data handling and the rest of the loop

Do not put field values, passwords, answers, tokens, cookies, or page text in
argv, environment variables, logs, feedback, or chat summaries. Use redirected
`--input-stdin` only for typed data the user has explicitly entrusted to the
current local agent; never repeat those values in output. For a direct
`task resume --input-stdin`, stdin is the bare object keyed by `fact_ref`,
not a `local_inputs` or `inputs` wrapper:

```json
{
  "input:<64-hex from the live requirements response>": "value from the files"
}
```

Ordinary Sign In, Continue, I Accept, login, and form filling are executor
work after a complete compile. Do not ask the human to click those, and do
not click them yourself in the visible browser.

When `status` is `human_required` and a `needs` item has no `fact_ref`, that
item is only a real Authenticator, CAPTCHA, or equivalent in-window
challenge. Email one-time codes and static security answers that are not
already saved must arrive as `fact_ref` items; collect them from the human
once, send them through MCP `task_resume` (`secret_ref`), and the executor
types and continues by itself. If the product says the passcode did not
take, ask for the new email code on that same task. Do not `task start`
again.

When the result says the user must complete an Authenticator or CAPTCHA in the
visible browser, tell them what to do. After they confirm they are ready, call
MCP `task_resume` for that `task_ref`. Do not start a second CLI process to
restart the wait.

`local_inputs` and resume stdin may include dates as `YYYY-MM-DD` or
`{year,month,day}`, and repeating data as arrays of row objects. Do not flatten
nested lists or interview one field at a time.

MCP setup, its tools, and when the CLI is right are in
[SKILL.md](../SKILL.md#live-cli-discovery-fail-closed). Tool results never include
passwords, passcodes, or security answers. If a security-question `need`
shows `hints.last_answer_incorrect`, ask for a different answer; if
`cache_outcome=invalidated`, do not reuse the previous saved answer. A
passcode need may include `hints.resent` but the spoken prompt stays the
same first-time sentence.

For an explicit same-page email-code resend, call MCP `task_resume` with the current `task_ref`, `action="request_passcode_resend"`, and `expected_passcode_epoch` set to the notice's `hints.passcode_epoch`, without `inputs`; duplicate or stale epochs are rejected before any click.

Use MCP `step_status` for the current wait. `task result` and `task cancel`
remain one-shot CLI commands with the opaque task ref, not a status/resume
loop. Report only the plain-language state and next action. Cancellation
closes the task runtime but does not delete the user's saved local browser
profile.

An Express Entry run uses only the facts sent for that run (the start inputs and
the resumes of that task). Answers given for another applicant or an earlier
run are never reused; ask for every missing fact again. To delete answers that
an earlier version stored for this Portal user and site, obtain explicit user
confirmation and send this object through protected stdin to `task
forget-answers --input-stdin --json`:

```json
{
  "site": "ircc-ee-profile",
  "user_confirmed": true
}
```

Do not claim that forgetting answers deletes a browser profile, task record,
website draft, credentials, or security-question answers.

Any final Continue/submit, payment, upload, signature, send, delete, removal,
or withdrawal remains outside this release, except the files of a family refugee
claim described above. Stop before those actions even if the website appears
ready.
