# Social security (pensions, healthcare) (YoronChizu 2024)

[日本語](README_ja.md) · [2024 README](../README.md) · [Top README](../../README.md)

![Social security (pensions, healthcare)](screen.png)

The last 2024 version of the site's source (2024-11-21) run locally and captured 2026-12-20 (page /polis/syakaihosyou). From left: the card for answering a statement, the opinion map, and the first group's description (AI summary and agreement by group on a characteristic statement). The order of statements changes on each visit. How to read the screen is in the [top README](../../README.md).

| | |
|---|---|
| Polis conversation id | `42pditmrma` (zid 29) |
| Statements | 11 |
| Voters | 1,940 |
| Voters in groups / groups | 1,482 / 2 |
| Vote rows (incl. re-votes) | 18,050 |
| of which by election day | 17,260 (2024-10-27) |
| Votes cast (JST) | 2024-10-15 16:55 – 2024-11-04 15:01 |
| Site results as of (JST) | 2024-11-04 15:01 |
| Operator and party participants | operator 1, party 9 |

## Statements

Counts are from each participant's latest vote (`participant-votes.csv`), excluding operator and party participants. 0 is neutral / skip.

| comment-id | Statement | Agree | Disagree | 0 |
|---:|---|---:|---:|---:|
| 0 | 基礎年金の受給額の底上げを図る | 773 | 317 | 456 |
| 1 | 低所得の高齢者の年金に一定額を上乗せして給付する　制度を設ける | 493 | 596 | 452 |
| 2 | 「マクロ経済スライド」など年金を実質減額させる仕組みを凍結・撤廃する | 567 | 291 | 671 |
| 3 | 就労促進のため、在職老齢年金（65歳以上の人が一定の収入を得ると年金が減額される）を見直す | 859 | 353 | 315 |
| 4 | 社会保険制度は現役世代に過度な偏った負担を強いるため、年金制度は積立方式あるいは税方式へと抜本的に改革する | 1,096 | 111 | 317 |
| 5 | 働き方に中立な社会保険制度として、「年収の壁」を見直す | 1,293 | 65 | 183 |
| 6 | 医療・介護・障がい福祉等に関する社会保障サービスの自己負担の合計額について、所得に応じて上限を設ける総合合算制度を創設する | 925 | 207 | 393 |
| 7 | 社会保険料負担の上限額を見直し、富裕層に応分の負担を求める | 1,009 | 258 | 254 |
| 8 | 高齢者と現役世代の「給付と負担」の公平性を確保するため、高齢者の医療費窓口負担を見直し（2割負担や3割負担といった現役世代の負担に近づける） | 1,083 | 220 | 235 |
| 9 | 現役世代の社会保険料負担を引き下げるために公費投入を行う | 962 | 227 | 332 |
| 10 | 医療費の70歳以上の窓口負担を一律1割に引き下げ、軽減・無料化を進める | 225 | 1,024 | 277 |

## Files

`summary.csv`, `comments.csv`, `votes.csv`, `participant-votes.csv`, `comment-groups.csv`, `format.json`. The format and columns are in "Files of one topic" in the [top README](../../README.md). Agree = 1, disagree = -1, 0 = neutral / skip.
