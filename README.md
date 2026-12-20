# YoronChizu (Public Opinion Map) Open Data 2024-2026

[日本語](README_ja.md)

## What is YoronChizu

YoronChizu (Public Opinion Map) is a feature of [JAPAN CHOICE](https://japanchoice.jp), the election information site run by the Japanese non-profit Mielka. Users vote anonymously on issues taken from each party's manifesto, and the votes are drawn as a map of how opinions are distributed. The server side runs [Polis](https://github.com/compdemocracy/polis). For how it works and what we learned in 2024, see the README of the [2024 repository](https://github.com/mielka/yoronchizu2024-data); the source code is at [mielka/yoronchizu2024](https://github.com/mielka/yoronchizu2024).

This repository holds the voting data of the three national elections for which YoronChizu was open, all in the current Polis export format.

| Year | Election (election day) | Topics | Statements | Vote rows | of which by election day | Voters summed over topics | Votes cast (JST) |
|---|---|---:|---:|---:|---:|---:|---|
| 2024 | 50th House of Representatives general election (2024-10-27) | 7 | 84 | 105,124 | 98,137 | 11,880 | 2024-10-15 – 2024-11-04 |
| 2025 | 27th House of Councillors regular election (2025-07-20) | 7 | 85 | 439,722 | 388,710 | 33,213 | 2025-07-03 – 2026-01-31 |
| 2026 | 51st House of Representatives general election (2026-02-08) | 4 | 56 | 136,871 | 132,911 | 10,484 | 2026-01-30 – 2026-02-11 |

"Vote rows" includes re-votes. "Voters summed over topics" adds up the voters of each topic and is not a count of people: participant ids are assigned per topic, and no column links a person across topics.

This repository is licensed under CC BY 4.0 ([LICENSE](LICENSE)). For usage, see [README.ipynb](README.ipynb).

## Files

```
conversations.csv            the 18 topics
operator-participants.csv    participants entered by the operators and for party positions (we recommend excluding them)
statement-edits.csv          statements whose wording was changed during voting (7 statements in 2025)
<year>/zid<n>-<conversation id>/   one topic (one Polis conversation)
    summary.csv
    comments.csv
    votes.csv
    participant-votes.csv
    comment-groups.csv
    format.json
```

| Folder | Topic | Statements | Voters | In groups | Groups | Vote rows |
|---|---|---:|---:|---:|---:|---:|
| `2024/zid26-32ffrfvrrf/` | Political funding reform（政治資金規制改革） | 8 | 1,239 | 995 | 2 | 8,900 |
| `2024/zid28-35r8w9kkfp/` | Taxation（税制） | 18 | 1,355 | 1,073 | 4 | 20,061 |
| `2024/zid29-42pditmrma/` | Social security (pensions, healthcare)（社会保障（年金・医療）） | 11 | 1,940 | 1,482 | 2 | 18,050 |
| `2024/zid30-69rmeiumcr/` | Economic policy and rising prices（経済政策・物価高対策） | 7 | 4,403 | 3,527 | 4 | 28,510 |
| `2024/zid31-3dzkftnmrm/` | Energy policy（エネルギー政策） | 8 | 1,070 | 890 | 2 | 7,958 |
| `2024/zid34-77anwcwh4b/` | Constitution（憲法） | 12 | 1,583 | 1,292 | 3 | 16,881 |
| `2024/zid38-3zwj5fwytm/` | Digital democracy（デジタル民主主義） | 20 | 290 | 230 | 4 | 4,764 |
| `2025/zid46-5kucama9vy/` | Environment and energy（環境・エネルギー） | 7 | 2,248 | 2,026 | 2 | 15,378 |
| `2025/zid48-6awww43xxn/` | Economy, taxation and employment（経済・税制・雇用） | 18 | 12,846 | 10,561 | 3 | 204,400 |
| `2025/zid49-7cdcyjmsyh/` | Foreign affairs and security（外交・安全保障） | 20 | 4,616 | 4,016 | 2 | 85,374 |
| `2025/zid50-6dfbivv4hm/` | Local government and regional policy（地方自治・地域政策） | 10 | 2,210 | 1,979 | 3 | 21,277 |
| `2025/zid51-99y92pjk4z/` | Education, child-rearing and social security（教育・子育て・社会保障） | 13 | 4,723 | 4,285 | 3 | 58,795 |
| `2025/zid52-3rdyhjcbxx/` | Diversity and human rights（多様性・人権） | 8 | 4,354 | 4,002 | 2 | 34,997 |
| `2025/zid53-2kkcytbbps/` | Science, technology, IT and infrastructure（科学技術・IT・インフラ） | 9 | 2,216 | 2,038 | 2 | 19,501 |
| `2026/zid76-7sfbub9can/` | Economy, public finance, taxation and employment（経済・財政・税制・雇用） | 20 | 4,526 | 3,392 | 2 | 72,316 |
| `2026/zid77-3x3ancmrtc/` | Foreign affairs and security（外交・安全保障） | 19 | 2,140 | 1,653 | 2 | 34,167 |
| `2026/zid78-98xdmajxvb/` | Education, child-rearing and social security（教育・子育て・社会保障） | 8 | 1,985 | 1,730 | 3 | 14,952 |
| `2026/zid79-3t4j7mpbm8/` | Diversity and human rights（多様性・人権） | 9 | 1,833 | 1,546 | 2 | 15,436 |

### Files of one topic

The format is the official Polis export (`polis-export/1`). The columns are described in [Polis's export-format.md](https://github.com/compdemocracy/polis/blob/edge/docs/export-format.md).

| File | Contents |
|---|---|
| `summary.csv` | Title, URL, number of voters (`voters`), voters in groups (`voters-in-conv`), statements, groups, and the vote sign declaration (`vote-convention`) |
| `comments.csv` | Statements with agree and disagree counts. The counts include every row, re-votes included (as the official export does) |
| `votes.csv` | One row per vote, re-votes included. Timestamps in seconds (UNIX time) |
| `participant-votes.csv` | Each participant's latest vote on each statement, and the participant's group (`group-id`) |
| `comment-groups.csv` | Vote counts per statement and group, from latest votes. `group-a` is `group-id` 0, `group-b` is 1, and so on |
| `format.json` | Format declaration |

**Votes are agree = 1, disagree = -1, 0 = neutral / skip.** This is the opposite sign of `data/votes.csv` in the 2024 repository, which is in the raw Polis database form.

- 0 is used both for "neutral" (どちらでもない) and for "I don't know, skip this statement" (わからないのでこの設問はスキップ) on the YoronChizu screen. It is the same value as "pass" in other Polis conversations, but the meaning on screen differs
- Participant ids (`voter-id`, `participant`) start from 0 in each topic. The same id in different topics is a different person
- All statements were entered by the operators; there are no user-submitted statements
- `url` in `summary.csv` is the conversation on the production Polis server, which has been shut down

### Groups

The groups are the ones Polis computed at the time for the site. They were not recomputed here.

- 2024: the results saved for the site, a few hours to a day before each topic's last vote (`groups_last_vote_jst` in `conversations.csv`). The 4 participants who voted after that (1 in zid 26, 1 in zid 30, 2 in zid 38) have an empty `group-id` even with 7 or more votes
- 2025 and 2026: the last results left in the Polis database. For 2025 these are not the results shown on the site (as of 2025-07-27); 91.7–99.9% of participants are in the same group
- Participants with an empty `group-id` mostly have fewer than 7 votes and were not included in the group computation

### `conversations.csv`

| Column | Contents |
|---|---|
| `year`, `election`, `election_day` | Year, election, election day |
| `zid` | Internal Polis conversation number |
| `conversation_id` | Polis conversation id |
| `topic`, `topic_en` | Topic |
| `folder` | Folder holding the files |
| `comments`, `voters`, `voters_in_conv`, `groups` | Same numbers as `summary.csv` |
| `vote_rows`, `vote_rows_by_election_day` | Vote rows, and those up to the end of election day (JST) |
| `first_vote_jst`, `last_vote_jst` | Times of the first and last vote (JST) |
| `groups_source`, `groups_last_vote_jst` | Where the groups come from (`site-math-2024-11-21`: results shown on the site in 2024; `polis-db-final`: last results in the database), and for 2024 the last vote included in that computation |
| `site_results_last_vote_jst`, `vote_rows_by_site_results` | Time of the last vote included in the results shown on the site, and the vote rows up to that time (see "Votes after the results shown on the site") |
| `report_id` | Polis report id (2025 and 2026 only) |

## Notes for analysis

### Operator and party participants

Some participants are not ordinary users. We recommend excluding them; their ids are in `operator-participants.csv`.

| role | Meaning | 2024 (participants / vote rows) | 2025 (participants / vote rows) | 2026 (participants / vote rows) |
|---|---|---:|---:|---:|
| `operator` | operator (automatic 0 when a statement was added) | 7 / 84 | 7 / 85 | 4 / 56 |
| `party` | party positions | 54 / 576 | 70 / 850 | 44 / 616 |
| `test` | apparent pre-launch test participants | — | 61 / 708 | 25 / 355 |
| `before-release` | voted before the topic was published on the site (2026 only) | — | — | 18 / 257 |

- `operator`: participant 0. When a statement is added, Polis automatically casts one 0 vote
- `party`: to build the initial screen (map and groups) before ordinary users started voting, the operators entered each party's positions as a participant. In all three years these votes come before the first ordinary user's vote. The party icons on the site's map were placed from party positions held on the site side, not from these votes. `party` is the icon name on the site. Parties with identical positions sometimes share one icon (e.g. `jimin_koumei`); where they were entered separately, one participant carries several names (separated by `|`)
- **In 2025 the party votes do not correctly reflect the parties' positions, because we forgot to turn off Polis's shuffling of the statement order.** This made the early visualization, when there were few votes, slightly random. The party icons on the site did not use the values of these votes, so they were shown correctly. These votes are only 0.19% of the final data, so we think their effect on the final visualization is very small
- `test`: participants with ids before the parties, such as ones who gave the same value to every statement; apparently tests before launch
- `before-release`: in 2026, participants whose first vote was before the topics were published on the site at 2026-01-31 09:25 JST (excluding the other roles)
- This list was found from vote patterns and times. Other participants sometimes match a party's pattern, but they cannot be told apart from coincidence and are not listed

### Voting period of 2025

The 2025 topics opened on 2025-07-03 and stayed open after election day. Polis was stopped from 2025-09-20 to 2026-01-24, so there are no votes then. Between 2026-01-25, when Polis was restarted for the January 2026 general election, and 2026-01-31 09:25, when the site's YoronChizu page was switched to the 2026 topics, the 2025 topics received votes too (21,102 rows). People who came in that window visited the site ahead of the 2026 general election and answered the statements written for the 2025 upper house election.

### Votes after the results shown on the site

This repository includes every vote, including those that were not part of the results shown on the site. The site's results used votes up to `site_results_last_vote_jst` in `conversations.csv` (2024-11-03 to 04 for 2024, 2025-07-27 for 2025, the morning of 2026-02-10 for 2026). Participants who came after that point sometimes vote differently from those before. The difference is clearest in 2025.

| Topic | Site results as of (JST) | Participants before | Participants who came later | Vote rows after | Statements whose agree rate differs beyond chance | Largest change in agree rate (before → after) |
|---|---|---:|---:|---:|---:|---|
| `2024/zid26-32ffrfvrrf/` Political funding reform | 2024-11-04 10:12 | 1,228 | 1 | 8 | — | — |
| `2024/zid28-35r8w9kkfp/` Taxation | 2024-11-04 22:05 | 1,345 | 0 | 0 | — | — |
| `2024/zid29-42pditmrma/` Social security (pensions, healthcare) | 2024-11-04 15:01 | 1,930 | 0 | 0 | — | — |
| `2024/zid30-69rmeiumcr/` Economic policy and rising prices | 2024-11-04 21:14 | 4,392 | 1 | 7 | — | — |
| `2024/zid31-3dzkftnmrm/` Energy policy | 2024-11-04 22:06 | 1,060 | 0 | 0 | — | — |
| `2024/zid34-77anwcwh4b/` Constitution | 2024-11-04 11:52 | 1,573 | 0 | 0 | — | — |
| `2024/zid38-3zwj5fwytm/` Digital democracy | 2024-11-03 13:54 | 286 | 3 | 29 | — | — |
| `2025/zid46-5kucama9vy/` Environment and energy | 2025-07-27 17:50 | 2,009 | 221 (of which Jan 2026: 117) | 1,700 | 2 / 7 | statement 3: 53.3% → 66.2% |
| `2025/zid48-6awww43xxn/` Economy, taxation and employment | 2025-07-27 17:57 | 11,984 | 841 (of which Jan 2026: 482) | 14,719 | 5 / 18 | statement 2: 62.0% → 46.1% |
| `2025/zid49-7cdcyjmsyh/` Foreign affairs and security | 2025-07-27 20:06 | 4,119 | 475 (of which Jan 2026: 261) | 9,794 | 2 / 20 | statement 12: 24.3% → 37.4% |
| `2025/zid50-6dfbivv4hm/` Local government and regional policy | 2025-07-27 17:48 | 1,988 | 203 (of which Jan 2026: 111) | 2,175 | 2 / 10 | statement 8: 78.6% → 67.0% |
| `2025/zid51-99y92pjk4z/` Education, child-rearing and social security | 2025-07-27 17:50 | 4,366 | 337 (of which Jan 2026: 179) | 4,342 | 3 / 13 | statement 5: 21.7% → 35.5% |
| `2025/zid52-3rdyhjcbxx/` Diversity and human rights | 2025-07-27 17:49 | 3,916 | 418 (of which Jan 2026: 222) | 3,704 | 3 / 8 | statement 7: 52.8% → 38.7% |
| `2025/zid53-2kkcytbbps/` Science, technology, IT and infrastructure | 2025-07-27 17:51 | 1,949 | 249 (of which Jan 2026: 133) | 2,408 | 2 / 9 | statement 3: 59.3% → 70.5% |
| `2026/zid76-7sfbub9can/` Economy, public finance, taxation and employment | 2026-02-10 09:22 | 4,476 | 26 | 581 | — | — |
| `2026/zid77-3x3ancmrtc/` Foreign affairs and security | 2026-02-10 09:16 | 2,102 | 15 | 312 | — | — |
| `2026/zid78-98xdmajxvb/` Education, child-rearing and social security | 2026-02-10 07:15 | 1,952 | 11 | 81 | — | — |
| `2026/zid79-3t4j7mpbm8/` Diversity and human rights | 2026-02-10 09:23 | 1,790 | 21 | 181 | — | — |

- Participant counts are summed over topics. Participant ids are per topic, so one person who answered two topics counts twice; the data has no id linking the same person across topics
- "Before" means participants whose first vote was at or before the site results' time, counted with their latest vote up to that time. "Came later" means participants whose first vote was after it. Operator and party participants are excluded
- "Differs beyond chance" means |z| ≥ 3 in a two-proportion test of the agree rates. Agree rate = agree / (agree + disagree + 0)
- Topics with fewer than 30 later participants are not compared
- In 2025, the later participants came either between 2025-07-27 and 09-19 or between 2026-01-25 and 01-31. Split by arrival period, they differ about twice as much as the arrival periods within the earlier participants (07-03 to 07-27 split into four) differ from one another (6.5–6.8 vs 2.5–4.0 points in per-statement difference)
- It is not the same people changing their minds: in 2025 only 125 vote rows are re-votes by earlier participants that changed the value
- Why they differ (different people, or opinions shifting over half a year) cannot be told from this data
- To reproduce the results shown on the site, or to use the data as "YoronChizu at the election", filter `votes.csv` on `timestamp` up to `site_results_last_vote_jst` (or election day). Including the later votes moves the 2025 results a little (up to 1.4 points in the per-statement agree rate of grouped participants)

### 2025 votes on 2024 topics

Three 2024 topics (political funding reform, constitution, digital democracy) were still listed on the site during the 2025 upper house election and received votes. Those votes are not in this repository; the 2024 data ends on 2024-11-04.

### Statements reworded during voting

Seven 2025 statements were reworded between 2025-07-08 and 07-09. The texts in this repository are the reworded ones; the earlier wording is in `statement-edits.csv`. `seen_before_jst` and `seen_after_jst` are times, from the site's records of imported statements, at which the old and new wording were seen.

| Topic | Statement | Before | After |
|---|---:|---|---|
| 2025/zid48-6awww43xxn Economy, taxation and employment | 2 | 現在の物価高への対応として、時限的な消費税率引き下げるべきだ | 現在の物価高への対応として、時限的な消費税率引き下げを実施すべきだ |
| 2025/zid48-6awww43xxn Economy, taxation and employment | 3 | 現在の物価高への対応として、食料品など範囲を限定した消費税率引き下げるべきだ | 現在の物価高への対応として、食料品など範囲を限定して消費税率を引き下げるべきだ |
| 2025/zid48-6awww43xxn Economy, taxation and employment | 4 | 消費税を減税する場合、その財源を赤字国債によって賄うべきか | 消費税を減税する場合、その財源を赤字国債によって賄うべきだ |
| 2025/zid48-6awww43xxn Economy, taxation and employment | 6 | 最低賃金を全国一律で直ちに1500円に引き上げるべきだ | 最低賃金を全国一律で直ちに1,500円に引き上げるべきだ |
| 2025/zid48-6awww43xxn Economy, taxation and employment | 13 | TPPなど、低関税・無関税の自由貿易ネットワークを今後もますます拡大させていくべきだ。 | TPPなど、低関税・無関税の自由貿易ネットワークを今後もますます拡大させていくべきだ |
| 2025/zid48-6awww43xxn Economy, taxation and employment | 15 | 労働時間について、現在の法制度（1日8時間、週40時間）を改め、例えば週休3日制の導入など、日にちの時間や、企業・労働者ごと柔軟化すべきだ | 労働時間について、現在の法制度（1日8時間、週40時間）を改め、例えば週休3日制の導入や、1日当たりの労働時間変更など、企業・労働者ごとに柔軟化すべきだ |
| 2025/zid49-7cdcyjmsyh Foreign affairs and security | 1 | 警察など国の機関がサイバー攻撃を先制的に無力化等ができる能動的サイバー防御は必要だ | 警察などの国の機関が、サイバー攻撃を先制的に無力化できる能動的サイバー防御は必要だ |

## Relation to the 2024 repository

`data/` in the 2024 repository ([mielka/yoronchizu2024-data](https://github.com/mielka/yoronchizu2024-data)) is in the raw Polis database form (agree = -1, timestamps in milliseconds). `2024/` here converts the same votes to the Polis export format and adds the groups shown on the site. The 2025 and 2026 data were built the same way from database exports in the same form.

## Personal information

Only per-topic participant ids, votes, vote times (seconds) and groups are published. No email addresses, IP addresses or other identifying information are included.
