---
title: "レッスン8 - 機能PRを作成してマージする"
description: "フィルター、指示、スキル更新、QAプロファイル、テストをまとめて確認し、PRを作成してAgent Mergeを使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルターの実装、指示の更新、スキル更新、品質保証（QA）プロファイル、テストが1つのブランチに保存されています。次にまとめて確認し、プルリクエストを作成します。星評価のプルリクエスト（PR）はユーザー自身がマージしましたが、今回は**Agent Merge**に管理を任せます。

> [!NOTE]
> 通常は、機能、指示の更新、スキル更新、QAエージェントを別々のPRに分割します。ワークショップを効率化するため、フィルターと品質ワークフロー全体を1つの会話とブランチにまとめ、このPRですべての作業を取り込みます。

このレッスンでは、次のことを行います。

- Agent Mergeとは何か、マージライフサイクルをどのように自動化するかを学習します。
- 機能変更全体と検証証拠を確認します。
- フィルターPRを作成します。
- 確認後にだけAgent Mergeを有効にし、PRがマージされたことを確認します。

## シナリオ

フィルターワークフロー全体を通じて、Copilotを使用して機能の計画、実装、検証を行いました。Tailspin Toysでは、残りのPR作業を自動化しつつ、マージ承認は開発者が管理できる状態を維持したいと考えています。

## Agent Mergeの紹介

**Agent Merge**は、プルリクエストをマージするために必要な残りの作業を自動化します。有効にすると、失敗した継続的インテグレーション（CI）チェックの修正、レビューコメントへの対応、必要に応じたrebaseなど、PRの進行を妨げる要因をCopilotが処理し、リポジトリで許可されている場合はGitHubの自動マージを有効にします。

これまで、**Merge pull request**はユーザー自身が選択していました。Agent Mergeにこの責任を任せることができます。作業を確認し、準備ができていると判断してからAgent Mergeを有効にしてください。

## Agent Mergeを使用してPRを管理する

すべてのコードが作成されたので、まとめて確認し、PRを作成して、残りのプロセスをAgent Mergeに任せます。

1. Codespaceに戻ります。
2. `/agent`を入力してエージェントダイアログを開きます。
3. オプション一覧から**Default**を選択し、<kbd>Enter</kbd>を押します。
4. `/pr create`コマンドを使用して新しいPRを作成します。
5. `/pr agentmerge`を使用してagent mergeを有効にします。
6. CopilotがPRの継続的インテグレーションを監視します。すべて成功すると、マージを実行します。
7. 「PR #14 was squash-merged successfully」のような内容のCopilotメッセージが表示されることを確認します。

> [!IMPORTANT]
> Agent Mergeは、必須承認、ブランチ保護、マージキュー、リポジトリ設定、権限不足を回避しません。ブロックされた場合は報告された理由を確認し、リポジトリで許可されている場合は、レビュー済みのマージを手動で完了してください。

## まとめと次のステップ

コード生成、テスト、コード検証、プルリクエスト処理など、開発プロセスの複数の部分を自動化しました。次を行いました。

- Agent Mergeとは何か、マージライフサイクルをどのように自動化するかを学習しました。
- 機能変更全体と検証証拠を確認しました。
- フィルターPRを作成しました。
- 確認後にだけAgent Mergeを有効にし、PRがマージされたことを確認しました。

次に、コンテキスト、モデル、共有、任意のクラウド委任に使用できる[Copilot CLIのスラッシュコマンドをさらに確認][next-lesson]します。

## リソース

- [Copilot CLIでプルリクエストを管理する][manage-prs]
- [Copilot CLIコマンドリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
