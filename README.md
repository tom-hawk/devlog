# devlog（Museと作る実験ノート）運用ルール

このファイルはサイトには出ません（_config.yml の exclude 指定済み）。

## 命名規約
- スラッグ：英小文字・数字・ハイフンのみ（例 `esp8266-cloudflare-wol`）。URL・画像フォルダ・ファイル名で共通にする
- タグ：英小文字ケバブケース。新しいタグを使ったら下の「タグ一覧」に追記して表記ゆれを防ぐ

## タグ
1記事に3〜5個。

付ける基準：
- 記事の主役になっている機器・サービス・技術（例 `esp8266`、`cloudflare-r2`）を付ける
- Claude Code/Museが設計・実装に関わった記事には `claude-code` と `muse` の両方を付ける
- AIとの協業の進め方そのものを扱う記事には `ai-agent`、作業の進め方・運用ルールを扱う記事には `workflow` を付ける

タグ一覧：
- esp8266
- cloudflare-workers
- wake-on-lan
- home-network
- jellyfin
- tailscale
- claude-code
- muse
- ai-agent
- workflow
- x-api
- cloudflare-r2
- moneyforward
- obsidian
- git
- windows
- troubleshooting
- macbook-air
- repair
- ssd
- memory
- markdown
- android
- hyperos
- switchbot
- oauth
- eventernote
- gmail
- google-calendar
- systemd
- physics-simulation
- webxr
- mujoco

## シリーズ
front matter の `series:` に次の表記をそのまま書く。記事末尾に同じシリーズの一覧が出る（`_includes/series.html`）。
- 自宅PCを外から使う
- Muse×Claude Codeで作ったもの
- AIエージェント運用

## 記事の型
- 見出しは「概要／構成・仕組み／手順／ハマりどころ／知見」の5つだけ、この順。テンプレートは `_templates/post.md`
- ハマりどころは「症状／原因／対処」の3行。事前の注意点は手順の「注意：」に書く
- 手順の冒頭に「前提・環境」と「状態・ソース」の行を置く
- 他の記事は `post_url` のリンクで参照し、LOG番号を本文に直書きしない
- 表記：和欧文の間にスペースを入れない（自宅PC、家庭内LAN）。「等」ではなく「など」

## front matter
- `date`：公開日。プロジェクトの実施時期は記事の「状態」行に書く（date を実施日に合わせて過去にしない）
- `log`：LOG番号（整数）。既存の最大番号＋1を付け、一度付けたら変えない（`_includes/log-number.html` はこれを優先して表示する）
- `updated`：内容を訂正したときだけ付ける。誤字の修正だけなら付けない
- `description`：100字以内
- `tags`：3〜5個（上の基準と一覧に従う）

## 公開フロー
1. Muse が `_templates/post.md` から `_drafts/<スラッグ>.md` を作る（ファイル名に日付は付けない）
2. 下の「公開前チェック」を済ませてから push
3. ユーザーがスマホの GitHub アプリなどで下書きを読み、チャットで指摘
4. 公開はユーザーの OK 後：`git mv _drafts/<スラッグ>.md _posts/YYYY-MM-DD-<スラッグ>.md`、front matter の date を現在日時に更新して push
5. Muse がビルド状態と実ページを確認して URL を報告

## 公開前チェック
対象ファイルで次を機械的に確認する（`_posts/` を対象にする例）。

1. 秘密情報の grep（ヒットしたら1件ずつ目で確認する）
   ```bash
   grep -nE '([0-9A-Fa-f]{2}[:-]){5}[0-9A-Fa-f]{2}' _posts/*.md          # MACアドレス形式
   grep -nE '\b([0-9]{1,3}\.){3}[0-9]{1,3}\b' _posts/*.md                # IPv4形式（LAN・100.x を含む）
   grep -nE 'ts\.net|workers\.dev|r2\.dev|tskey|ghp_|sk-' _posts/*.md   # MagicDNS・WorkerのURL・トークン類
   ```
   あわせて目で確認：SSID・パスワード、tailnet名、バケット名・アカウントID、メールアドレス・実名、金額・口座名・店名、画像の写り込み・EXIF
2. 見出し：`## ` が5つで、「概要／構成・仕組み／手順／ハマりどころ／知見」の順になっているか
   ```bash
   grep -n '^## ' _posts/<ファイル>.md
   ```
3. LOG番号の直書きがないか（他の記事は post_url のリンクで参照する）
   ```bash
   grep -nE 'LOG-[0-9]' _posts/*.md
   ```
4. front matter：description が100字以内、tags が3〜5個で上の一覧にあるか、`log:` が付いているか
5. 図：Mermaidのノード名が本文の呼び方と揃っているか、本文にある構成要素が図に出ているか

## 注意
- リポジトリは公開。`_drafts/` はサイトには出ないが、リポジトリを覗けば読める。秘密情報を含む状態で push しない
- 下書きの存在自体を見せたくない記事は、Muse 側の作業フォルダでレビューし、OK 後に `_posts/` へ直接追加する
- 画像は `assets/images/<スラッグ>/` に置く
- 未来日時の記事は公開されない。date は公開時点以前にすること
