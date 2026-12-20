# Taxation (YoronChizu 2024)

[日本語](README_ja.md) · [2024 README](../README.md) · [Top README](../../README.md)

![Taxation](screen.png)

The last 2024 version of the site's source (2024-11-21) run locally and captured 2026-12-20 (page /polis/zeisei). From left: the card for answering a statement, the opinion map, and the first group's description (AI summary and agreement by group on a characteristic statement). The order of statements changes on each visit. How to read the screen is in the [top README](../../README.md).

| | |
|---|---|
| Polis conversation id | `35r8w9kkfp` (zid 28) |
| Statements | 18 |
| Voters | 1,355 |
| Voters in groups / groups | 1,073 / 4 |
| Vote rows (incl. re-votes) | 20,061 |
| of which by election day | 19,004 (2024-10-27) |
| Votes cast (JST) | 2024-10-15 16:43 – 2024-11-04 22:05 |
| Site results as of (JST) | 2024-11-04 22:05 |
| Operator and party participants | operator 1, party 9 |

## Statements

Counts are from each participant's latest vote (`participant-votes.csv`), excluding operator and party participants. 0 is neutral / skip.

| comment-id | Statement | Agree | Disagree | 0 |
|---:|---|---:|---:|---:|
| 0 | 当面の間、または賃金上昇率が物価＋2％に達するまでの間、消費税は10％から5％に引き下げる | 654 | 243 | 161 |
| 1 | 消費税を8%とし、軽減税率を廃止する | 480 | 284 | 303 |
| 2 | 消費税は廃止する | 299 | 539 | 220 |
| 3 | 所得税を課す最低金額の引き上げを行う。具体的には、基礎控除等の合計を103万円から178万円に引き上げる。 | 846 | 93 | 125 |
| 4 | 働く若者をサポートするため、若者減税（所得税・住民税を減免）を導入する | 700 | 185 | 183 |
| 5 | 給付（負の所得税）と所得税の還付を組み合わせた新制度「給付付き税額控除」を導入し、基礎的所得を保障する | 494 | 170 | 393 |
| 6 | 賃上げ減税を拡充する（税額控除額の引上げ、価格転嫁等の取引条件改善企業等への減税等） | 743 | 66 | 231 |
| 7 | 年末調整制度を見直し、全員確定申告制度導入を検討 | 318 | 395 | 352 |
| 8 | インボイス制度の廃止 | 472 | 206 | 378 |
| 9 | 所得税の累進性を強化し、富裕層には応分の負担を求める | 646 | 224 | 192 |
| 10 | 消費税の逆進性に対応するため、軽減税率に代えて、「給付付き税額控除」（消費税還付制度。中低所得者が負担する消費税の一部を税額控除し、控除しきれない分は給付する）を導入する。 | 451 | 278 | 329 |
| 11 | 金融所得課税を強化（当面は分離課税のまま超過累進税率を導入し、中長期的には総合課税化等） | 316 | 329 | 413 |
| 12 | 法人税について、法人の収益に応じて応分の負担を求める税制に改革 | 744 | 109 | 202 |
| 13 | 中小企業者等の法人税率の軽減措置（15%）を本則化 | 547 | 132 | 362 |
| 14 | 相続税・贈与税の累進性を高める | 412 | 307 | 338 |
| 15 | 中小企業の賃上げのため、大企業の内部留保に時限的に課税する | 533 | 267 | 252 |
| 16 | 子どもの数が多いほど税負担の軽減が大きくなる日本版「N分N乗方式（世帯単位課税）」を導入する | 699 | 139 | 220 |
| 17 | マイナンバー制度を用いて個人の納税・納付状況や支給額を即座に把握可能にすることで、行政運営の効率化と国民の利便性向上を推進 | 614 | 236 | 213 |

## Files

`summary.csv`, `comments.csv`, `votes.csv`, `participant-votes.csv`, `comment-groups.csv`, `format.json`. The format and columns are in "Files of one topic" in the [top README](../../README.md). Agree = 1, disagree = -1, 0 = neutral / skip.
