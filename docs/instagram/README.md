# Instagram（@maitsuki_uku）投稿の記録

| # | 投稿日 | テーマ | 元記事 | 画像 |
|---|---|---|---|---|
| 1 | 2026-11-17 | 固定費の見直し、何から始める？ | kotei-hi-minaoshi-junban | `images/01-kotei-hi/` |
| 2 | 未投稿 | プロパンガス代、高すぎない？ | propane-gas-takai | `images/02-propane-gas/` |
| 3 | 未投稿 | 格安SIMに乗り換える前のチェックリスト | kakuyasu-sim-checklist | `images/03-kakuyasu-sim/` |
| 4 | 未投稿 | プロパンガスの値上げ通知が届いたら？ | propane-neage-tsuchi | `images/04-propane-neage/` |
| 5 | 未投稿 | プロパンガス会社の切り替え方 | propane-gas-kirikae | `images/05-propane-kirikae/` |
| 6 | 未投稿 | 引っ越しのネット手続き、いつ何する？ | hikkoshi-net-tetsuzuki | `images/06-hikkoshi-net/` |
| 7 | 未投稿 | 格安SIMへの乗り換え手順 | kakuyasu-sim-norikae-tejun | `images/07-sim-norikae/` |
| 8 | 未投稿 | FP無料相談の上手な使い方 | fp-muryo-soudan | `images/08-fp-soudan/` |
| 9 | 未投稿 | 光回線の解約費用、どう調べる？ | hikari-kaisen-kaiyaku-hiyo | `images/09-hikari-kaiyaku/` |

## 画像の作り方
Canvaの自動生成は文字が重なるため使わない。スライドの文言を `posts/<番号-テーマ>.json` に書き、次で生成する（1080×1350のPNG）。
```
node tools/instagram/render.cjs docs/instagram/posts/02-propane-gas.json
```
- 出力先: `images/<番号-テーマ>/01.png〜`
- 文字のあふれ・重なりがあるとエラーで止まる。項目が多いスライドは `"compact": true`
- スライドの種類: `cover`（表紙）／通常（title + lead / chips / items / compare / box / note）／`end`（締め）
- 【】で囲んだ文字はグリーンになる

## ハッシュタグ（1投稿5個まで）
- テーマ専用 3個 ＋ アカウントの軸 2個（#固定費削減 #家計管理 など）
- 軸の候補: #固定費削減 #固定費見直し #家計管理 #節約生活 #節約術
- テーマ専用の例: ガス→#プロパンガス #ガス代節約 #光熱費節約／スマホ→#格安SIM #スマホ代節約 #通信費節約／保険→#保険見直し

## ルール
- 広告リンクはInstagramに貼らない（ブログへ誘導）。案件を名指しで勧める投稿をする場合は「#PR」を付ける
- 料金・キャンペーン金額など変わる数字は書かない
- 体験談は運営者（いつき）の事実だけ
