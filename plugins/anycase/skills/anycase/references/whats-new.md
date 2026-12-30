# What's new in 1.4.5

Official case-law results now include a direct court-source link when available, along with any reproduction notice. The court filter accepts Federal Court, Federal Court of Appeal and Supreme Court of Canada.

Nothing changes in how AnyCase works for you today, and subscriptions are still not switched on. If they are switched on later, an account without an AnyCase subscription will have 20 free lookups each month instead of none. When those are used up, AnyCase will tell you when they renew and point you to https://jackyzhang.app/account/subscriptions. Calculations, document lists, local case files and sending feedback will keep working without a subscription.

# What's new in 1.4.3

Nothing changes in how AnyCase works for you today. AnyCase is now ready for subscriptions, which are not switched on. If they are switched on later, research, calculations and document lists will need an AnyCase subscription, and AnyCase will tell you and point you to https://jackyzhang.app/account/subscriptions. Local case files, signing in, health checks, updates and sending feedback will keep working without one. (Superseded: since 1.4.4 calculations and document lists would not need a subscription, and research has 20 free lookups each month.)

# What's new in 1.4.2

On Meta Muse, your sign-in now stays after Muse restarts, and a restart no longer uses up another device. All research, NOC, wage, scoring, eligibility, and document-list features work the same as before.

# What's new in 1.4.1

Updated the shared feedback and diagnostics helpers used by Tell Jacky. All research, NOC, wage, scoring, eligibility, and document-list features work the same as before.

# What's new in 1.4.0

AnyCase can now find NOC codes. Give it a job title, a description of the duties, or both, and it returns the closest official NOC 2021 occupations with the reason each one matched; `anycase noc show <code>` prints the full official definition, duties, requirements and exclusions. Your assistant then compares the real duties with the official text and tells you the best fit, the runner-up and what is still unproven. It does not choose a code because it is better for immigration. The title and duties are sent to the AnyCase server, so names are removed first.

Wage lookups now understand cities. Richmond, BC gives the Lower Mainland wage, and the answer says which area was used. When a name exists in several provinces you are asked which one, and when an area has no published wage you get the provincial figure, marked as such. LMIA checks now show the same regional wage; before, they could show the national figure.

# What's new in 1.3.9

Two corrections to what AnyCase told you before. First, scoring, eligibility, LMIA and CLB conversion are calculated on the AnyCase server, so the facts you give for them are sent there; earlier notes saying scoring inputs stay on your computer were wrong, and only the case folders and document-list evaluation (where your facts file never leaves your computer) stay local. Second, almost every command needs you to be signed in: `clb` does, and `score diff` without signing in only says whether two results are identical.

Smaller fixes: the guide now lists the right LMIA stream names (`high_wage`, `low_wage`, `global_talent`, `pr_support`) and the right result limits, invitation-round tables print in English, and the install check no longer shows a meaningless CLB table line.

# What's new in 1.3.8

AnyCase can now show past official invitation rounds for programs that invite by score: `anycase score draws <policy-id>` lists the date, stream or category, lowest score invited and number invited for Express Entry, Alberta, British Columbia, Manitoba, Ontario and Québec. Rounds limited to certain applicants are marked, and past cut-offs are shown as history, not as a prediction.

# What's new in 1.3.7

AnyCase now delegates eligibility, scoring, CLB, LMIA, and live Job Bank prevailing wage lookups (`anycase wages <noc>`) over HTTP to the unified server engine, keeping the CLI lightweight while serving all 4 new federal pathways (`federal_rcip`, `federal_fcip`, `federal_pgwp`, `federal_sowp`) and refreshed 2026 rules server-side.

macOS and Windows packages are signed again (macOS notarized, Windows Authenticode), so installs no longer show unsigned-app security warnings.

# What's new in 1.3.6

AnyCase now supports 4 additional federal immigration pathways — Rural Community Immigration Pilot (`federal_rcip`), Francophone Community Immigration Pilot (`federal_fcip`), Post-Graduation Work Permit (`federal_pgwp`), and Spousal Open Work Permit (`federal_sowp`) — alongside refreshed 2026 rules and official evidence provenance for Self-Employed Persons, Low-Wage LMIA, SINP Entrepreneur/Skilled Worker, and AAIP Worker Streams.

# What's new in 1.3.5

When you ask what AnyCase can do or invoke `/anycase` without a specific task, AnyCase now inspects its live installed capabilities and lists everything available (legal/policy/PNP research, eligibility/scoring/document lists, local case files, practitioner notes/private knowledge, feedback/support/account, and CLB conversion) instead of showing a hardcoded 3-item intro or an a/b menu.

# What's new in 1.3.4

When connecting your account, AnyCase now guides your assistant to recommend putting your email and password in a temporary local text file so your password stays out of chat history, while still accepting direct chat input if you prefer.

# What's new in 1.3.3

You can now sign in with your email and password or register a new account directly through your assistant.
If your new account needs email confirmation, your assistant can complete that step for you as well.
Portal tokens still work as before, and signing in once continues to be shared across all official tools on your computer.

# What's new in 1.3.2

AnyCase now checks quietly, at most once a day, whether a newer version is available and tells you once; it never interrupts your work.
When your assistant installs a newer version, AnyCase now replaces the old copy and removes the older leftovers automatically.
The installation repair step does the same cleanup by hand if something was left behind.
Your sign-in, settings and case files are never touched by an update.
The plugin guide now describes every command, including scoring and local case files.

# What's new in 1.3.1

The installation check now verifies offline commands before sign-in and
skips online checks until you sign in.

# What's new in 1.3.0

Scoring now requires an internet connection and AnyCase sign-in to fetch
published scoring rules. Applicant inputs are still evaluated on your device,
and `score diff` works offline. (Superseded: since 1.3.7 scoring runs on the
AnyCase server and your inputs are sent to it.)

# What's new in 1.2.13

AnyCase now reports basic usage for program, eligibility, document-list, and scoring commands: the operation, public program or policy identifier when applicable, and success or failure. Applicant profiles, documents, and file paths are not included. Local eligibility and local document-list evaluations do not report usage.

macOS and Windows packages remain unsigned and not notarized.

# What's new in 1.2.12

macOS and Windows packages are unsigned and not notarized. Your operating system may show a security warning during installation.

Atlantic Immigration Program checks: a study program delivered exactly half by distance learning is now reported as not meeting the in-person requirement (IRPR 87.3(5)(a)(iii) and IRCC agree on this), instead of unresolved. Exactly half-time language study stays unresolved because the regulation and IRCC's page word the threshold differently.

# What's new in 1.2.11

macOS and Windows packages are unsigned and not notarized. Your operating system may show a security warning during installation.

Atlantic Immigration Program checks now follow IRPR 87.3 more closely: work TEER comes from the NOC 2021 code, settlement funds are measured on the PR application date, and work authorization or exactly half-time language study stay unresolved instead of guessed. A missing fact inside a minimum, or a blank text answer, is now reported as unknown, and semantic rule reasons name the proposition that was tested.

# What's new in 1.2.10

macOS and Windows packages are unsigned and not notarized. Your operating system may show a security warning during installation.

Program descriptions now report unavailable scoring without treating it as an unknown program. Federal document assessment annotations use the evaluated list's source references, and Atlantic eligibility treats TEER 2 and 3 as equal levels under IRPR 87.3(7).

# What's new in 1.1.21

`anycase documents` now distinguishes newer source reviews and unavailable or uncertain source baselines from the active immutable document-list pin, while source updates do not silently switch that guide.

# What's new in 1.1.20

Low-wage LMIA pre-check now uses the official CMA unemployment table when the city is known, requires eight weeks of advertising, and will not silently score an LMIA file as BC PNP.

# What's new in 1.1.19

`anycase` introduces multi-program auto-discovery catalog with `programs list` and `programs describe <id>`, eliminating silent fallbacks and requiring a named program argument before evaluation.

# What's new in 1.1.18

`anycase check-eligibility` evaluates Nova Scotia Nominee Program (NSNP) streams with modernized 2026 application guides and declarative schemas.

# What's new in 1.1.17

`anycase check-eligibility` evaluates federal LMIA streams with Statistics Canada CMA unemployment and provincial median wage refusal matrices.

# What's new in 1.1.16

`anycase pnp` searches official Provincial Nominee Program policies and guides with isolated provincial scope.

# What's new in 1.1.15

Published marketplace packages verify cleanly without shipping a source Cargo manifest.

# What's new in 1.1.14

Search results now say when they were not checked against what you asked, and slow searches are given longer to finish.
