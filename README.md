# 京チカ (Kyotika Web)

京都のランドマークを登録・管理し、クイズで遊べる Rails アプリケーションです。
トップページはクイズ画面で、ランドマークの登録・編集はログイン後の管理画面から行います。

公開サイト: https://kyotika.millvalleystudio.com/

## 環境要件

- Ruby 4.0 系（`.ruby-version` を参照）
- Rails 8.1 系（`Gemfile` を参照）
- SQLite 3
- Node.js は不要（Importmap / Propshaft を使用）

## セットアップ

```bash
bin/setup --skip-server
bin/dev
```

- `bin/setup` は依存 gem のインストールと `db:prepare`（DB 作成・マイグレーション）を行います
- DB の新規作成時は `db:prepare` が seed も自動投入します（本番の初回起動時も同様。投入分は未割当として管理者のみ管理画面で閲覧可）
- サーバーまで起動する場合は `--skip-server` を付けずに `bin/setup` を実行します
- 既存の DB には自動投入されません。`db/seeds/` に追加された行を取り込む場合は `bin/rails db:seed` を実行します
- `db:seed` は不足している行だけを追加します（同じ内容で再実行しても行は増えない）
  - 地域・タグは名前、ランドマークは名前と地域の組で既存の行と照合する
  - 既存の行は `updated_at` 以外更新されない
  - DB 側で名前や地域を変更・削除した行は、seed の内容で再度追加される
- 注意：`db:seed:replant` は users・アカウントごと全テーブルを消去するため、本番では使用しないこと

ユーザーが0人の状態では、ログイン画面から `/first_run` に転送されます。
詳細は「[アカウント管理](#アカウント管理)」を参照してください。

## サーバー起動

```bash
bin/dev
```

http://localhost:3000 でアクセスできます。
`bin/rails server` でも起動できます。

## 機能

### 通常クイズ

トップページ（`/`）がクイズの開始画面です。

1. 地域（全地域または特定の地域）と問題数を選択
2. 「スタート」で出題開始
3. 3択から回答
4. 結果ページで正解率と回答一覧を確認

- 問題数は 1〜対象ランドマーク数で指定
- 回答ごとに正誤・正解・ランドマーク名・出典 URL を表示
- 進行状況はセッションに保持（DB には保存しない）
- 「クイズをやめる」で回答記録をリセット
- 開発環境ではランドマーク ID を指定して出題対象を固定できる

### 地図クイズ

緯度・経度が登録されているランドマークを地図上で探すクイズです。

1. 地域と問題数を選択して開始
2. 地図をクリック/タップすると 🐕 が移動
3. きらめき ✨ の近く（約 300m）に来るとクイズが開く
4. 正解するとランドマークを発見（📍）。間違えても再挑戦できる

- 地図は Leaflet + OpenStreetMap（タイルと CDN の取得にネットワークが必要）
- 対象の約半数は最初は地図に表示されず、対象の半数（端数切り上げ）を発見すると出現する
- 発見した 📍 をタップすると名前を表示
- 「発見記録を見る」で一覧・発見のみ・タグ別に確認できる
- 結果画面では、未発見のランドマークの問題・正解・URL などの詳細を表示しない
- 進行状況はセッションに保持。「地図クイズをやめる」でリセット
- 緯度・経度の両方が必要なため、登録時に座標を入力すること

### ランドマーク・地域・タグ管理

ランドマーク・地域・タグの管理にはログインが必要です。

- メンバー：自分が登録したランドマークのみ表示・編集・削除できる
- 管理者：すべてのランドマークを表示・編集・削除でき、登録者（creator）を再割当できる
- 未割当のランドマーク（seed 投入分など）は管理者のみ閲覧できる
- タグ・地域の追加と編集はログインユーザーが可能。削除は管理者のみ
- ランドマークが紐づいている地域は削除できない
- 一覧画面では地域での絞り込みとキーワード検索ができる

### 無効な URL の確認（管理者）

管理画面の「無効な URL」では、URL チェックの結果を確認できます。

- 一覧は `doc/url_check_results.md` の `## Invalid URLs` セクションを読み込む
- 各行には DB に保存された `url_status` / `url_checked_at` も併記される
- 「再チェック」でそのランドマークの URL を個別に検証し、DB を更新できる

`bin/rails landmarks:check_urls` は DB を更新しますが、`doc/url_check_results.md` は更新しません。
調査結果ドキュメントは必要に応じて手動で更新してください。

### DB エクスポート（管理者）

管理画面の「DB エクスポート」から、seed 用の TSV を ZIP でダウンロードできます。

1. 「エクスポート開始」を押す（バックグラウンドジョブで生成）
2. 完了後に ZIP をダウンロード
3. 展開して `db/seeds/` に置き、`bin/rails db:seed` で取り込む

- 取り込みは不足している行の追加のみ（照合方法は「[セットアップ](#セットアップ)」を参照）
  - 既存の行への編集内容は反映されない
  - 名前や地域を変更したランドマークは、取り込み先に変更前の行があると新旧両方が残る
  - エクスポート元と同じ内容にするには、空の DB に取り込む（開発環境では `bin/rails db:seed:replant`。ユーザーも消去される）
- ZIP は `tmp/exports/seeds.zip` に生成される（一時領域のため、必要時にすぐダウンロードする）
- 登録者（creator）の情報は含まれないため、取り込んだランドマークは未割当になる
- ローカルの DB から `db/seeds/` へ直接書き出す場合は `bin/rails seeds:dump` を使う
- 本番（ONCE）では `seeds:dump` ではなく ZIP をダウンロードする（コンテナ内の `db/seeds/` は永続化されず、更新時に失われる）

## アカウント管理

ロールは「管理者」と「メンバー」、状態は「有効」と「無効」があります。
ランドマーク・地域・タグの管理はログイン必須です。

### 初回起動

ユーザーが0人の状態でログイン画面を開くと、最初の管理者作成画面（`/first_run`）に転送されます。

1. `/first_run` で管理者アカウントを作成（アカウント名は「京チカ」で作成される）
2. 自動投入された seed のランドマークを確認し、必要に応じて登録者を割り当てる（投入分は未割当で管理者のみ閲覧可）
3. メンバー管理画面の招待 URL を共有し、メンバーを登録する
4. 管理者は常時2人以上を推奨（単独管理者のパスワード忘れに備える）

### メンバー招待

1. 管理者でログインし「メンバー管理」を開く
2. 招待 URL をメンバーに共有（再生成するまで何度でも利用可）
3. メンバーは招待 URL から自己登録（ロールはメンバー固定）
4. 招待 URL を再生成すると、古い URL は無効になる

### ロールと状態の変更

「メンバー管理」から以下を行えます。

- ロールの変更（管理者 ⇔ メンバー）
  - 自分自身をメンバーに変更することはできない
  - 最後の有効な管理者をメンバーに変更することはできない
- メンバーの無効化・有効化
  - 無効化するとログインできなくなる
  - 登録したランドマークは残り、管理者のみ閲覧できる
- 仮パスワードの発行
  - パスワードを忘れたメンバーに管理者が設定する
  - 設定後、そのユーザーは再ログインが必要

### パスワードを忘れた場合

- メンバー：管理者に連絡し、メンバー管理画面で仮パスワードを発行してもらう
- 仮パスワードでログイン後、プロフィール画面で本パスワードに変更する
- プロフィール画面でパスワードを変更するには現在のパスワードが必要

### 緊急時（管理者がログインできない場合）

メール送信機能はないため、サーバーのコンソールから直接再設定します。

```bash
bin/rails console
user = User.find_by(email_address: "管理者のメールアドレス")
user.update!(password: "仮パスワード", password_confirmation: "仮パスワード")
user.sessions.delete_all  # 既存のログインをすべて無効にする
```

本番（ONCE）では次のように実行します。

```bash
once exec kyotika.millvalleystudio.com bin/rails console
```

復旧後は本人にプロフィール画面でパスワードを変更させてください。

## デプロイ (ONCE)

Docker イメージは Release 発行または Actions の手動実行
（`Publish Docker Image` ワークフロー）で GHCR に公開されます。
パッケージ: https://github.com/usutani/kyotika-web/pkgs/container/kyotika-web（public）

### イメージの公開（手動実行）

```bash
# 実行（master の最新コミットをビルドして GHCR に push）
gh workflow run publish-image.yml --ref master

# 実行状況の確認
gh run list --workflow=publish-image.yml --limit 3
gh run watch <run-id>              # 進行を追う
gh run view <run-id> --log-failed  # 失敗時のログ
```

- 付与タグは `latest` と `sha-<short>`（Release 発行時は semver タグも付与）
- 同じコミットで再実行すると `latest` / `sha-xxxx` は上書きされる
- 実行にはリポジトリへの write 権限が必要（管理者である必要はない）

### 初回デプロイ

```bash
once deploy ghcr.io/usutani/kyotika-web:sha-xxxx --host kyotika.millvalleystudio.com
```

- `sha-xxxx` は使いたいイメージのタグ（Actions の実行結果や Packages 画面で確認）
- `:latest` でも可だが、更新検知の確実性から `sha-` タグ指定を推奨

### 更新（2回目以降）

```bash
once update kyotika.millvalleystudio.com --image ghcr.io/usutani/kyotika-web:latest
```

### バージョン確認

```bash
once exec kyotika.millvalleystudio.com bundle info rails
```

出力が `Gemfile.lock` に記載の rails バージョンと一致していれば、
新しいイメージで動作している。

### バックアップ

本番の SQLite データベースは `storage/` 配下（`production.sqlite3` など）にあります。
必要に応じて ONCE のバックアップを取得してください。

```bash
once backup kyotika.millvalleystudio.com kyotika-backup.tar
```

自動バックアップを有効にするには、保存先を絶対パスで指定します（`--auto-backup` だけではエラーになる）。

```bash
once update kyotika.millvalleystudio.com --auto-backup --backup-path /path/to/backups
```

### 復元

復元先のホスト名はバックアップ内の設定で決まります。
同じホスト名のアプリが残っていると `hostname already in use` で失敗するため、先に削除します。
削除から復元の完了まで、サイトは停止します。

```bash
# 1. 現在のデータを別名で退避（既存ファイルには上書きされない）
once backup kyotika.millvalleystudio.com kyotika-before-restore.tar

# 2. 既存のアプリを削除（データボリュームは残る）
once remove kyotika.millvalleystudio.com

# 3. バックアップから復元（新しいボリュームが作られる）
once restore kyotika-backup.tar
```

- 復元を確認できるまで、`once remove` に `--remove-data` を付けないこと（データボリュームも削除される）

### 動作確認

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://kyotika.millvalleystudio.com/up
curl -s -o /dev/null -w "%{http_code}\n" https://kyotika.millvalleystudio.com/
```

両方 `200` が返れば成功。ブラウザでは https://kyotika.millvalleystudio.com/ を開く。

## タスク

### URL チェック

全 landmark の URL を検証し、結果を DB にキャッシュします。

```bash
bin/rails landmarks:check_urls
```

- URL が空のランドマークはスキップ
- 各 URL に GET リクエストを送信
- ステータスを `url_status` カラムに保存
  - 2xx / 3xx: `valid`
  - それ以外: `invalid_<HTTPステータス>`
  - 例外: `error_<メッセージ>`
- チェック日時を `url_checked_at` カラムに保存
- 管理画面「無効な URL」から1件ずつ再チェックすることもできる

### HTTPS 変換

固定の ID リストにあるランドマークの HTTP URL を HTTPS に変換します（一度きりの移行用）。

```bash
bin/rails landmarks:upgrade_to_https
```

対象 ID は `lib/tasks/landmarks.rake` に定義されています。

### seed データ再読み込み

すべてのテーブルを Truncate してから seed を再実行します。

```bash
bin/rails db:seed:replant
```

ユーザー・アカウントも消去されるため、本番では使用しないでください。

### seed データ書き出し

DB の内容を `db/seeds/` の TSV に書き出します。管理画面で追加した地域・ランドマーク・タグを seed 化する手順：

```bash
bin/rails seeds:dump
```

- `regions.tab`、`tags.tab`、`landmarks.tab`、`taggings.tab` を上書きします
- `landmarks.tab` の `region` 列には地域名が入ります（手編集時は地域名で指定）
- 登録者（creator）の情報は書き出しません（seed 投入分は未割当になります）
- 書き出し後は `bin/rails db:seed` を再実行しても行が増えないことを確認してください
- 本番（ONCE）では使わず、「[DB エクスポート](#db-エクスポート管理者)」の ZIP を使ってください

## データ構造

全テーブルに `created_at` / `updated_at` があります（以下では省略）。
`users` / `accounts` / `sessions` は seed の対象外です。

### Landmarks テーブル

| カラム | 型 | 説明 |
|---|---|---|
| id | integer | ID |
| name | string | 名前（必須） |
| hiragana | string | 読み（必須、ひらがな） |
| latitude | float | 緯度（地図クイズに必要） |
| longitude | float | 経度（地図クイズに必要） |
| url | string | URL |
| question | string | クイズ問題（必須） |
| answer1 | string | 回答1（必須） |
| answer2 | string | 回答2（必須） |
| answer3 | string | 回答3（必須） |
| correct | integer | 正解（1-3、必須） |
| creator_id | integer | 登録者（users への参照、NULL は未割当） |
| region_id | integer | 地域（regions への参照、必須） |
| url_status | string | URL ステータス（valid/invalid_xxx/error_xxx） |
| url_checked_at | datetime | URL チェック日時 |

### Regions テーブル

| カラム | 型 | 説明 |
|---|---|---|
| id | integer | ID |
| name | string | 地域名（必須・一意） |
| hiragana | string | 読み（必須、ひらがな、ソート用） |

### Tags テーブル

| カラム | 型 | 説明 |
|---|---|---|
| id | integer | ID |
| name | string | タグ名（必須・一意） |

### Taggings テーブル

| カラム | 型 | 説明 |
|---|---|---|
| id | integer | ID |
| landmark_id | integer | ランドマーク ID（必須） |
| tag_id | integer | タグ ID（必須） |

### Users テーブル

| カラム | 型 | 説明 |
|---|---|---|
| id | integer | ID |
| name | string | 名前（必須） |
| email_address | string | メールアドレス（必須・一意・小文字に正規化） |
| password_digest | string | パスワードハッシュ |
| role | integer | 0: メンバー / 1: 管理者 |
| status | integer | 0: 有効 / 1: 無効 |

### Accounts テーブル

| カラム | 型 | 説明 |
|---|---|---|
| id | integer | ID |
| name | string | アカウント名（既定: 京チカ） |
| join_code | string | 招待コード（一意） |
| singleton_guard | integer | 単一レコードを保証するための値 |

### Sessions テーブル

| カラム | 型 | 説明 |
|---|---|---|
| id | integer | ID |
| user_id | integer | ユーザー ID（必須） |
| token | string | セッショントークン（必須・一意） |
| ip_address | string | IP アドレス |
| user_agent | string | User-Agent |
| last_active_at | datetime | 最終アクセス日時 |

## seed ファイル形式（`db/seeds/`）

いずれもタブ区切り（`.tab`）で1行目がヘッダです。ID 列はファイル内連番で、投入時に DB の ID に読み替えます。

- `regions.tab`: `id name hiragana created_at updated_at`
- `tags.tab`: `id name created_at updated_at`
- `landmarks.tab`: `id name region latitude longitude url question answer1 answer2 answer3 correct created_at updated_at hiragana url_status url_checked_at`
  - `region` は地域名（`regions.tab` の `name` と一致させること）
  - 一致する地域がない場合は「京都」の地域に割り当てられる（「京都」もない場合はエラー）
- `taggings.tab`: `id landmark_id tag_id created_at updated_at`（各 ID は同ファイル内の ID を指す）

## 開発

### 技術構成

- Rails 8.1 / Hotwire（Turbo + Stimulus）
- Importmap（JavaScript）/ Propshaft（CSS）
- SQLite

### CI

```bash
bin/ci
```

`bin/ci` は以下を順に実行します。

1. `bin/setup --skip-server`
2. `bin/rubocop`
3. `bin/bundler-audit check --update`（脆弱性 DB を更新してから監査。ネットワークが必要）
4. `bin/importmap audit`
5. `bin/brakeman`
6. `bin/rails test`
7. `env RAILS_ENV=test bin/rails db:seed:replant`（seed の冪等性確認）

システムテストは既定では実行されません。必要に応じて `bin/rails test:system` を実行してください。
テストは `test/` 配下（コントローラ・モデル・ジョブ）にあります。
