---
title: "レッスン10 - まとめと次のステップ"
description: "Copilot CLIワークフロー、2件のプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toysの継続的なワークフロー全体でGitHub Copilot CLIを使用しました。次の作業を行いました。

- Codespaceを準備し、Copilot CLIをインストールし、プロジェクトを調査し、あらかじめ用意されたフィルターIssueを見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認し、最初のプルリクエスト（PR）を手動でマージしました。
- フィルターIssueから開始し、Planモードでアプローチを定義し、Autopilotモードで実装し、Interactiveモードでレビューしました。
- カスタム指示でエージェントを案内し、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol（MCP）サーバーを追加し、実ブラウザーでフィルター動作を確認しました。
- 要件、カバレッジ、スキル結果、ブラウザーからの証拠を評価する品質保証（QA）カスタムエージェントを作成して選択しました。
- フィルター変更全体をレビューし、フィルターPRへのAgent Mergeを承認しました。
- コンテキスト、モデル、共有、任意のクラウド委任用のスラッシュコマンドを調べました。

## 作成した成果

ワークショップには、更新済みの `main` ブランチから作成された各ブランチ上に、2つのPRマイルストーンがあります。

1. **星評価:** ゲームカードに既存の `starRating` と明示的な未評価状態を表示します。
2. **フィルターと品質ワークフロー:** フィルターを実装し、指示を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QAプロファイルを作成し、関連テストを含めます。

フィルターの計画からPR作成まで、同じ会話とブランチを使用しました。ワークショップを効率化するために、この作業を1つのPRにまとめました。

## 検証方法の違い

コードを複数の方法で確認しました。自動テスト、自分自身によるブラウザー検査、MCP経由のCopilotによるブラウザー調査です。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、新しい形式で報告しました。QAは、その結果を要件レビューとテストカバレッジと合わせてまとめました。

追加するテストは、本当のギャップを埋める必要があります。新しいテストを必要としないQA実行でも正しい場合があります。マージを承認する前に、コードと証拠を確認し、変更の影響を受ける証拠を更新してください。

## ベストプラクティス

Copilotに与えるコンテキストとツールが、その作業を左右します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QAプロファイルを作成し、MCPサーバーを設定しました。これらのカスタマイズは会話間で再利用し、チームのニーズに合わせて調整してください。指示は基準を設定し、スキルは反復可能なタスクを記述し、カスタムエージェントは専門的な役割を定義し、MCPサーバーは外部ツールを接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合う**モードとモデル**を選択してください。作業方法を検討する際は **Plan** を、集中的な変更を確認しながら進める際は **Interactive** を、適切にスコープされたタスクには **Autopilot** を使用します。定型的な編集には高速なモデルを、複雑な作業には高性能なモデルを選択してください。

インフラストラクチャと同じくらい、コンテキストが重要です。何を構築するか、なぜ必要なのか、どのように実装するかを明確に記述すると、出力に大きな影響があります。

## 詳細を確認する

コアワークフローを完了しました。確認しておく価値のあるCLI機能をいくつか紹介します。

- `/review` を使用してコードレビューエージェントに変更の分析を依頼します。
- `/rubber-duck` を使用して問題を整理し、別の視点を得ます。
- `/fleet` を使用して、独立したサブタスクを並列に処理します。
- `/worktree` を使用して、別のタスクを分離します。
- `/delegate` を使用してタスクをCopilot cloud agentに委任します。

## 次のステップ

ツールの習熟度を上げる最良の方法は、継続して使用することです。本番コード、趣味のコード、長年温めてきた小さなアプリに使用してください。チームメンバーと学びを共有し、彼らの学びからも学びましょう。いつものように、ドキュメントを調べてください。

ターミナルからTailspin Toysを拡張する場合は、任意の[Foundry Backer Conciergeシリーズ][foundry]に進んでください。他の環境と比較するには、[VS Codeワークショップ][vscode]、[GitHub Copilot appワークショップ][app]、または[Copilot cloud agentワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLIについて][about-cli]
- [Copilot CLIコマンドリファレンス][cli-reference]
- [Copilot CLIのカスタマイズ][customize-cli]
- [Copilot CLIでプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
