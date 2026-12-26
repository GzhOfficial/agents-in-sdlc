---
title: "レッスン9 - GitHub Copilot CLIのスラッシュコマンド"
description: "コンテキスト管理、モデル選択、セッション共有、任意のクラウド委任に使用するスラッシュコマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

優れたCLIツールと同様に、GitHub Copilot CLIには操作用のスラッシュコマンドが多数用意されています。これらのコマンドは高度な機能、内部情報、追加設定オプションを提供します。`/diff`、`/mcp`、`/skills`、`/agent`、`/pr`などはすでに使用しました。ここでは、ほかの便利なコマンドをいくつか確認します。

このレッスンでは、次のことを行います。

- `/context`と`/compact`を使用して、Copilotによる会話コンテキストの管理方法を確認します。
- `/model`を使用して利用可能なモデルを確認します。
- `/share`でセッションをエクスポートまたは共有する方法を学習します。
- 並列作業、worktree、cloud agentへの委任に使用できる任意コマンドを確認します。

## シナリオ

CLIワークフローのコア部分を完了しました。ここでは、コンテキスト管理、モデル切り替え、セッション共有、必要に応じた[Copilot cloud agent][about-cloud-agent]への作業委任など、追加機能を確認します。

## Copilot CLIのコンテキストを確認する

規模が大きい、または複雑なタスクを扱う場合、モデルの最大コンテキストウィンドウに達することがあります。Copilot CLIは必要に応じて会話を自動的に圧縮し、スラッシュコマンドを使用して確認または手動で圧縮できます。

1. Codespaceに戻り、まだ開いていない場合はリポジトリルートからCopilot CLIを起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、システム指示、ツール、メッセージ、空き領域によるコンテキストの分類を確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. 再度`/context`を入力して結果を比較します。会話がすでに短い場合は、大きな変化がない可能性があります。

> [!NOTE]
> Copilot CLIはコンテキストウィンドウが埋まると自動的に圧縮します。圧縮するタイミングを選びたい場合は`/compact`を使用してください。無関係なタスクに切り替えて新しい会話を開始する場合は、`/clear`または`/new`を使用してください。

## モデルを選択する

モデルごとに得意分野が異なり、開発者ごとに好みも異なります。Copilot CLIでは、使用するモデルを一覧表示して選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用情報を確認します。
3. 現在のモデルを使用し続けるか、別のモデルを選択するか、<kbd>Esc</kbd>を押して一覧を閉じます。

## セッションを共有する

チームで協力し、学びを共有すると、AIツールの利用方法を改善できます。`/share`コマンドを使用すると、セッションをMarkdownまたはHTMLファイルにエクスポートしたり、共有可能なリンクを作成したり、GitHub gistとして公開したりできます。

1. `/help`を入力し、インストールされたバージョンでの`/share`オプションを確認します。
2. このセッションを共有する場合は、ローカルMarkdownエクスポートの`/share file`など、ニーズに合った宛先を選択します。
3. 誰かに送信または公開する前に、エクスポートされた内容を確認します。セッションのエクスポートには、プロンプト、応答、プロジェクトの詳細が含まれる場合があります。

リンクやgistの公開は任意です。チームが共有を意図していないリポジトリや会話の内容は公開しないでください。

## 任意：スケールアウトまたは委任

ワークショップのコア部分は完了です。Copilot CLIには、規模の大きなタスク向けのコマンドも用意されています。

- `/fleet`は、独立したサブタスクをサブエージェント間で分割し、並列実行できます。
- `/worktree`は、別タスク用に分離されたGit worktreeを作成できます。
- `/delegate`は、タスクをCopilot cloud agentに送信できます。cloud agentは非同期で作業し、プルリクエストを作成する場合があります。

これらのコマンドは、追加のworktreeやリモート作業を作成する可能性があるため任意です。実行する前に、新しく、適切にスコープされたタスクを開始し、通常のワークフローで結果を確認してください。非同期エージェントの作業について詳しく調べる場合は、[cloud agentワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

Copilot CLIでスラッシュコマンドを使用すると、設定、セッション共有、内部の処理状況を確認できます。このレッスンでは、次を行いました。

- `/context`と`/compact`を使用して、Copilotによる会話コンテキストの管理方法を確認しました。
- `/model`を使用して利用可能なモデルを確認しました。
- `/share`でセッションをエクスポートまたは共有する方法を学習しました。
- 並列作業、worktree、cloud agentへの委任に使用できる任意コマンドを確認しました。

Copilot CLIにはほかにもスラッシュコマンドがあり、確認できる内容も多数あります。[学習した内容を振り返り][next-lesson]、学習を続けるための次のステップを確認しましょう。

## リソース

- [Copilot CLIコマンドリファレンス][cli-reference]
- [Copilot CLIのコンテキスト管理][context-management]
- [Copilot cloud agentについて][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
