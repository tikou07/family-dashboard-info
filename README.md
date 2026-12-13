# family-dashboard-info

家庭用ダッシュボードアプリ **familiy_dashboard** の、ホームページとプライバシーポリシーです。GitHub Pages で公開しています。

Google の OAuth アプリを本番公開するには、OAuth 同意画面の「ブランディング」に、ホームページとプライバシーポリシーの公開 URL を登録する必要があります。このリポジトリは、その2ページを置くためだけのものです。アプリ本体のコードはここには含まれていません（非公開リポジトリで管理しています）。

## 公開ページ

| ページ | URL |
|---|---|
| ホームページ | https://tikou07.github.io/family-dashboard-info/ |
| プライバシーポリシー | https://tikou07.github.io/family-dashboard-info/privacy.html |

Google Cloud コンソールの「Google Auth Platform → ブランディング」に、この2つの URL を登録しています。

## アプリが求める権限

アプリには 2 種類のアカウントがあり、Google に求める権限（スコープ）が違います。どちらも同じ OAuth クライアントを使うため、同意画面には同じホームページとプライバシーポリシーへのリンクが出ます。

| アカウント | スコープ | 使いみち |
|---|---|---|
| メインのアカウント（1 つ） | `calendar.readonly`、`calendar.events`、`tasks` | 予定の表示と追加（既存の予定の変更・削除はしない）、タスクの表示・追加・完了 |
| 家族のアカウント（任意、1 人 1 つ） | `tasks` だけ | その人のタスクの表示・追加・完了 |

- 家族のアカウントは、本人が自分の Google アカウントでログインして許可します。カレンダーやメールには触れません。
- 家族のタスクは、持ち主の名前を付けて共用のタブレットに表示します。
- 本人が Google アカウントの「サードパーティのアプリとサービス」からアクセスを取り消すと、表示されなくなります。

## ファイル

- `index.html`：アプリの概要、主な機能、利用範囲
- `privacy.html`：Google ユーザーデータ（カレンダー、ToDo リスト）の取り扱い

ビルドは不要な静的 HTML です。`main` ブランチの直下をそのまま公開しています（Settings → Pages → Deploy from a branch / `main` / `/ (root)`）。

## 更新するとき

- `main` に push すると、数分で公開ページに反映されます。
- アプリが Google に求める権限（スコープ）や、データの扱いを変えたときは、`privacy.html` の内容と「最終更新日」も更新してください。
- ページの URL を変えたときは、Google Cloud コンソールのブランディングに登録している URL も変更してください。そのままにすると、同意画面のリンクが切れます。

## お問い合わせ

このリポジトリの [Issues](https://github.com/tikou07/family-dashboard-info/issues) からお願いします。
