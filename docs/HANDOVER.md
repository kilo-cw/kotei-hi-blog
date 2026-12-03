# 引き継ぎ書：固定費見直しブログ「毎月ちょっと浮く。」

最終更新: 2026-12-03

このブログの運営を、別のAI（ChatGPT／Codex など）や人に引き継ぐための資料です。
作業ルールは `AGENTS.md`（必読）にあります。

---

## 1. 全体像

| 項目 | 内容 |
|---|---|
| ブログ名 | 毎月ちょっと浮く。 |
| テーマ | 固定費（ガス・スマホ・ネット・保険・家計全体）の見直し |
| 運営者 | ペンネーム「いつき」 |
| 公開URL | https://kotei-hi-blog.kilo-creative-works.workers.dev/ |
| リポジトリ | GitHub `kilo-cw/kotei-hi-blog`（**公開設定**） |
| 技術 | Astro 5（静的サイト）＋ MDX |
| 公開 | Cloudflare Workers（Workers Builds）。`main` に入ると自動でビルド・公開 |
| 収益 | A8.net のアフィリエイト |
| SNS | Instagram `@maitsuki_uku`（カルーセル投稿） |
| 計測 | Google Search Console（HTMLタグで確認済み）、Cloudflare Web Analytics |

### 仕組みの流れ
```
AIが記事の下書き＋Instagram画像を作る（ブランチ）
   ↓ プルリクエスト
運営者が確認して「公開してOK」
   ↓ draft: false にしてマージ
Cloudflare が自動でビルド・公開
   ↓
運営者が A8 の広告掲載URL管理・Search Console に登録、Instagramに投稿
```

---

## 2. ファイルの場所

| 場所 | 中身 |
|---|---|
| `AGENTS.md` | AI向けの作業ルール（体験談を作らない、変わる数字を書かない、など） |
| `CLAUDE.md` | `AGENTS.md` を読み込むだけのファイル（Claude Code 用） |
| `src/content/posts/*.mdx` | 記事 |
| `src/content.config.ts` | 記事の frontmatter の型（category は ガス／スマホ／ネット／保険／電気／家計全体） |
| `src/data/programs.ts` | A8の広告リンク（案件ID・紹介文・URL・計測用画像） |
| `src/data/site.ts` | サイト名・説明・運営者名 |
| `src/components/AffiliateBox.astro` | 広告ボタン（URLが空なら表示しない） |
| `src/layouts/Base.astro` | 共通レイアウト（Search Console確認タグ、アクセス解析タグ入り） |
| `docs/strategy.md` | 記事の方針・季節カレンダー |
| `docs/a8-programs.md` | A8案件の成果条件・否認条件・NGワード・書いてはいけないこと |
| `docs/instagram/README.md` | Instagramの投稿記録表とルール |
| `docs/instagram/posts/*.json` | Instagramスライドの元データ |
| `docs/instagram/images/*/` | 生成済みの画像 |
| `docs/instagram/NN-*.md` | 各投稿の本文 |
| `tools/instagram/render.cjs` | Instagram画像の生成ツール |
| `docs/TODO.md` | やることリスト |

---

## 3. 毎回の作業手順（記事1本＋Instagram）

### 準備
```
npm install
```
画像生成には Playwright（Chromium）が必要。

### 記事
1. テーマを選ぶ：`docs/strategy.md` の季節カレンダー、既存記事、オープン中のプルリクエストを確認し、同じ検索意図を避ける。広告URL登録済みの案件を使えるテーマを優先
2. ブランチを作る（例：`post/<slug>`）
3. `src/content/posts/<slug>.mdx` を `draft: true` で書く。`programs` に使う案件IDを入れる
4. `npm run build` が通ることを確認

### Instagram
1. `docs/instagram/posts/<次の番号>-<テーマ>.json` を作る（既存のJSONを参考に）
   - スライドの種類：`cover`（表紙）／通常（`title` ＋ `lead`・`chips`・`items`・`compare`・`box`・`note`）／`end`（締め）
   - `【】` で囲んだ文字はグリーンになる。項目が多いスライドは `"compact": true`
2. `node tools/instagram/render.cjs docs/instagram/posts/<ファイル>.json`
3. 6枚の画像を目で確認（文字の重なり、1文字だけの改行など）
4. `docs/instagram/<番号>-<テーマ>.md` に投稿本文。**ハッシュタグは5個まで**（テーマ専用3＋軸2：#固定費削減 #家計管理 など）
5. `docs/instagram/README.md` の表に「未投稿」で追記

### プルリクエスト
- 本文：記事タイトル、狙うキーワード、使った案件ID、確認してほしい点、追記してほしい体験、Instagram画像の場所と投稿文
- **`draft: false` にしない・マージしない**。運営者の「公開してOK」を待つ

### 公開（運営者がOKしたら）
1. 該当記事を `draft: false` にしてコミット・push
2. プルリクエストをマージ（複数を続けてマージすると `docs/instagram/README.md` の表が衝突しやすい。両方の行を残して番号順に並べる）
3. Cloudflare のビルドが成功したか確認（GitHub のコミットのチェック「Workers Builds」）
4. 運営者に、A8の広告掲載URL管理とSearch Consoleへの登録を案内

---

## 4. 今の状況（2026-12-03 時点）

### 公開中の記事（9本）
| カテゴリ | slug | タイトル（略） | 広告 |
|---|---|---|---|
| ガス | propane-gas-takai | プロパンガス代が高いのはなぜ？ | enepoke |
| ガス | propane-neage-tsuchi | プロパンガスの値上げ通知が届いたら？ | enepoke |
| ガス | propane-gas-kirikae | プロパンガス会社の切り替え方 | enepoke |
| スマホ | kakuyasu-sim-checklist | 格安SIMに乗り換える前のチェックリスト | xmobile_green |
| スマホ | kakuyasu-sim-norikae-tejun | 格安SIMへの乗り換え手順 | xmobile_green |
| ネット | hikari-kaisen-erabikata | 光回線の選び方 | biglobe_hikari_plus, au_hikari_globalcast |
| ネット | hikkoshi-net-tetsuzuki | 引っ越しのネット手続き | biglobe_hikari_plus, au_hikari_globalcast |
| 家計全体 | kotei-hi-minaoshi-junban | 固定費の見直しは何から始める？ | garden_fp |
| 家計全体 | fp-muryo-soudan | FP無料相談の上手な使い方 | garden_fp |

### A8 案件（`src/data/programs.ts`）
| 案件ID | 案件 | 状態 |
|---|---|---|
| enepoke | エネポケ（プロパンガス切替） | 提携済み・URL登録済み |
| xmobile_green | グリーンプラン（X-mobile） | 提携済み・URL登録済み |
| au_hikari_globalcast | auひかり（グローバルキャスト） | 提携済み・URL登録済み |
| biglobe_hikari_plus | BIGLOBE光プラス by auひかりプラス | 提携済み・URL登録済み |
| garden_fp | ガーデン（年金・貯蓄の無料相談） | 提携済み・URL登録済み |
| hoken_minaoshi_honpo | 保険見直し本舗 | 未提携（URL空） |
| hoken_navi_setsuyakun | ほけんNaviせつやくん | 未提携（URL空） |
| manecafe | マネカフェ | 未提携（URL空） |

案件ごとの条件・NG事項は `docs/a8-programs.md`。特に：
- エネポケ：戸建てのみ、対応エリア限定（関東・静岡・愛知など）
- auひかり：沖縄・離島は否認。確定率が低め
- BIGLOBE光プラス：auひかり本体とは別サービス（光回線＋au 5G）。本人NG
- ガーデン：21歳以上、学生・無職・保険販売従事者は否認。確定率53%前後

### Instagram
- 投稿1は投稿済み（作り直し版の画像あり）。投稿2〜8は画像・本文とも準備済みで「未投稿」
- 記録は `docs/instagram/README.md`

### 自動執筆（Claude側の設定）
- Claude の「スケジュールされたタスク」で、毎週 月・木 7:43（日本時間）に記事1本＋Instagram投稿を作っている
- **ChatGPT に切り替えたら、Claude側の自動執筆を止めること**（両方動くと記事が重複する）

---

## 5. 運営者に確認が必要なこと（AIが勝手に決めない）
- 記事の公開（`draft: false`）とマージ
- 体験談に使う数字・エピソード（運営者が会話で伝えたものだけ使う。リポジトリには個人の数字を書かない）
- A8の広告リンク（運営者が管理画面から発行して渡す）
- 独自ドメインの取得（未決定。取得したら `astro.config.mjs` の `site`、`public/robots.txt`、Search Console を更新）

---

## 6. ハマりどころ
- **Canvaや画像生成AIは使わない**：日本語の文字が重なる。必ず `tools/instagram/render.cjs` を使う
- **A8のPR文をそのまま転載しない**：キャンペーン金額（最大○万円など）や「世界最速」などの表現は書かない
- **マージ直後は GitHub の mergeable 判定が古いことがある**：push 後、プルリクエストの head が新しいコミットになり `mergeable: true` になってからマージする
- **Astroで外部スクリプトを入れるときは `is:inline`** を付ける（付けないとバンドルされる）
- Cloudflare に `wrangler.jsonc` を追加するとビルドが失敗した経緯あり。公開設定は Cloudflare ダッシュボード側のままにする
