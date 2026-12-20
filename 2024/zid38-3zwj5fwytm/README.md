# Digital democracy (YoronChizu 2024)

[日本語](README_ja.md) · [2024 README](../README.md) · [Top README](../../README.md)

![Digital democracy](screen.png)

The last 2024 version of the site's source (2024-11-21) run locally and captured 2026-12-20 (page /polis/digital). From left: the card for answering a statement, the opinion map, and the first group's description (AI summary and agreement by group on a characteristic statement). The order of statements changes on each visit. How to read the screen is in the [top README](../../README.md).

| | |
|---|---|
| Polis conversation id | `3zwj5fwytm` (zid 38) |
| Statements | 20 |
| Voters | 290 |
| Voters in groups / groups | 230 / 4 |
| Vote rows (incl. re-votes) | 4,764 |
| of which by election day | 2,982 (2024-10-27) |
| Votes cast (JST) | 2024-10-26 12:06 – 2024-11-04 22:03 |
| Site results as of (JST) | 2024-11-03 13:54 |
| Operator and party participants | operator 1 |

## Statements

Counts are from each participant's latest vote (`participant-votes.csv`), excluding operator and party participants. 0 is neutral / skip.

| comment-id | Statement | Agree | Disagree | 0 |
|---:|---|---:|---:|---:|
| 0 | 行政手続きをすべてオンライン化する | 165 | 35 | 33 |
| 1 | 個人情報保護法を欧州並みに強化する | 109 | 52 | 65 |
| 2 | インターネット投票の導入 | 151 | 57 | 19 |
| 3 | デジタル技術を活用したプッシュ型の行政サービス支援 | 184 | 9 | 39 |
| 4 | 行政のデジタルトランスフォーメーション（DX）を推進する | 210 | 4 | 18 |
| 5 | 自己情報コントロール権の保護を強化する | 168 | 17 | 48 |
| 6 | インターネットの広告規制：ターゲット広告やなりすまし広告に対する規制を強化する | 207 | 8 | 15 |
| 7 | デジタルインフラの拡充：通信基盤の強化やクラウドインフラの国内拡充を進める | 205 | 10 | 13 |
| 8 | 地方創生にデジタル技術を活用する | 209 | 1 | 19 |
| 9 | 市民参加型の政策形成をデジタル技術で実現 | 188 | 13 | 29 |
| 10 | AIを活用した政策決定プロセスの一部自動化 | 142 | 54 | 33 |
| 11 | ブロックチェーンなどのWeb3.0技術による行政DXの推進 | 144 | 34 | 58 |
| 12 | ブロードリスニングなどの民意の効率的な可視化手段を推進する | 177 | 11 | 39 |
| 13 | オープンデータによる政府の透明性強化を推進する | 215 | 3 | 12 |
| 14 | 台湾のJOINのような市民による議題提案システムを活用する | 167 | 18 | 45 |
| 15 | マイナンバーによる行政のデータ連携を加速し全銀行口座との紐づけを実現することで、所得のリアルタイム把握とそれに伴う租税負担の公平性、給付金の迅速な交付を実現する | 133 | 67 | 33 |
| 16 | 警察によるウェアラブルカメラの運用を広げ、治安維持対応を強化する | 157 | 46 | 32 |
| 17 | 行政手続きにAIを導入し、補助金申請の審査業務などは人間からAIに代替させていく | 161 | 44 | 32 |
| 18 | 年末調整は廃止し、国民全員がワンストップで確定申告が可能な行政インフラを整える | 186 | 19 | 23 |
| 19 | 公教育での個別の成績トラッキングを強化し、個別の習熟度に即した教育を実現する | 146 | 38 | 48 |

## Files

`summary.csv`, `comments.csv`, `votes.csv`, `participant-votes.csv`, `comment-groups.csv`, `format.json`. The format and columns are in "Files of one topic" in the [top README](../../README.md). Agree = 1, disagree = -1, 0 = neutral / skip.
