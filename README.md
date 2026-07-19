# GitHub 共通運用

このリポジトリは、`akaitigo` が所有するリポジトリへ適用する既定のコミュニティヘルスファイルを管理します。

## 方針

- Issue、Pull Request、レビューコメントは原則として日本語で記述する
- 1つのIssue・Pull Requestには1つの目的だけを持たせる
- 実装前に受け入れ条件を明確にし、完了時に検証結果を残す
- セキュリティ問題や秘密情報を公開Issueへ投稿しない
- リポジトリ固有の事情がある場合のみ、各リポジトリ側でテンプレートを上書きする

## 適用されるファイル

- `CONTRIBUTING.md`: 共通のコントリビューション手順
- `SECURITY.md`: 脆弱性の非公開報告手順
- `GOVERNANCE.md`: 言語、Issue、PR、セキュリティ、ブランチ保護の共通基準
- `.github/pull_request_template.md`: Pull Requestテンプレート
- `.github/ISSUE_TEMPLATE/`: バグ・機能提案・作業Issueフォーム

GitHubの仕様により、各リポジトリに同種のファイルが存在する場合は、そちらが優先されます。
