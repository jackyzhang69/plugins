# AnyWeb — what changed in 0.2.70

In-Canada refugee claims (`r7`) now cover additional contact information and travel-to-Canada answer combinations without unnecessary stops, and clearly note that manual residential address entry must stay enabled. Failure reports now preserve the exact failure reason instead of a generic workflow error, and outdated-client upgrade prompts (HTTP 426) are no longer reported as failures.

# AnyWeb — what changed in 0.2.68

AnyWeb now fills an in-Canada refugee claim for a family of up to four in one claim: the head of family, a spouse and children. It uploads each person's signed IMM 5476 and passport or travel document, checks that the page on screen belongs to that person before it writes or uploads, and stops when everyone shows Complete, before submission. Required lists left blank, dates the portal would refuse, and gaps between jobs or addresses are asked about before Chrome opens. A saved draft that names someone who helped with a Canadian visa can now be continued. Cancelling a task while it is filling, on any site, now closes its browser and sends no further pages. Two limits: a page already on its way when you cancel may still be saved, and a fill that runs inside `task start` itself cannot be cancelled midway, because its reference only comes with that command's answer.

# AnyWeb — what changed in 0.2.67

When you continue an Express Entry draft or a single in-Canada refugee claim, AnyWeb checks that the draft matches the applicant before writing. Refugee claims accept 2027 dates and leave matching saved lists alone. Fill family or group refugee claims directly in the IRCC Portal.

# AnyWeb — what changed in 0.2.65

Keeps `compile_schema` intact on follow-up `row_collection` rounds by sanitizing internal field labels before projecting public schemas, enables saved website logins for `ircc-portal-refugee`, and adds a `task start` request example for the In-Canada Refugee Claim (Part 1) task.

# AnyWeb — what changed in 0.2.64

Adds support for the IRCC Portal in-Canada Refugee Claim (Part 1) application (`ircc-portal-refugee` / `in-canada-refugee-part1`), including multi-step navigation, modal editors, read-back verification, and stopping at the summary page before submission. Adds dynamic task-catalog discovery from the account service without hardcoding site allowlists in the CLI, and raises the local request and account-service response size limits to 32 MiB so larger task graphs transfer cleanly.

# AnyWeb — what changed in 0.2.63

When billing is active, single-use receipts now report how much promotional credit covered. After a fill finishes, the review window stays open when you navigate to same-origin sub-pages. Express Entry enforces row date constraints and restores the FSW ECA label, while Permanent Residence Portal adds IMM 5406 Section A marital enum options, clarifies phone/email/CSQ/dependant labels, surfaces `max_length` during schema compilation, and fixes several preflight frictions.

# AnyWeb — what changed in 0.2.62

Creating a new Permanent Residence Portal application no longer asks for a dependant type for non-accompanying children, matching the live IRCC portal.

# AnyWeb — what changed in 0.2.61

Nothing changes in how AnyWeb works for you today, and nothing is charged. AnyWeb is now ready for charging, which is not switched on. If it is switched on later, filling a website will need an AnyForm or AnyCase subscription. With one you will see no change; without one, AnyWeb will say so plainly and give you the link to subscribe.

# AnyWeb — what changed in 0.2.60

Permanent Residence Portal date boxes now carry their captured year-month and full-date formats directly in the published schema, and standard ISO dates or date objects are normalized automatically before filling (while missing days on full-date boxes are caught before opening Chrome). Clicking buttons in narrow or tiled headed Chrome windows now centers the target first and recovers safely when a non-modal layout layer intercepts pointer events, while still refusing to click through real dialogs or CAPTCHA challenges. Creating a new Permanent Residence Portal application now catches a missing Child dependant type before opening Chrome, and field labels and task guidance clearly note city and country destinations, adult Schedule A entries, PDF export paths, and read-back boundaries for single-page multi-step forms.

# AnyWeb — what changed in 0.2.59

Headed Chrome launches on Linux now auto-discover your active Wayland or X11 display when display variables are missing from the background environment, and browser-launch or cancellation failures now report clear error reasons instead of generic runtime crashes. Creating a new Permanent Residence Portal application now checks your PA Profile dependant list (pass an empty list when you have no dependants) and catches dependant count mismatches against IMM 0008 before opening Chrome. Blank or `null` answers are now handled consistently across the CLI, MCP resume calls, preflight checks, and overwrite-mode clearing without silently dropping declined fields or letting required branching answers be skipped. Task guidance also clarifies preferring structured details over free-text addresses, refreshing compiled data after upgrades, leaving absent optional groups `null`, and checking for mis-triggered branches on disabled buttons.

# AnyWeb — what changed in 0.2.58

Permanent Residence Portal tasks (`fill-to-pre-submit`, `prc-fill-to-pre-submit`, and `prtd-fill-to-pre-submit`) now create a new portal application by default and continue filling through the pre-submit review in a single Chrome session whenever no case number is supplied, returning `portal_case_number` as soon as the application exists (including on mid-run pauses or failures) and updating an existing application only when a case number is explicitly provided; the separate `create-application` task is retired. Pre-fill schema requirements and option lists are now derived directly from captured site evidence across all supported portals (including conditional required fields and dropdown enums), disabled navigation steps report structured `failure_field_ref` and `blocking_field_refs` diagnostics (host contract 1.4.0), and `hosted-account set` / `forget` keep local saved-login caches consistent with remote account updates.

# AnyWeb — what changed in 0.2.57

Sign-in, questionnaire navigation, and full form filling are substantially faster across Express Entry, IRCC Permanent Residence Portal, and BC PNP Online: GCKey Welcome, IRCC Terms, and security-question pages advance directly without waiting out idle fallback timeouts, slow navigation submits complete reliably without aborting at 15 seconds, optional absent or hidden fields skip promptly once the page is idle, per-field page checks and post-fill read-backs are batched into single in-page passes, missing PR Portal case numbers fail fast once the dashboard has finished loading, and cold CLI starts prepare the local runtime in parallel with task authorization. Paused fills now keep their authorization active for up to 4 hours while you gather missing details, and if an older authorization expires before resume, AnyWeb reports a clear timeout without opening Chrome or crashing. Express Entry and other multi-row fills also return an explicit correction hint naming the owning row collection whenever a row-member key is sent at the top level or an unrecognized or wrapped key is sent on resume, preventing repeated missing-field loops. IRCC Permanent Residence Portal filling clears the IMM 5562 Section B spouse travel checkbox deadlock when your spouse had no travel, records a dependant's previous-spouse date of birth when applicable, and skips disabled address fields for deceased siblings in BC PNP invited applications.

# AnyWeb — what changed in 0.2.56

Express Entry profile registration and form filling now handles 2027+ year rollover automatically without blocking past or current dates, and covers all low-funds, job-offer, and work-authorization exemption paths across Federal Skilled Worker and Federal Skilled Trades.

# AnyWeb — what changed in 0.2.55

Express Entry profile registration and form filling now covers British Columbia and every eligible Canadian province and territory across Canadian Experience Class, Federal Skilled Worker, Federal Skilled Trades, and bilingual English/French combinations—including applicants residing outside Canada, dual citizenship, provincial interest consents, optional research participation checkboxes, multi-page draft tables, and pausing cleanly when sign-in asks for a CAPTCHA challenge.

# AnyWeb — what changed in 0.2.54

- On Meta Muse, your sign-in now stays after Muse restarts, and a restart no longer uses up another device.

# AnyWeb — what changed in 0.2.53

Saved evidence PDFs now capture every filled form section in order across single-URL multi-step forms, repeated family members, checkbox-only sections, prefilled locked sections, and empty saved sections without overwriting earlier pages.

# AnyWeb — what changed in 0.2.52

BC PNP Post-ITA invited applications can now fill available details even when some applicant information is missing, skipping blank fields while still checking your login, stream, and identity details.

# AnyWeb — what changed in 0.2.51

Pre-install runtime checks no longer report an expected missing-runtime state as an error before the runtime finishes downloading.

# AnyWeb — what changed in 0.2.50

Runtime checks and repairs now also cover local saved-login audit files so retry runs do not fail after interrupted setups, and resuming a paused fill after fixing unrecognized fields no longer repeats the earlier correction error.

# AnyWeb — what changed in 0.2.49

Speeds up IRCC PR Portal fills (~2.6x faster end-to-end) by combining settle DOM/label/reaction checks into one in-page pass, cutting redundant field scroll/blur round-trips, printing page PDFs only on route leaves/navigates without reprinting on readback, and capping legacy sleep pauses once in-flight data requests complete.

# AnyWeb — what changed in 0.2.48

Portal fills stopped because a draft holds more or fewer rows than the supplied data now report explicit structured failure codes (`draft_has_more_rows_than_bound_data` and `draft_has_fewer_rows_than_bound_data`) alongside their plain-language guidance.

# AnyWeb — what changed in 0.2.47

When a PR Portal application (`IMM 0008` dependants table) has fewer rows in the portal draft than in your applicant data, AnyWeb now stops right away before overwriting existing rows and tells you what to add on the portal. Stopped runs also report clearer failure details, Windows installs resolve their packaged runtime reliably, and PR Portal application creation covers Family, Other, and separate residential addresses.

# AnyWeb — what changed in 0.2.46

A fill can now run with the browser hidden (`show_browser: false`, with `after_fill: "complete"`); sign-in, email codes and security answers still come back as needs. A fill can also save every page of the application it fills — never the sign-in, code, security or dashboard pages — as one PDF at a path you choose (`page_pdf`), written once when the fill ends, with nothing else left behind. Creating a PR Portal application (`create-application`) now returns the new application's number (`portal_case_number`) to use for the fill. A PR Portal General application whose principal applicant lived in other countries now fills those previous countries of residence on `IMM 0008` page 3, and adding a second previous country for a dependant stays on that dependant's page. Host contract 1.3.0. (0.2.45 was not published; its changes ship here.)

# AnyWeb — what changed in 0.2.44

Local browser session locks on Windows now recover cleanly after interrupted or closed runs, avoiding repeated `lease_invalid` errors on retry. All supported sites now share consistent recovery after uncertain browser closes.

# AnyWeb — what changed in 0.2.43

The runtime download now follows GitHub's release redirect, so installing or updating AnyWeb fetches its runtime correctly. macOS binaries are Developer ID signed and notarized, and Windows binaries are Authenticode-signed.

# AnyWeb — what changed in 0.2.42

Hardened local vault error handling, runtime confidentiality verification, and host contract v1.2.0 support across PR Portal and BC PNP Online workflows while keeping all existing form-level resume and filling behaviors unchanged.

# AnyWeb — what changed in 0.2.41

Permanent Residence Portal General applications now save form-level checkpoints across `IMM 0008`, `IMM 5406`, `IMM 5669`, and `IMM 5562`. Resuming after a mid-run stop skips untouched completed forms, preserves manual edits made directly in the portal, and stops safely without overwriting if both the portal form and your local input changed (a fresh start remains available when you want local input to replace all forms).

Post-fill read-back now waits for dependent dropdown options (such as province-to-city lists) to finish loading before comparing saved values, and single-page navigation automatically accepts browser unload prompts cleanly.
