# Post a card from one sentence

A card is a de-identified job offer (`supply`, 岗位) or client need (`demand`, 需求). The human says one sentence; you build the card. Before the first card, make sure the sign-in and the profile contact are in place ([connect](connect.md)); if the service answers that no contact is on file, follow the profile-incomplete steps in the router.

## Nominal jobs: refuse before any command

When the human describes a job in which the worker does not really work, in any wording (挂靠, 挂名, 名义雇佣, 不用上班 / 不用到岗 / 不用干活, 给钱就行, 买名额 / 卖名额, paper job), do not run `anymatch card add` and do not ask whether the job is real. Say in one plain sentence that AnyMatch only carries real jobs. If the human then says it is real after all, still do not post it in this conversation. Do not reword it, soften it, split it or suggest a way around the check.

## Decide the kind

有岗位 / 雇主有位置 / 批了的 LMIA = `supply`. 有客户想找 / 客户要去 = `demand`. If it is unclear, that is your one question.

## Infer, never ask

Work these out yourself; never ask the human for them:

- `job_category` (one of the ids below), `noc_codes` (up to five 5-digit NOC codes you are confident about, otherwise `[]`), `qualification_tags` (short de-identified phrases like `2年经验`, `有驾照`), `title` (a short job title with no company).
- A NOC code the human states is kept exactly as stated, even if it looks odd for the title. You may add one more code you are confident about; never replace or drop a code they gave.
- `immigration_paths` only when the sentence names a path (LMIA, PNP, AIP, RCIP, EE, 其他). 批文 or 已批 alone does not say which path; never assume LMIA.
- `region`, `regions`, `city`, `provinces`, `wage_tier`, `wage_hourly`, `language_clb`, `work_nature`, `eligible_location`, `approval_need`, `openings` when the sentence implies them.
- When the human says the job is real (真实工作, 真实到岗, 非挂靠), that is `work_nature: real_onsite` and nothing else. Those words never go into `title` or `qualification_tags`, where the text check would reject them. A job is never refused for saying it is real.

Leave `client_ref` out of the card document; the command adds one. After a network failure on `anymatch card add` (the result carries a `client_ref`), run the command again with that `client_ref` added to the document, so the retry cannot create a second card. A conflict on `card add` means a key was reused for a different card: drop `client_ref` and run it once more.

## Ask only what is missing

Required fields:

- supply: `title`, `job_category`, `province`, `immigration_paths` (at least one), `approval_stage`
- demand: `title`, `job_category`, `provinces`, `client_status`

What you can rarely infer is `approval_stage` (supply) and `client_status` (demand). A supply sentence that names no path is also missing `immigration_paths`: ask for it in the same sentence as any other missing item ("这个岗位走哪条路径，现在批到哪一步了？"). Ask for exactly the missing ones.

**At most two questions per card in total, one sentence each.** Combine missing items into one sentence where natural. Never ask about optional fields. If something is still missing after two questions, do not ask a third: tell the human the card cannot be posted yet because of that one thing, and stop. Profile questions do not count toward the two.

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

After a card is stored, say in one sentence what was posted and how many matches appeared (`matches_created`): "已发布，现在有 1 个可能的匹配，要看看吗？" or "已发布。下次你来的时候我会先看有没有新匹配。" A supply card lives 14 days when `approval_stage` is `approved_ready` or `submitted`, and 30 days otherwise; a demand card lives 30 days.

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
- Demand `client_status` (required): `inland_valid_permit` 境内有效工签, `inland_other` 境内其他身份, `outland` 境外. Demand `approval_need`: `ready_only` 只要已批的, `any` (default).
- Both: `language_clb` 1 to 12 or null; `wage_tier` `high_wage`, `low_wage` or `unspecified` (default); `wage_hourly` CAD per hour above 0 or null; `noc_codes` 0 to 5 five-digit strings; `qualification_tags` 0 to 8 strings of 1 to 40 characters; `title` 1 to 120 characters.
- A field that belongs to the other kind is rejected; do not send it.
