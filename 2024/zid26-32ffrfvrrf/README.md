# Political funding reform (YoronChizu 2024)

[日本語](README_ja.md) · [2024 README](../README.md) · [Top README](../../README.md)

![Political funding reform](screen.png)

The last 2024 version of the site's source (2024-11-21) run locally and captured 2026-12-20 (page /polis/seijisikin). From left: the card for answering a statement, the opinion map, and the first group's description (AI summary and agreement by group on a characteristic statement). The order of statements changes on each visit. How to read the screen is in the [top README](../../README.md).

| | |
|---|---|
| Polis conversation id | `32ffrfvrrf` (zid 26) |
| Statements | 8 |
| Voters | 1,239 |
| Voters in groups / groups | 995 / 2 |
| Vote rows (incl. re-votes) | 8,900 |
| of which by election day | 8,451 (2024-10-27) |
| Votes cast (JST) | 2024-10-15 16:12 – 2024-11-04 23:54 |
| Site results as of (JST) | 2024-11-04 10:12 |
| Operator and party participants | operator 1, party 9 |

## Statements

Counts are from each participant's latest vote (`participant-votes.csv`), excluding operator and party participants. 0 is neutral / skip.

| comment-id | Statement | Agree | Disagree | 0 |
|---:|---|---:|---:|---:|
| 0 | 政治資金パーティーはオンライン含めて開催を禁止する | 639 | 165 | 228 |
| 1 | 企業・団体によるパーティー券購入は禁止する | 723 | 115 | 188 |
| 2 | 企業・団体献金は禁止する | 651 | 171 | 210 |
| 3 | 政策活動費は即時廃止する | 498 | 214 | 325 |
| 4 | 政策活動費は使途公開の義務などをもって実施する | 869 | 88 | 65 |
| 5 | 政策活動費を維持するにあたり、その監査に関する「第三者機関」を創設する | 830 | 86 | 116 |
| 6 | 政策活動費に限らず、すべての政治資金を監査する独立の「第三者機関」を創設する | 857 | 64 | 103 |
| 7 | 調査研究広報滞在費の使途は公開し、未使用分は返還義務を課す | 935 | 30 | 65 |

## Files

`summary.csv`, `comments.csv`, `votes.csv`, `participant-votes.csv`, `comment-groups.csv`, `format.json`. The format and columns are in "Files of one topic" in the [top README](../../README.md). Agree = 1, disagree = -1, 0 = neutral / skip.
