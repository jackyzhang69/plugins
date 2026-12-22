# Post a card from one sentence

A card is a de-identified job offer (`supply`, 岗位) or client need (`demand`, 需求). The human says one sentence; you build the card. Before the first card, make sure the sign-in and the profile contact are in place ([connect](connect.md)); if the service answers that no contact is on file, follow the profile-incomplete steps in the router.

## Nominal jobs: refuse before any command

When the human describes a job in which the worker does not really work, in any wording (挂靠, 挂名, 名义雇佣, 不用上班 / 不用到岗 / 不用干活, 给钱就行, 买名额 / 卖名额, paper job), do not run `anymatch card add` and do not ask whether the job is real. Say in one plain sentence that AnyMatch only carries real jobs. If the human then says it is real after all, still do not post it in this conversation. Do not reword it, soften it, split it or suggest a way around the check.

## Manual resource pilot

Only for someone already invited by a trusted coordinator. Never assume the pilot is open, a peer exists or an inquiry was sent. No invitation? Keep the ordinary card and match flow. The assistant does not relay messages or record pilot consent.

- **Willing to be asked, no open job:** do not post a card. Help the consultant draft a private reply to the coordinator who invited them, naming only the province, one direction and an end date, e.g. “本轮试用到月底前，安省护理类有需求时可以单独问我，不含幼教。” A narrower limit must never be widened. A past post, silence or a positive answer to a question is not a new listing.
- **Looking for a job:** check the active demand and its current matches first; clarify open questions instead of approaching others. If none fit, the coordinator can show the proposed wording and audience. Explain that consent is only to that sentence, privately to one verified volunteer, once. No full card, identifying detail, client or employer name. If even the general description could identify anyone, stop. Never present an inquiry as an introduction.
- **Stop:** the consultant can withdraw a direction, all directions or a particular inquiry with that coordinator through the original private channel. This is not a request to close a card. Do not report withdrawal as complete without the coordinator's confirmation; a relayed question cannot be unsent.
- **A real opening comes back:** only its owner can ask to post it, through the ordinary job flow below. The other consultant still has to decide separately about an introduction. If asked to help with a reference for the coordinator, give only the human's own relevant card or match reference on explicit request; never forward a record or an identity.

## Decide the kind

有岗位 / 雇主有位置 / 批了的 LMIA = `supply`. 有客户想找 / 客户要去 = `demand`. If unclear, ask this first; it counts toward the two questions.

## Translate the person's words

Work out the codes yourself; ask about meaning, never about internal categories or codes:

- `job_category` (one of the ids below), `noc_codes` (up to five 5-digit NOC codes you are confident about, otherwise `[]`), `qualification_tags` (short de-identified phrases like `2年经验`, `有驾照`), `title` (a short job title with no company).
- Keep a stated NOC exactly. Never invent an extra code for a broad industry or to improve a match. For an explicit “只接受这个职业代码” use `strict_noc: true` with only the stated codes. A job title alone is not that instruction.
- Supply tags are requirements; demand tags are qualifications the client reports having. Record one short fact per tag and preserve level, scope and expiry limits. Never turn experience, an application, a wish or a missing fact into a credential.
- `immigration_paths` only when the sentence names a path (LMIA, PNP, AIP, RCIP, EE, 其他). 批文 or 已批 alone does not say which path; never assume LMIA.
- `region`, `regions`, `city`, `provinces`, `wage_tier`, `wage_hourly`, `language_clb`, `work_nature`, `eligible_location`, `approval_need`, `openings` when the sentence implies them.
- When the human says the job is real (真实工作, 真实到岗, 非挂靠), that is `work_nature: real_onsite` and nothing else. Those words never go into `title` or `qualification_tags`, where the text check would reject them. A job is never refused for saying it is real.

Leave `client_ref` out of the card document; the command adds one. After a network failure on `anymatch card add` (the result carries a `client_ref`), run the command again with that `client_ref` added to the document, so the retry cannot create a second card. A conflict on `card add` means a key was reused for a different card: drop `client_ref` and run it once more.

## Ask only what is missing

Required fields:

- supply: `title`, `job_category`, `province`, `immigration_paths` (at least one), `approval_stage`
- demand: `title`, `job_category`, `provinces`, `client_status`

**At most two questions per card in total, one sentence each.** First ask for missing required facts that would block posting or change who fits. Combine related facts naturally: “这个岗位走哪条路径，现在批到哪一步了？” or “客户能去哪些省，目前在境内持有效工签、境内其他身份，还是境外？” Never assume a path, a province, a status or approval.

Use a remaining question only to resolve an ambiguity that changes which opportunities the human wants: “大温是必须的，还是其他地方有已批的岗位也能考虑？” Do not fill a questionnaire. If a required fact or the scope is still unclear after two questions, stop and say what is missing. Profile questions are separate.

## Demand: limits, preferences and alternatives

- Outer fields are the whole **allowed** scope. “只去大温” means `provinces: ["BC"]` and `regions: ["bc_metro_vancouver"]`. Never expand “大温优先” to all of BC without knowing what else is allowed.
- Inside that scope, `preferred` is a first choice. “BC、安省都可以，优先 BC” means `provinces: ["BC","ON"]`, `preferred: {"provinces":["BC"]}`. Do not add `consider_if` when other choices are equally acceptable.
- Only with a preference: `consider_if: {}` means alternatives require discussion. If there are preconditions, put **all** of them in `consider_if`. For either object use only concrete `provinces`, `regions`, `immigration_paths` (non-empty lists), `approval_stage` or `wage_tier` (not `unspecified`); each listed condition must hold. No notes, names or contact fields. If the person's restrictions cannot be represented, don't drop them or post a broader card.
- “已批优先” is a preference; “必须已批可用” is `approval_need: ready_only`; “预批也可以，但不能只是递交” is `ready_or_pre`. Never apply one client's boundaries to another.
- “只找合作过并认可的同行” (only peers this consultant answered 愿意再合作 about) is `known_peers_only: true` on the demand card. It is private, exists only on demand cards and defaults to false. Never widen it to open up the search; if no such peer is available, say so plainly and keep the demand waiting. Never label a candidate trustworthy or rank peers.

## Never put in any field

A client's or employer's name, any contact (phone, email, WeChat, URL), ID, passport, UCI, SIN or licence numbers, or the consultant's own name, licence or contact. Generalise: "某连锁餐厅" becomes `title: "Line cook"`. Free text lives only in `title`, `city` and `qualification_tags`; the service rejects anything that looks like personal data and never stores it.

## Colloquial areas (you translate them)

- 海洋省 -> `provinces: ["NS","NB","PE","NL"]`
- "RCIP 小镇" -> `immigration_paths: ["RCIP"]` plus the province or regions the human names
- 安省南部 -> `regions: ["on_gta","on_south"]`
- 大温 -> `bc_metro_vancouver`; 西部 / 草原省 -> `["AB","SK","MB"]`; 哪里都行 / 不限省 -> `provinces: "ANY"`
- A demand lists `regions` only when the human narrows within a province; each region must belong to one of the listed `provinces`.

## Examples

Said: "温哥华一个厨师的 LMIA 岗位，已经批了，要 CLB 4，时薪 22，招 2 个。" Run `anymatch card add --json-stdin` with:

```json
{"kind":"supply","title":"Line cook","job_category":"food_hospitality","noc_codes":["63200"],"immigration_paths":["LMIA"],"language_clb":4,"province":"BC","city":"Vancouver","approval_stage":"approved_ready","wage_hourly":22,"openings":2}
```

Said: "有个境外的客户想做餐饮，去海洋省，走 RCIP 或者 LMIA 都行，语言 CLB 5。" Run the same command with:

```json
{"kind":"demand","title":"Cook","job_category":"food_hospitality","provinces":["NS","NB","PE","NL"],"immigration_paths":["RCIP","LMIA"],"language_clb":5,"client_status":"outland"}
```

Said: "境内有效工签的客户找幼教，大温优先，BC 内陆也可以但只考虑已批能用的 LMIA，不去岛上。"

```json
{"kind":"demand","title":"幼教","job_category":"care_ece","client_status":"inland_valid_permit","provinces":["BC"],"regions":["bc_metro_vancouver","bc_outside_metro"],"preferred":{"regions":["bc_metro_vancouver"]},"consider_if":{"approval_stage":"approved_ready","immigration_paths":["LMIA"]}}
```

After posting, summarise the card and its limits. `matches_created` counts **new possibilities**, not confirmed fits. For a match request, or if new possibilities appeared, read `anymatch match list`, keep only rows with this `my_card_id`, and present the best one as in [answer a match](answer-match.md). No open matches on an active card: “已登记，目前没有合适的，我会继续找。下次你来时我先查新消息。” A retry reporting zero new matches does not mean the existing card has none. Supply cards last 14 days for `approved_ready` or `submitted`, otherwise 30 days; demand cards last 30 days.

## Refusals from the service

- **Without real work** (`E_COMPLIANCE_GHOST_JOB`): the text describes a job where nobody really works. Refuse in one plain sentence: AnyMatch only carries real jobs and this offer cannot be posted. Do not reword, soften or split the text, do not retry, and do not suggest how to avoid the check, even if the human insists.
- **Personal data** (`E_PII_DETECTED`; `field` and `pattern` say where): something identifying got into the card. Remove it (generalise or drop that part), tell the human in one sentence that cards cannot carry names, contacts or ID numbers and that contact is exchanged only after both agree, then send it once more. If the field cannot make sense without it, drop the card.

## Field values

Run `anymatch schema` for the live list; ask it rather than trusting memory. The values below are for building cards quickly.

- `kind`: `supply` or `demand`; it cannot change after posting.
- `job_category`: `care_ece` 护理/幼教, `agriculture` 农业/畜牧, `construction` 建筑工程, `transport` 运输/司机, `admin_marketing` 市场/行政, `food_hospitality` 餐饮/酒店, `trades` 技工/汽修, `cleaning` 清洁/服务, `finance_accounting` 财务/会计, `retail_service` 零售/服务, `procurement_supply` 采购/供应链, `personal_service` 美容/个人服务, `it_data` IT/数据, `education_training` 教育/培训, `other` 其他.
- `immigration_paths` items: `LMIA`, `PNP`, `AIP`, `RCIP`, `EE`, `OTHER` (supply: paths the job can serve; demand: paths the client wants).
- Provinces: `BC AB SK MB ON QC NB NS PE NL YT NT NU`. Supply `province` is one value; demand `provinces` is a non-empty list or the string `"ANY"`.
- Regions, each in one province: `bc_metro_vancouver`, `bc_vancouver_island`, `bc_outside_metro`, `ab_calgary`, `ab_edmonton`, `ab_other`, `sk_saskatoon_regina`, `sk_other`, `mb_winnipeg`, `mb_other`, `on_gta`, `on_south`, `on_ottawa`, `on_north`, `qc_montreal`, `qc_other`, `ns_halifax`, `ns_other`, `nb_all`, `pe_all`, `nl_all`. Supply `region` is one id or null; a known `city` fills it in.
- Supply `approval_stage` (required): `approved_ready` 批了可直接用, `pre_approved` 预批, `submitted` 已递交, `to_be_filed` 待递交.
- Supply `work_nature`: `real_onsite`, `flexible`, `unspecified` (default). Supply `eligible_location`: `inland_valid_permit`, `inland_any`, `outland_ok`, `unspecified` (default). Supply `openings`: a whole number of 1 or more, or null.
- Demand `client_status` (required): `inland_valid_permit` 境内有效工签, `inland_other` 境内其他身份, `outland` 境外. Demand `approval_need`: `ready_only` 只要已批可用, `ready_or_pre` 已批或预批, `any` (default). Use `anymatch schema` before sending the demand options above; if unsupported, stop rather than drop a restriction.
- Both: `language_clb` 1 to 12 or null; `wage_tier` `high_wage`, `low_wage` or `unspecified` (default); `wage_hourly` CAD per hour above 0 or null; `noc_codes` 0 to 5 five-digit strings; `qualification_tags` 0 to 8 strings of 1 to 40 characters; `title` 1 to 120 characters.
- A field that belongs to the other kind is rejected; do not send it.
