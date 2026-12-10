# Choosing a NOC code

`noc find` returns candidates with the official NOC 2021 text. It does not
decide. Its order is a search order, and the right code is sometimes second or
third. You decide by comparing the real job with the official text.

## The test

For Express Entry (Canadian experience class and federal skilled worker), the
Immigration and Refugee Protection Regulations, ss. 87.1(2) and 75(2), ask
whether the person, in that job:

1. performed the actions in the **lead statement**; and
2. performed a **substantial number of the main duties**, including **all the
   essential duties**.

IRCC officer instructions describe essential duties as the ones that
distinguish the occupation from any other, and say duties beginning with "may"
are not usually essential. The NOC does not mark which duties are essential, so
say which ones you treated as essential and why. Other programs can have their
own test; look it up with [manual](manual.md) or [pnp](pnp.md).

The job title is not part of the test. Use it only to find candidates.

## Steps

1. **Get the real duties.** A title alone gives a list, never an answer. Ask
   for: what they do in a normal week and roughly how the time splits, where
   and for whom, who they supervise or report to, and any licence. Ask once,
   in one message. If the user only wants a quick look, say the result is
   provisional: name the likely code, mark the duties Not stated, and say
   which duties would confirm it.
2. **Prepare the text.** Translate to plain English. Remove names of people
   and employers: the text is sent to the AnyCase server. Keep the user's
   facts; do not swap in NOC wording, which would make every code look right.
3. **Search.** Write the duties to a file or pipe them in:
   `anycase noc find --title "<title>" --duties <file or -> --top-k 8 --json`.
   Each item in `results` has `noc`, `title`, `teer`, `matched_by` and the
   official text. If the title and the duties point to different work, run it
   again with the duties alone.
4. **Widen.** Read every candidate's `exclusions`: "See 12345" names the
   neighbour code for work that looks similar. If that describes this job, run
   `anycase noc show 12345 --json` and add it to the comparison. Do the same
   for a code the user or employer has in mind, and for one you expected that
   the search did not return. Judge it on the official text like the others.
5. **Compare the two to four serious candidates** with the table below.
6. **Break the tie**, then answer.

## Compare

For each serious candidate, go through the lead statement and every main duty
and mark it against the user's own facts:

| Mark | Meaning |
|---|---|
| Yes | The user described doing this |
| Partly | Some of it, or only occasionally |
| No | The user said they do not, or their facts rule it out |
| Not stated | Nobody has said; never count it as Yes |

Some groups cover several occupations, each with its own heading inside
`main_duties`. Compare only with the part that fits, not the whole list.

Drop a candidate when the lead statement does not fit, when a duty that defines
the occupation is No, or when an exclusion describes this job. Counting Yes
marks does not settle it: five side tasks do not outweigh one missing core duty.

## Break the tie

Work down this list and stop at the first one that separates the codes:

1. **Core purpose.** What is the person hired to get done, and what takes most
   of the time? Occasional tasks do not set the code.
2. **Level.** Doing the work, supervising those who do it, or managing the
   department (budget, hiring, policy) are usually three different codes. A
   "manager" title with no such duties is not a manager code.
3. **Setting and client.** For example a care facility or the client's home,
   wholesale or retail.
4. **Licence.** If the occupation is regulated and the person is not licensed,
   they were probably doing a different, often assisting, occupation. Otherwise
   `employment_requirements` describe what employers usually ask for; report a
   gap, but they are not the test above.
5. **Specific before general.** An "other ..." group applies only when no
   specific group fits.

If nothing separates them, ask **one** question whose answer would, and say
which code each answer leads to. If one job really holds two occupations, say
so and give the split; do not blend them into one code.

Never use TEER, program eligibility, draw cut-offs or wage to choose. If the
user asks for a code that helps the application more, give the code the duties
support and explain that claiming work not done is a misrepresentation risk.
Look at TEER and wages only after the code is settled.

## Answer

Keep it short and in the user's language:

- **Best fit:** code, official title, TEER, and whether it is clear, likely, or
  still depends on a missing fact.
- **Why:** the lead statement and the two or three duties that decide it, each
  beside what the user actually said.
- **Runner-up:** the code, and the one fact that rules it out or would switch
  the answer.
- **Gaps:** duties marked No or Not stated that an officer may ask about, and
  what the reference letter needs to cover. The letter must describe the real
  work in the employer's own words; do not draft duties the user has not
  confirmed, and do not copy NOC wording.
- **Version:** pass on `version_note`, and mention `noc_2026_changes` when the
  chosen code has any.

Do not give a match percentage. If `partial` is true, say the search was
incomplete and a better match may be missing. If `ambiguous` is true, the title
is officially listed under several codes (`ambiguous_codes`); compare all of
them.

## Example

User: "I'm a Marketing Manager at a small shop. I run the Instagram account,
write posts, plan promotions and report results to the owner. No staff, no
budget of my own."

- 10022 Advertising, marketing and public relations managers: the lead
  statement is planning, directing and controlling a department's activities.
  No staff, no budget, owner decides. Lead statement: No. Dropped.
- 11202 Professional occupations in advertising, marketing and public
  relations: developing and implementing campaigns and content, maintaining
  social media accounts, measuring results. Lead statement: Yes; those duties:
  Yes.

Best fit 11202, likely. Runner-up 10022, which would need real authority over a
marketing function. The title "Manager" did not decide it.
