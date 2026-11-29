---
title: "AIの共通ルールを1ファイルに：ObsidianのVaultをAIエージェントと共有する"
date: 2026-11-30 00:30:00 +0900
updated: 2026-11-30
log: 6
series: "AIエージェント運用"
description: "AIツールごとに分裂する指示ファイルをAGENTS.mdに一本化し、ObsidianのVaultに置いてGitHubのprivateリポジトリでAI（VM）と自宅PCで共有した話。"
tags: [obsidian, git, claude-code, muse, ai-agent]
---

## 概要

AIツールが増えると、ツールごとに「起動時に読む指示ファイル」が分裂する。Claude CodeはCLAUDE.md、他のツールはAGENTS.mdやGEMINI.md、といった具合で、同じルールを何か所にも書くことになり、直すたびに食い違いが出る。

対処として、指示ファイルの本体をAGENTS.mdの1本に寄せ、その置き場所にObsidianのVault（保管庫）を選んだ。Vaultの実体はMarkdownファイルの入ったただのフォルダなので、AIエージェントがそのまま読み書きできる。同期はGitHubのprivateリポジトリ＋Gitで、人の閲覧・編集はPCのObsidian、AIはVM側のフォルダを直接触る。双方向の同期まで実証済みで、Claude Codeに最初の知見ノートも書かせてみた。

## 構成・仕組み

```mermaid
flowchart LR
  pc["自宅PC<br>Obsidianで<br>閲覧・編集"] -->|"Obsidian Git<br>プラグイン"| gh["GitHub<br>private<br>リポジトリ"]
  gh --> pc
  gh -->|"git pull / push"| vm["VM<br>Muse / Claude Code<br>フォルダを直接読み書き"]
  vm --> gh
```

Vaultの中身はこうなっている。

```text
obsidian-vault/
├── AGENTS.md       ← AI共通ルールの本体
├── CLAUDE.md       ← @AGENTS.md を読み込むだけ
├── 00_Inbox/       ← 未整理の下書き・とりあえず置くもの
├── 20_Projects/    ← プロジェクト・案件ごとのノート
├── 30_Knowledge/   ← 整理済みの知見（手順・ハマりどころ・学び）
└── 90_Agent Logs/  ← AIとの作業ログ
```

ポイントは3つ。

- **ルールの本体はAGENTS.mdだけ**：CLAUDE.mdの中身は `@AGENTS.md` の読み込み1行と「ここにはClaude専用の補足だけを書く」という宣言だけ。ツール別のファイルには共通ルールを書かない。ルールを直すときはAGENTS.mdだけを直す
- **運用原則もAGENTS.mdに書く**：新しいノートを作る前に既存ノートを検索する、1つの事実は1か所に書く、決めたことには決定日を書く、秘密情報は書かない、編集前にpull・編集後にcommit＆push、など。AIはこのファイルを読んでVaultを扱う
- **端末固有の状態は同期しない**：`.obsidian/workspace.json` のような端末ごとの状態ファイルは `.gitignore` で同期対象から外す（Obsidianの設定やプラグイン自体は同期対象に入れている）

### なぜObsidianで、なぜGit同期か

- **ObsidianのVaultはローカルフォルダ**：ノートはMarkdownのプレーンテキストファイルとして保存される。AIエージェントから見れば普通のプロジェクトフォルダで、検索・読み書きがそのままできる。Notionのようなクラウド上のデータベースだと、AIが触るにはAPI連携が一段必要になる
- **Obsidian Sync（公式の有料同期）は今回の用途では不採用**：SyncはObsidianアプリ同士を同期する仕組みで、ヘッドレスなVM上のAIが「フォルダとして参加する」口がない。公式も、同一のVaultへのSyncと他の同期方式の併用は非推奨としている
- **Gitなら両方が素で扱える**：VM側はただのフォルダとして読み書きでき、PC側はObsidian Gitプラグインでアプリの中からcommit／pullできる。誰がいつ何を変えたか履歴が残るのも、地味に効く

## 手順

前提・環境：

- PC：Windows、Obsidian、Git
- VM：Linux（AIエージェントの実行環境）、Git、GitHub CLI
- リポジトリ：GitHubのprivateリポジトリ

状態：運用中（2026-11時点）／ソース：非公開（ルールの要点のみ記載）

1. VM側にVaultの土台を作る：AGENTS.md（共通ルールの本体）、CLAUDE.md（`@AGENTS.md` の読み込みのみ）、上の4フォルダ（各フォルダに用途を書いたREADMEを置く）、`.gitignore`（端末固有の状態を除外）
2. `git init` して初回commitを作り、GitHubにprivateリポジトリを作成してpushする。リポジトリがPRIVATEであることを確認する
3. PC側でcloneし、Obsidianで「フォルダをVaultとして開く」
4. PCのObsidianにコミュニティプラグイン「Obsidian Git」を入れて有効化する。あわせてPC側Gitの名義（`user.name`／`user.email`）をGitHubアカウントに合わせて設定しておく（未設定だとcommit時に `Author identity unknown` で止まる）
5. 同期をテストする：VM側で作業ログを1本書いてcommit＆push → PC側でpullしてObsidianに表示されることを確認。逆にPC側のcommitがVM側に届くことも確認する

### 公式スキル集を入れて、最初の知見ノートを書かせる

AIにObsidianの書式を教える公式スキル集「obsidian-skills」を導入した。ObsidianのCEOが公開しているもので、`[[リンク]]`、埋め込み、プロパティ、Bases、Canvas、CLIの書き方を教える手順書集になっている。MITライセンス・無料。公式orgからプラグイン形式で出し直されたものを、VMのClaude Codeにプラグインとして導入した（obsidian-markdown／obsidian-bases／obsidian-cli など7本のスキルを収録）。

試しに、公開済みの記事 [外出先から自宅PCを起こす：ESP8266とCloudflare Workerで作るWake-on-LAN中継機]({% post_url 2026-11-29-esp8266-cloudflare-wol %}) を素材にして、Claude CodeにVaultを作業フォルダとして知見ノートを書かせた。出来上がったのは要約ではなく再現・参照用のノートで、フロントマター、コールアウト、Mermaidの構成図、設計判断の表、再現手順、ハマりどころ、Wikiリンクまで含む形になった。記事（外向けの読み物）と知見ノート（内向けの参照資料）は、同じ素材でも求める形が違う、というのがよく分かった。なお、この試行で後述の「commit手前で止まる」が起き、検品とpushはMuseが引き継いでいる。

## ハマりどころ

### Obsidian Gitだけgitに弾かれる（dubious ownership）

- 症状：PCのObsidian GitプラグインからPullもCommit-and-syncもエラーになる。ところがPowerShellで同じリポジトリに `git pull` すると普通に通る
- 原因：開発者コンソールに出ていたのは `fatal: detected dubious ownership in repository`。リポジトリフォルダの所有者が管理者グループになっていて、通常ユーザーで動くObsidian（とその中で動くgit）からは「所有者の違うリポジトリ」として安全機構に弾かれていた。PowerShell側で通った理由は確認していない（管理者として実行していた可能性がある）
- 対処：対象フォルダを安全なディレクトリとして登録する。以後はプラグインからもPullが通った

```text
git config --global --add safe.directory <Vaultのパス>
```

「アプリ経由だと失敗するがコマンドラインだと通る」場合は、アプリとコマンドラインで実行ユーザーの文脈が違う可能性を疑うと早い。

### AIがcommitの手前で止まる

- 症状：手順の知見ノート作成で、Claude Codeはノートを書くところまでは無人実行で進めたが、git pullの承認が通らず、commit／pushはしなかった
- 原因：AGENTS.mdは編集前のpull・編集後のcommit＆pushを求めていたが、起動時に `--allowedTools` で事前許可したのはファイル操作系のツール（Read／Write／Edit／Glob／Grep）だけで、gitを実行する許可がなかった。無人実行（`-p`）では許可を求めても応答できないため、許可待ちのまま進めなかった。[Museに仕様を書かせて、Claude Codeに作らせる：個人開発の分担がうまく回った話]({% post_url 2026-11-29-claude-muse-collab %})の「無人実行でツール許可が細切れに止まる」と同じ現象である
- 対処：内容の検品（秘密情報が含まれていないかなど）とcommit／pushはMuse側で引き継いだ。commit／pushまで任せるなら、gitの実行も事前許可に含める

## 知見

- 指示ファイルの統一は「本体1本＋ツール別ファイルは読み込みだけ」が効く。ルールの置き場所が1か所なら、直すのも食い違いに気づくのも1か所で済む
- Obsidianを選ぶ理由はアプリの機能より「実体がただのMarkdownフォルダ」であること。AIに読ませる前提だと、クラウドDB型のノートサービスとは相性が根本的に違う
- 同期手段は「誰が参加するか」で決まる。今回は人（PCのObsidian）とAI（ヘッドレスなVM）が参加者なので、両方が素で扱えるGitが残った。人だけの同期なら公式Syncも候補になる
- 役割分担が単純になった：人の閲覧・編集はObsidian、AIはVM側フォルダを直接読み書き、Gitが運搬と履歴管理を担う。AI側にObsidianの書式の作法が要るなら、スキル集で別途教える
- ルールが要求する操作と、起動時に許可するツールを揃える。ルールに「編集後にcommit＆push」と書いても、gitの実行を許可していなければ、無人実行ではそこで止まる
