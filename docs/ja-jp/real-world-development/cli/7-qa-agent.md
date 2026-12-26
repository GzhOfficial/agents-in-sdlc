---
title: "レッスン7 - QAエージェントを作成して使用する"
description: "Issue要件、quality-checksスキル、Playwright MCPを組み合わせるQAカスタムエージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks`スキルを使用して自動チェックを実行し、Playwright MCPを使用してブラウザーでフィルター体験を確認しました。次に、明確に定義されたQAプロセスを持つカスタムエージェントにこれらの機能をまとめます。

このレッスンでは、次のことを行います。

- カスタムエージェントが指示、スキル、MCPツールと連携する仕組みを確認します。
- 再利用可能な品質保証プロファイルを作成して確認します。
- QAエージェントを選択し、フィルターIssueに対する調査結果を確認します。

## シナリオ

Tailspin Toysでは、プルリクエスト（PR）を作成する前に、要件、コード品質、自動チェック、テストカバレッジ、ブラウザー動作を一貫してレビューすることを求めています。カスタムエージェントはQAプロセスを調整し、再利用可能なレポートを提供できます。

## カスタムエージェントとは？

カスタムエージェントは、Markdownプロファイルで定義されたCopilotの専門化されたバージョンです。プロファイルには、エージェントの目的、指示、利用可能なツールが記述されています。このワークショップでは、`.github/agents/qa.agent.md`にQAロールを定義し、Copilot CLIで選択します。

これまで使用したカスタマイズには、それぞれ異なる役割があります。リポジトリの指示はチームの基準を記述します。`quality-checks`スキルは反復可能なチェックをパッケージ化します。Playwright MCPはブラウザーツールを提供します。QAプロファイルは、これらの機能を使用して要件を評価し、調査結果を報告する方法をCopilotに指示します。これらを置き換えたり、別の会話を必要としたりするものではありません。

## QAプロファイルを作成する

機能PRを作成する前に、再利用可能なQAプロファイルを作成するようCopilotに依頼します。プロファイルは、QAが実行するチェックと守るべき境界を定義します。

1. Codespaceに戻り、フィルター会話がInteractiveモードになっていることを確認します。
2. デフォルトエージェントに新しいカスタムエージェントの作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しいエージェントを使用する前に、プロファイルを確認して、Copilotが意図したQAワークフローと境界を反映していることを確認します。これにより、検証のみを目的とする不完全または範囲の広すぎるエージェントが機能を変更することを防げます。

1. `/diff`を入力し、`.github/agents/qa.agent.md`を開きます。
2. フロントマターを確認します。`description`は必須です。`name`は任意ですが、指定するとエージェントに明確な表示名を付けられます。
3. プロファイルの指示を読み、QAが要件を起点として開始し、リポジトリの指示に従い、`quality-checks`スキルを実行し、Playwright MCPを使用することを確認します。
4. QAが根拠を示し、実装コードの変更前に確認し、変更のコミットやプルリクエストの作成を行わないことを確認します。
5. 生成されたプロファイルにこれらの責務や境界が欠けている場合は、続行前にデフォルトエージェントへ修正を依頼します。

## Issueに対してQAを実行する

会話の開始時に、Copilot CLIはプロジェクトエージェントを読み込みます。プロファイル作成後に同じフィルター会話を再開し、QAを選択して、Issueと計画判断をコンテキストとして使用できるようにします。

1. 次のプロンプトを使用してエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> エージェントを作成したばかりなので、利用可能なエージェント一覧に表示されない場合があります。エージェントは存在するため、上記のコマンドで有効化できます。

2. 次のプロンプトを使用して、QAエージェントに機能の確認を依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QAエージェントの作業が開始します。
4. 作業が完了したら、提供されたレポートを確認します。

## まとめと次のステップ

ワークフローに再利用可能な専門家の役割を追加し、その作業を確認しました。このレッスンでは、次を行いました。

- カスタムエージェントが指示、スキル、MCPツールと連携する仕組みを確認しました。
- 再利用可能な品質保証プロファイルを作成して確認しました。
- QAエージェントを選択し、フィルターIssueに対する調査結果を確認しました。

実装、スキル更新、QAプロファイル、テスト、検証レポートの確認準備が整いました。次に、[これらを機能PRにまとめ、Agent Mergeを使用][next-lesson]します。

## リソース

- [Copilot CLI用カスタムエージェントを作成する][create-agents]
- [カスタムエージェントの設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
