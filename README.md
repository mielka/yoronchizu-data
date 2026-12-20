# YoronChizu (Public Opinion Map) Open Data 2024-2026

[日本語](README_ja.md)

## What is YoronChizu

YoronChizu (Public Opinion Map) is a feature of [JAPAN CHOICE](https://japanchoice.jp), the election information site run by the Japanese non-profit Mielka. Users vote anonymously on issues taken from each party's manifesto, and the votes are drawn as a map of how opinions are distributed. The server side runs [Polis](https://github.com/compdemocracy/polis). For how it works and what we learned in 2024, see the README of the [2024 repository](https://github.com/mielka/yoronchizu2024-data); the source code is at [mielka/yoronchizu2024](https://github.com/mielka/yoronchizu2024).

![The YoronChizu screen: from left, the card for answering a statement, the opinion map, and agreement by group](2026/zid76-7sfbub9can/screen.png)

The 2026 screen for economy, public finance, taxation and employment (on a smartphone, captured from the live site on 2026-12-20). Each topic's screen is in the README of the topic's folder. From left:

- The card for answering a statement: agree, neutral (どちらでもない), disagree, and "I don't know, skip this statement" (わからないのでこの設問はスキップ). In this repository's votes, agree = 1, disagree = -1, and the other two are 0
- The opinion map: dots are Polis's base clusters (small bundles of nearby participants), and the shaded regions are Polis groups. Group names are AI summaries of each group's features. Party icons place each party's positions on the map. As you answer, your own icon moves on the map
- Agreement by group: the share of each answer overall and in each group. Bars use the colors of the answer buttons (green = agree, gray = neutral, red = disagree). "Common opinions" (共通の意見) are not a simple majority: they are chosen by a score that multiplies the agree and disagree shares of each group, so a statement that one group strongly opposes is not chosen (from the site's explanation)

This repository holds the voting data of the three national elections for which YoronChizu was open, all in the current Polis export format.

| Year | Election (election day) | Topics | Statements | Vote rows | of which by election day | Voters summed over topics | Votes cast (JST) |
|---|---|---:|---:|---:|---:|---:|---|
| [2024](2024/README.md) | 50th House of Representatives general election (2024-10-27) | 7 | 84 | 105,124 | 98,137 | 11,880 | 2024-10-15 – 2024-11-04 |
| [2025](2025/README.md) | 27th House of Councillors regular election (2025-07-20) | 7 | 85 | 439,722 | 388,710 | 33,213 | 2025-07-03 – 2026-01-31 |
| [2026](2026/README.md) | 51st House of Representatives general election (2026-02-08) | 4 | 56 | 136,871 | 132,911 | 10,484 | 2026-01-30 – 2026-02-11 |

The topics of each year and the notes that apply only to that year are in each year's README (linked from the year in the table). "Vote rows" includes re-votes. "Voters summed over topics" adds up the voters of each topic and is not a count of people: participant ids are assigned per topic, and no column links a person across topics.

This repository is licensed under CC BY 4.0 ([LICENSE](LICENSE)). To cite it, use [CITATION.cff](CITATION.cff) (also available from "Cite this repository" on GitHub). For usage, see [README.ipynb](README.ipynb).

Example citation:

> Mielka; Nishio, Hirokazu. *YoronChizu (Public Opinion Map) Open Data 2024-2026* (v1.0.0). Zenodo. https://doi.org/10.5281/zenodo.25446785

The DOI above is for v1.0.0; https://doi.org/10.5281/zenodo.25446784 always resolves to the latest version.

A copy with the 18 topics combined into Parquet tables is on Hugging Face ([nishiohirokazu/yoronchizu-data](https://huggingface.co/datasets/nishiohirokazu/yoronchizu-data); loadable with `load_dataset` from `datasets`). This repository is the source of truth.

## Vote matrices with few gaps

YoronChizu's vote matrices (participants × statements) are almost full even though they have many participants. Comparing conversations with 1,000+ participants, the median share of empty cells is 13.6% for YoronChizu (17 topics) and 90.7% for public Polis conversations (30 conversations). In public Polis, larger conversations get emptier (the median over all 297 conversations is 51.2%). YoronChizu has only the 7–20 statements chosen by the operators, and users do not add statements, so the columns do not grow with the participants; in every year about 80% of participants answered every statement of a topic.

![Overlaid histograms of the share of empty cells in the vote matrix, YoronChizu and public Polis, conversations with 1,000+ participants](images/missingness_vs_polis300_en.png)

- How it is counted: rows = participants with 1+ votes, columns = statements with 1+ votes, latest vote per person × statement. 0 (neutral / skip) counts as an answer
- Public Polis: 300 conversations from pol.is and Polis openData collected on 2026-11-19 (the missingness analysis in [300-polis-conversations](https://github.com/nishio/300-polis-conversations)). Statements rejected by the organizers are left out, since they stop being shown to participants
- The only YoronChizu topic below 1,000 participants is digital democracy (2024, 290 participants, 20.1% empty). The median over all 18 topics is 14.4%

## Files

```
conversations.csv            the 18 topics
operator-participants.csv    participants entered by the operators and for party positions (we recommend excluding them)
<year>/README.md, README_ja.md    notes on that year (topics, notes that apply only to that year)
<year>/zid<n>-<conversation id>/   one topic (one Polis conversation)
    README.md, README_ja.md   notes on the topic (screen, numbers, list of statements)
    screen.png                the topic's screen
    summary.csv
    comments.csv
    votes.csv
    participant-votes.csv
    comment-groups.csv
    format.json
2025/statement-edits.csv     statements whose wording was changed during voting (7 statements in 2025)
images/                      figures in the README
```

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

The groups are the ones Polis computed at the time for the site. They were not recomputed here. Which computation they come from differs by year (see each year's README).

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

Some participants are not ordinary users. We recommend excluding them; their ids are in `operator-participants.csv`. Notes for each year are in each year's README.

| role | Meaning | 2024 (participants / vote rows) | 2025 (participants / vote rows) | 2026 (participants / vote rows) |
|---|---|---:|---:|---:|
| `operator` | operator (automatic 0 when a statement was added) | 7 / 84 | 7 / 85 | 4 / 56 |
| `party` | party positions | 54 / 576 | 70 / 850 | 44 / 616 |
| `test` | apparent pre-launch test participants | — | 61 / 708 | 25 / 355 |
| `before-release` | voted before the topic was published on the site (2026 only) | — | — | 18 / 257 |

- `operator`: participant 0. When a statement is added, Polis automatically casts one 0 vote
- `party`: to build the initial screen (map and groups) before ordinary users started voting, the operators entered each party's positions as a participant. In all three years these votes come before the first ordinary user's vote. The party icons on the site's map were placed from party positions held on the site side, not from these votes. `party` is the icon name on the site. Parties with identical positions sometimes share one icon (e.g. `jimin_koumei`); where they were entered separately, one participant carries several names (separated by `|`)
- `test`: participants with ids before the parties, such as ones who gave the same value to every statement; apparently tests before launch
- `before-release`: in 2026, participants whose first vote was before the topics were published on the site (excluding the other roles)
- This list was found from vote patterns and times. Other participants sometimes match a party's pattern, but they cannot be told apart from coincidence and are not listed

### Votes after the results shown on the site

This repository includes every vote, including those that were not part of the results shown on the site. The site's results used votes up to `site_results_last_vote_jst` in `conversations.csv`. Participants who came after that point sometimes vote differently from those before. The difference is clearest in 2025. The per-topic comparison is in each year's README; it is made as follows.

- Participant counts are summed over topics. Participant ids are per topic, so one person who answered two topics counts twice; the data has no id linking the same person across topics
- "Before" means participants whose first vote was at or before the site results' time, counted with their latest vote up to that time. "Came later" means participants whose first vote was after it. Operator and party participants are excluded
- "Differs beyond chance" means |z| ≥ 3 in a two-proportion test of the agree rates. Agree rate = agree / (agree + disagree + 0)
- Topics with fewer than 30 later participants are not compared
- Why they differ (different people, or opinions shifting over time) cannot be told from this data
- To reproduce the results shown on the site, or to use the data as "YoronChizu at the election", filter `votes.csv` on `timestamp` up to `site_results_last_vote_jst` (or election day)

## Personal information

Only per-topic participant ids, votes, vote times (seconds) and groups are published. No email addresses, IP addresses or other identifying information are included.
