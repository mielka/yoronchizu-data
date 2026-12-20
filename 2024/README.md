# YoronChizu 2024 (50th House of Representatives general election)

[日本語](README_ja.md) · [Top README](../README.md)

- Election: 50th House of Representatives general election (election day 2024-10-27)
- 7 topics, 84 statements
- 105,124 vote rows (98,137 by election day)
- Voters summed over topics: 11,880
- Votes cast (JST): 2024-10-15 16:12 – 2024-11-04 23:54

![The 2024 screen for economic policy and rising prices: from left, the card for answering a statement, the opinion map, and a group's description](zid30-69rmeiumcr/screen.png)

The screen for economic policy and rising prices (the last 2024 version of the site's source, run locally). The map shows the last results on the site (as of 2024-11-04), with four groups. In 2024 the third part of the screen differs from 2025 and 2026: each group has an AI description and its characteristic statements. The other topics' screens are in the README of each folder in the table below.

This was the first YoronChizu. How it works and what we learned this year are in the README of the [2024 repository](https://github.com/mielka/yoronchizu2024-data).

| Folder | Topic | Statements | Voters | In groups | Groups | Vote rows |
|---|---|---:|---:|---:|---:|---:|
| [`zid26-32ffrfvrrf/`](zid26-32ffrfvrrf/) | Political funding reform（政治資金規制改革） | 8 | 1,239 | 995 | 2 | 8,900 |
| [`zid28-35r8w9kkfp/`](zid28-35r8w9kkfp/) | Taxation（税制） | 18 | 1,355 | 1,073 | 4 | 20,061 |
| [`zid29-42pditmrma/`](zid29-42pditmrma/) | Social security (pensions, healthcare)（社会保障（年金・医療）） | 11 | 1,940 | 1,482 | 2 | 18,050 |
| [`zid30-69rmeiumcr/`](zid30-69rmeiumcr/) | Economic policy and rising prices（経済政策・物価高対策） | 7 | 4,403 | 3,527 | 4 | 28,510 |
| [`zid31-3dzkftnmrm/`](zid31-3dzkftnmrm/) | Energy policy（エネルギー政策） | 8 | 1,070 | 890 | 2 | 7,958 |
| [`zid34-77anwcwh4b/`](zid34-77anwcwh4b/) | Constitution（憲法） | 12 | 1,583 | 1,292 | 3 | 16,881 |
| [`zid38-3zwj5fwytm/`](zid38-3zwj5fwytm/) | Digital democracy（デジタル民主主義） | 20 | 290 | 230 | 4 | 4,764 |

## Groups

The results saved for the site, a few hours to a day before each topic's last vote (`groups_last_vote_jst` in `conversations.csv`). The 4 participants who voted after that (1 in zid 26, 1 in zid 30, 2 in zid 38) have an empty `group-id` even with 7 or more votes.

## Operator and party participants

| role | Meaning | 2024 (participants / vote rows) |
|---|---|---:|
| `operator` | operator (automatic 0 when a statement was added) | 7 / 84 |
| `party` | party positions | 54 / 576 |

- Digital democracy (zid 38) has no party participants. The parties' manifestos said too little about it, so the operators wrote the statements and no party icons were shown

## Votes after the results shown on the site

The site's results used votes up to 2024-11-03 to 04. How the comparison is made is in the [top README](../README.md).

| Topic | Site results as of (JST) | Participants before | Participants who came later | Vote rows after | Statements whose agree rate differs beyond chance | Largest change in agree rate (before → after) |
|---|---|---:|---:|---:|---:|---|
| `zid26-32ffrfvrrf/` Political funding reform | 2024-11-04 10:12 | 1,228 | 1 | 8 | — | — |
| `zid28-35r8w9kkfp/` Taxation | 2024-11-04 22:05 | 1,345 | 0 | 0 | — | — |
| `zid29-42pditmrma/` Social security (pensions, healthcare) | 2024-11-04 15:01 | 1,930 | 0 | 0 | — | — |
| `zid30-69rmeiumcr/` Economic policy and rising prices | 2024-11-04 21:14 | 4,392 | 1 | 7 | — | — |
| `zid31-3dzkftnmrm/` Energy policy | 2024-11-04 22:06 | 1,060 | 0 | 0 | — | — |
| `zid34-77anwcwh4b/` Constitution | 2024-11-04 11:52 | 1,573 | 0 | 0 | — | — |
| `zid38-3zwj5fwytm/` Digital democracy | 2024-11-03 13:54 | 286 | 3 | 29 | — | — |

- No topic this year has 30 or more later participants, so none is compared

## 2025 votes on 2024 topics

Three 2024 topics (political funding reform, constitution, digital democracy) were still listed on the site during the 2025 upper house election and received votes. Those votes are not in this repository; the 2024 data ends on 2024-11-04.

## Relation to the 2024 repository

`data/` in the 2024 repository ([mielka/yoronchizu2024-data](https://github.com/mielka/yoronchizu2024-data)) is in the raw Polis database form (agree = -1, timestamps in milliseconds). This folder converts the same votes to the Polis export format and adds the groups shown on the site. The 2025 and 2026 data were built the same way from database exports in the same form.
