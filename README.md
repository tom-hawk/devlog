# devlog（Museと作る実験ノート）運用ルール

このファイルはサイトには出ません（_config.yml の exclude 指定済み）。

## 命名規約
- スラッグ：英小文字・数字・ハイフンのみ（例 `esp8266-cloudflare-wol`）。URL・画像フォルダ・ファイル名で共通にする
- タグ：英小文字ケバブケース。新しいタグを使ったら下の「タグ一覧」に追記して表記ゆれを防ぐ

## タグ一覧
- esp8266
- cloudflare-workers
- wake-on-lan
- home-network
- jellyfin
- tailscale
- claude-code
- muse
- x-api
- cloudflare-r2
- moneyforward

## 記事の型
見出しは「概要／構成・仕組み／手順／ハマりどころ／知見」の順。テンプレートは `_templates/post.md`。

## 公開フロー
1. Muse が `_templates/post.md` から `_drafts/<スラッグ>.md` を作る（ファイル名に日付は付けない）
2. 秘密情報チェック（MACアドレス、グローバルIP、URL・トークン類、Wi-Fi SSID/パスワード、APIキー）を済ませてから push
3. ユーザーがスマホの GitHub アプリ等で下書きを読み、チャットで指摘
4. 公開はユーザーの OK 後：`git mv _drafts/<スラッグ>.md _posts/YYYY-MM-DD-<スラッグ>.md`、front matter の date を現在日時に更新して push
5. Muse がビルド状態と実ページを確認して URL を報告

## 注意
- リポジトリは公開。`_drafts/` はサイトには出ないが、リポジトリを覗けば読める。秘密情報を含む状態で push しない
- 下書きの存在自体を見せたくない記事は、Muse 側の作業フォルダでレビューし、OK 後に `_posts/` へ直接追加する
- 画像は `assets/images/<スラッグ>/` に置く
- 未来日時の記事は公開されない。date は公開時点以前にすること
