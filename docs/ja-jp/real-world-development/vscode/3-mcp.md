---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルター機能を構築しました。プルリクエストを作成する前に、ブラウザー上で実際に動作することを確認してください。アプリケーションを手動で操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーを操作させて機能をテストしてもらいます。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol（MCP）の概要と、MCP サーバーが Copilot を新しいツールで拡張する仕組みを学びます。
- Playwright MCP サーバーをワークスペースに追加します。
- Copilot にブラウザーでフィルター機能を手動テストさせます。
- ブランチを公開してフィルター機能のプルリクエストを作成します。

## Model Context Protocol（MCP）とは

エージェントモードは、エディターの外部にアクセスできるようになると、はるかに強力になります。Model Context Protocol（MCP）は、Copilot がそれを実現するための仕組みです。エージェントが外部ツールやサービスと通信するための標準的な方法です。

![エージェントモードの内部動作と、コンテキスト、LLM、MCP サーバーや VS Code 拡張機能が提供するツールとの対話を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)は、AI エージェントが外部ツールやサービスと通信する手段を提供します。MCP を使用すると、AI エージェントはリアルタイムで外部ツールやサービスと通信できるため、最新情報（リソース）にアクセスし、代理で操作（ツール）を実行できます。

これらのツールとリソースには MCP サーバー経由でアクセスします。MCP サーバーは、AI エージェントと外部ツールおよびサービスの間の橋渡しです。既存の API や NPM パッケージなどのローカルツールなど、外部ツールとの通信を管理します。MCP サーバーごとに、AI エージェントがアクセスできるツールとリソースのセットが異なります。

一般的な既存 MCP サーバーには次のものがあります。

- **[GitHub MCP サーバー](https://github.com/github/github-mcp-server)**: GitHub リポジトリ管理用の API セットへのアクセスを提供します。AI エージェントが、新しいリポジトリの作成、既存リポジトリの更新、Issue とプルリクエストの管理などを行えるようにします。
- **[Playwright MCP サーバー](https://github.com/microsoft/playwright-mcp)**: Playwright を使用したブラウザー自動化機能を提供します。AI エージェントが、Web ページへの移動、フォームへの入力、ボタンの選択を行えます。

ほかにもさまざまなツールやリソースへのアクセスを提供する MCP サーバーがあります。GitHub はエコシステムの発見と貢献を促進する[MCP レジストリ](https://github.com/mcp)を提供しています。

> [!CAUTION]
> セキュリティの観点では、MCP サーバーをプロジェクトのほかの依存関係と同じように扱ってください。MCP サーバーを使用する前に、ソースコードを慎重に確認し、公開元を検証し、セキュリティへの影響を検討してください。信頼できる MCP サーバーだけを使用し、機密リソースや操作へのアクセス許可には注意してください。

## MCP 設定を確認する

`.vscode/mcp.json` ファイルは、この VS Code ワークスペースで利用可能な MCP サーバーを設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. `github` サーバーがすでに設定されていることを確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` エントリはプロジェクトテンプレートに含まれるため、前の演習で Copilot がバックログの Issue を読み取れました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使用するため、ローカルにインストールする必要はありません。VS Code が HTTP 経由で接続し、Copilot がツールを最初に使用するときに GitHub で認証します。

## Playwright MCP サーバーを追加する

次に 2 番目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]は Copilot が制御できるブラウザーを提供します。これは機能をテストするために必要なものです。

1. `.vscode/mcp.json` に `github` と並べて `playwright` エントリを追加し、ファイルが次のようになるようにします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` サーバーとは異なり、`playwright` は**ローカル**サーバーです。VS Code が `npx @playwright/mcp@latest` を実行して、ローカル環境でサーバーを起動します。`--headless` フラグは、表示ウィンドウを使わずにブラウザーを実行するよう Playwright に指示します。Codespace には表示用デスクトップがないため、この設定が必要です。

> [!NOTE]
> Tailspin Toys プロジェクトでは、すでにエンドツーエンドテストに Playwright を使用しているため、必要なブラウザーがインストール済みであることが多いです。Copilot がブラウザーが見つからないと報告した場合は、`npx playwright install chromium` を実行して再試行させてください。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**オンデマンド**で起動します。Copilot がサーバーのツールを初めて必要とするときにサーバーを起動し、信頼してよいか確認します。

1. `.vscode/mcp.json` の `playwright` エントリ上に **Start** 操作が表示されます。選択してサーバーを起動し、設定が正しいことを確認します。
2. VS Code がサーバーを信頼するか確認を求めた場合は、設定を確認してサーバーを信頼し、起動できるようにします。

手動で起動することは任意です。起動を省略した場合は、次の手順で Copilot がツールを初めて必要とするときにサーバーが起動し、信頼確認が表示されます。

## フィルター機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]は、Copilot が操作できる実ブラウザーを提供します。自分でページを開いて機能を確認する代わりに、エージェントがページを開き、移動してフィルターを適用し、結果を会話内に報告できます。会話を離れずに機能が期待どおり動作するか確認する最速の方法です。

内部では、Playwright MCP サーバーはスクリーンショットではなく、ページの[アクセシビリティツリー][playwright-mcp-server]を使用します。つまり、ボタン、リンク、リスト項目などの構造化されたラベル付き要素を、支援技術と同じ方法でエージェントが判断します。簡単な機能チェックを、軽いアクセシビリティの正常性チェックとしても利用できます。

サーバーを接続し、アプリケーションを起動したら、Copilot に構築したばかりのフィルター機能を確認させましょう。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、各手順を実行し、結果を報告します。Issue の受け入れ基準と照らして概要を確認します。問題がある場合はフォローアップの質問を送るか、プルリクエストを作成する前に修正させてください。

> [!NOTE]
> このテストでは、アプリケーションを `http://localhost:4321` で実行しておく必要があります。開発サーバーを停止した場合は、プロンプトを送信する前に再起動してください。Copilot が Playwright MCP サーバーを初めて使用するときにブラウザーのダウンロードが必要になる場合があります。ブラウザーが見つからないと報告された場合は、`npx playwright install chromium` を実行して再試行させてください。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認できたので、チームがレビューできるようプルリクエスト（PR）を作成できます。まず、`filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルに移動し、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンを使用してコミットメッセージを生成します。

   ![行った変更を示す Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## プルリクエストを作成する

github.com や GitHub コマンドラインインターフェイス（CLI）など、プルリクエストを作成する方法はいくつかあります。すでに GitHub Copilot を使って作業しているため、Copilot に PR を作成させましょう。関連する Issue を検索し、それに関連付けた PR を作成できます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. エージェントドロップダウンで **Agent** を選択し、Copilot が GitHub ツールを使用できるようにします。
3. Copilot に PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、Copilot が情報を収集して操作を実行できるようにします。GitHub ツールを初めて使用するときは、GitHub の認証を求められる場合があります。プロンプトに従って許可してください。
5. Copilot が Issue を検索し、正しい Issue を見つけて PR を作成する様子を確認します。
6. Copilot が生成したリンクを選択してプルリクエストを確認します。ただし、**まだマージしないでください**。

## まとめと次のステップ

お疲れさまです。この演習では、次のことを行いました。

- Model Context Protocol（MCP）の概要と、MCP サーバーが Copilot を新しいツールで拡張する仕組みを学びました。
- Playwright MCP サーバーをワークスペースに追加しました。
- ブランチを公開する前に、実ブラウザーでフィルター機能を手動テストするために使用しました。
- ブランチを公開してフィルター機能のプルリクエストを作成しました。

MCP サーバーを使って機能を*テスト*しましたが、MCP は Copilot を拡張する方法の一つにすぎません。次に、アクセシビリティレビューなどの集中タスクを効率化するために[カスタムエージェントを作成][next-lesson]しましょう。

## リソース

- [MCP とその重要性について][mcp-blog-post]
- [Microsoft Playwright MCP サーバー][playwright-mcp-server]
- [GitHub MCP サーバー][github-mcp-server]
- [GitHub MCP レジストリ][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
