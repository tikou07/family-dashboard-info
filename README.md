# family-dashboard-info

家庭用ダッシュボードアプリ **familiy_dashboard** の、ホームページとプライバシーポリシーです。GitHub Pages で公開しています。

Google の OAuth アプリを本番公開するには、OAuth 同意画面の「ブランディング」に、ホームページとプライバシーポリシーの公開 URL を登録する必要があります。このリポジトリは、その2ページを置くためだけのものです。アプリ本体のコードはここには含まれていません（非公開リポジトリで管理しています）。

## 公開ページ

| ページ | URL |
|---|---|
| ホームページ | https://tikou07.github.io/family-dashboard-info/ |
| プライバシーポリシー | https://tikou07.github.io/family-dashboard-info/privacy.html |

Google Cloud コンソールの「Google Auth Platform → ブランディング」に、この2つの URL を登録しています。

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
