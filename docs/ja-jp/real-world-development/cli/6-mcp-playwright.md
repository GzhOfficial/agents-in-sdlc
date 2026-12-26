---
title: "レッスン6 - Playwright MCPで機能を検証する"
description: "Copilot CLIでPlaywright MCPを確認または設定し、ブラウザーでフィルター機能を調査します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

すでに説明したように、コードを書くこと以上に必要な作業があります。データや外部サービスを扱う必要があり、Copilotが利用できる自動化を追加する必要があります。ここでMCPサーバーが役立ちます。MCPサーバーを使用すると、CopilotはCLIに組み込まれた機能の範囲を超えて、より多くのツールとサービスを利用できます。

このレッスンでは、次のことを行います。

- Model Context Protocol（MCP）とは何か、Copilot CLIがどのように使用するかを理解します。
- Playwright MCPサーバーがまだ利用できない場合は追加します。
- エージェントにブラウザーを操作させ、フィルター機能を調査します。

## シナリオ

単体テストやエンドツーエンドテストも重要ですが、UIの更新を検証するには実際にUIを操作する必要があります。Copilotが通常の利用者と同じ方法で作業中のWebサイトを使用できるようにし、変更の作成方法をさらに自動化して、更新が期待どおりに動作するという確信を高めます。

## Model Context Protocol（MCP）とは？

[Model Context Protocol（MCP）][mcp-blog-post]は、AIエージェントが外部ツールやサービスと通信する方法を提供します。MCPを使用すると、AIエージェントは外部ツールやサービスとリアルタイムで通信できます。そのため、最新の情報にアクセスし、ユーザーに代わって操作を実行できます。

これらのツールやリソースはMCPサーバー経由でアクセスされ、MCPサーバーはAIエージェントと外部ツール・サービスの橋渡しをします。各MCPサーバーは、AIエージェントが利用できる一連のツールやリソースを表します。

よく利用される既存のMCPサーバーには、次のものがあります。

- **[GitHub MCP Server][github-mcp]**：GitHubリポジトリ、Issue、プルリクエストを管理するAPIへのアクセスを提供します。
- **[Playwright MCP Server][playwright-mcp-server]**：Playwrightを使用したブラウザー自動化機能を提供します。

ほかにも多くのMCPサーバーがあります。エコシステムの発見性と貢献を高めるため、GitHubは[MCPレジストリ][mcp-registry]を提供しています。

> [!CAUTION]
> MCPサーバーは、プロジェクトのほかの依存関係と同じように扱ってください。使用前にソースコードを確認し、公開元を検証し、セキュリティ上の影響を検討してください。

## Playwright MCPサーバーを追加する

Playwright MCPサーバーがまだ利用できない場合は追加し、Copilotが通常の利用者と同じ方法でWebサイトを操作できるようにします。

> [!NOTE]
> Playwright MCPがCopilot CLIですでに設定されている場合は、セットアップ手順をスキップして次のセクションに進んでください。

1. Codespaceに戻ります。
2. Copilot CLIで次のコマンドを入力し、MCPサーバー追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. Nameに`playwright`を入力し、<kbd>Tab</kbd>を押します。
4. <kbd>Enter</kbd>を押してサーバータイプを**STDIO**として確認し、<kbd>Tab</kbd>を押します。
5. **Command**ダイアログに次を貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd>（Mac）または<kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）を押して、新しいMCPサーバーを保存します。
7. <kbd>Esc</kbd>を押してMCPダイアログを終了します。

## Playwright経由でCopilotに機能を調査させる

これまで機能が期待どおり動作することを手動で確認しました。ここでは、Copilotで利用できるPlaywright MCPサーバーを使用して同じ確認を行います。

1. 次のプロンプトを使用して、CopilotにPlaywright MCPサーバーを使用した機能検証を依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 通常はCopilotが自動的にMCPサーバーを使用するため、明示的に指示する必要はありません。ただし、使用すべきサーバーを把握している場合は、作業の方向性を示してあげると有効です。より一貫した結果を得やすくなり、トークンの節約にもなります。

2. Copilotがブラウザーで実行する各ステップを確認し、機能が動作するかどうかを検証します。
3. レポートを読み、すべて期待どおり動作するか確認します。

Copilotはサーバーを起動し、Playwrightを使用してWebサイトを操作し、サーバーを停止し、レポートを提供します。

## まとめと次のステップ

お疲れさまです。Copilot CLIから実ブラウザーでPlaywright MCPサーバーを使用し、機能を確認しました。振り返ると、次を行いました。

- Model Context Protocol（MCP）とは何か、Copilot CLIがどのように使用するかを学習しました。
- Playwright MCPサーバーが利用できない場合は追加しました。
- エージェントにブラウザーを操作させ、フィルター機能を調査しました。

次に、スキルとブラウザーツールを専門的な役割にまとめる[QAカスタムエージェントを作成][next-lesson]します。

## リソース

- [MCPとは何か、なぜ話題なのか][mcp-blog-post]
- [Microsoft Playwright MCPサーバー][playwright-mcp-server]
- [Copilot CLIにMCPサーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
