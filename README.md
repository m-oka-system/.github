# .github

m-oka-system の全リポジトリで共通に使う、Issue と PR のテンプレートの置き場である。

## 仕組み

自分のテンプレートを持たないリポジトリでは、GitHub がこのリポジトリのテンプレートを自動で表示する。
各リポジトリへのコピーは不要で、ここを直せば全体に反映される。

| ファイル | 用途 |
| --- | --- |
| `.github/ISSUE_TEMPLATE/bug.md` | バグ報告 |
| `.github/ISSUE_TEMPLATE/feature.md` | 機能追加・改善 |
| `.github/pull_request_template.md` | PR の説明 |

## 注意点

- 既定のテンプレートとして使うには、このリポジトリを公開にしておく必要がある。
- 公開リポジトリなので、非公開の情報は書かない。
- リポジトリ側に `.github/ISSUE_TEMPLATE` があると、ここの Issue テンプレートは 1 つも使われない。
