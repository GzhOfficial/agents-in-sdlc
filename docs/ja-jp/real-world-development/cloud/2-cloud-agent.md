---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に苦しんでいない組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がないためバックログに残っている機能要求などが該当します。GitHub Copilot の cloud agent は、コードの更新や機能の追加などのタスクを自律的に実行できます。作業が完了すると、人間の開発者がレビューできるドラフト PR が生成されます。これにより、退屈なタスクを任せられ、開発プロセスを加速しながら、開発者は全体像に関する項目に集中できます。

Copilot cloud agent を使って、次のことを確認します。

- コード生成用の環境をカスタマイズする。
- 操作を安全に実行する。
- Issue のスコープを明確にする重要性を理解する。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys では、いくつかの技術的負債に取り組む必要があります。最初のサイト作成時に契約した担当者はドキュメントを十分に整備しておらず、実際にはドキュメントがほぼありません。まずは、アプリケーション内のすべてのエクスポート済み関数に TSDoc ドキュメントコメントを追加することを検討しています。

また、デザインチームはゲームの発見体験を改善する準備を進めています。各ゲームの詳細ページに、同じカテゴリに属するほかのゲームである関連ゲームを表示し、ユーザーがブラウズを続けられるようにしたいと考えています。現時点では洗練された実装は必要なく、UX の受け入れテストに使用できる形を実現したいということです。これはブロッカーになっていますが、現在は優先度の高いほかの Issue があります。

これらは優先度が下がりやすいタスクの例であり、Copilot cloud agent に割り当てるのに適しています。Copilot cloud agent はタスクを非同期で処理するため、開発者はほかの作業に集中できます。その後、Copilot の作業をレビューし、すべてが期待どおりか確認できます。

## GitHub Copilot cloud agent の紹介

[GitHub Copilot cloud agent][copilot-agents]は、人間の開発者と同じようにバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる][assign-issue]など、人間の開発者と同様に複数の方法で作業できます。割り当てられると、Copilot は進捗を追跡するドラフトプルリクエストを作成し、環境をセットアップしてタスクの作業を開始します。作業中または完了後に Copilot のセッションを確認できます。提案された解決策をレビューできる状態になると、プルリクエストでユーザーにタグ付けします。

## スコープを明確にした指示の重要性

GitHub Copilot には魔法のような機能はありません。考えることを省略することはできません。見た目は簡単な操作でも、詳細を確認すると複雑になることがあります。[Copilot cloud agent のタスクのスコープを適切に設定][cloud-agent-best-practices]してください。AI ペアプログラマーとして扱い、段階的に作業して学び、試行しながら調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示とそれが Copilot をどのようにガイドするかを確認しました。カスタム指示のハンズオン演習をすでに完了している場合は、`.github/copilot-instructions.md` の動作を確認したはずです。完了していない場合は、ここで簡単に確認してください。作業を Copilot cloud agent に割り当てる前に、このリポジトリに含まれる指示ファイルを読み取り専用で確認し、後からその影響を見つけられるようにします。

リポジトリの GitHub Web UI または、すでに起動している Codespace で次のファイルを開いてください。

- `.github/copilot-instructions.md` - **Code standards** セクション、特に TypeScript の規約と TSDoc ドキュメントコメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` - 指示の適用範囲を `**/*.test.ts` ファイルに限定する `applyTo` フロントマターに注目します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てるとき、生成されるプルリクエストに含まれる TSDoc ドキュメントコメント、TypeScript の規約、コメントヘッダーに注目してください。これらは指示ファイルから取得されます。後の演習で PR を確認するときに、改めて説明します。

## Copilot cloud agent の開発環境をセットアップする

コードの作成には、関係者を問わず特定の環境とセットアップスクリプトが必要になることが多く、すべてが適切な状態であることを確認します。タスクを Copilot に割り当てる場合も同様です。Copilot は SWE と同じような方法でタスクを実行します。

Cloud agent は作業環境に [GitHub Actions][github-actions]を使用します。この環境は、作業開始前に実行される[専用セットアップワークフロー][setup-workflow]を `.github/workflows/copilot-setup-steps.yml` に作成することでカスタマイズできます。これにより、必要な開発ツールと依存関係にアクセスできるようになります。ラボの流れと学習体験を円滑にするため、このラボではあらかじめ設定されています。Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザーバイナリ、移行済みでシードされた SQLite データベースを、単一の Astro アプリに対して利用できるようにします。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップステップをテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # このステップに必要な最小限の権限を設定します。Copilot の操作には専用トークンが割り当てられます。
    permissions:
      # セットアップステップでリポジトリをクローンする必要がある場合は、contents: read 権限が必要です。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ（現在は Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテストで使用するデータを持つローカル SQLite データベースを移行してシードします。
      - name: Set up the database
        run: npm run db:setup
```

通常の GitHub ワークフローファイルに見えますが、重要なポイントがいくつかあります。

- `copilot-setup-steps`という単一ジョブを含みます。このジョブは、Copilot がプルリクエストに着手する前に GitHub Actionsで実行されます。
- リポジトリの **Actions** タブからワークフローを手動で実行できる `workflow_dispatch` トリガーがあります。Copilot の実行を待たずに、ワークフローが正常に動作するかテストできます。

## ドキュメントを追加する

ドキュメントの重要性は誰もが理解していますが、多くのプロジェクトでは情報が古くなっているか、まったくありません。これは放置されがちな技術的負債で、生産性を低下させ、コードベースの保守や新メンバーの参加を難しくします。幸い、Copilot はドキュメント作成を得意としており、この Issue を Copilot cloud agent に割り当てるのに適しています。バックグラウンドで必要なドキュメントを生成します。後の演習で作業をレビューします。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択して新しい Issue を作成します。
5. **Title** を `Code lacks documentation` に設定します。
6. **Description** を次のように設定します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルの、新しく生成されたプルリクエストを開きます。リストに新しい PR が表示されない場合は、しばらく待ってブラウザーウィンドウを更新してください。
12. 数分後、Copilot が ToDo リストを作成していることを確認できます。

> [!NOTE]
> PR に Copilot の ToDo リストが表示されるまで数分かかる場合があります。Copilot は環境を作成し（前述のワークフローを実行）、プロジェクトを分析し、問題への対処方法を決定します。

13. リストと Copilot が実行するタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールすると、Copilot が Issue の作業を開始したという更新が表示されます。
15. **View session** ボタンを選択します。

  ![Copilot セッションビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターが表示されるまで、ウィンドウの更新が必要な場合があります。

16. ライブセッションをスクロールして、Copilot が問題をどのように解決しているか確認できます。コードを調査し、状態を理解し、作業を考えて判断し、適切な計画を立ててコードを作成する様子がわかります。

数分かかる場合があります。Copilot cloud agent の主な目的の一つは、タスクを非同期で実行し、ほかの作業に集中できるようにすることです。この機能を活用するため、もう一つのタスクを cloud agent に割り当て、アプリケーションの機能追加に取り組みます。

## ゲーム詳細ページに関連ゲームセクションを追加する

Copilot cloud agent は作業を分担できるため、ユーザーは一方のタスクに集中する一方でエージェントにほかのタスクを任せられます。関連ゲームセクションの追加は時間がかからない場合もありますが、その時間をほかのタスクに使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** を `Show related games on the game details page` に設定します。
6. **Description** を次のように設定します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

しばらくすると、Issue の最初のコメントに 👀 が表示され、Copilot が作業を開始したことがわかります。

![Copilot が作業中であることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 回目のリクエストに取り組みます。Copilot cloud agent は SWE と同じように作業するため、常に監視する必要はありません。完了したらレビューします。次に、カスタムエージェントの作成と使用に進みます。

## まとめと次のステップ

この演習では [GitHub Copilot cloud agent][copilot-agents]を確認しました。cloud agent を使うと、Issue を Copilot に割り当ててタスクを非同期で実行できます。技術的負債への対応、新機能の作成、コードベースのフレームワーク移行支援に使用できます。

次の概念を確認しました。

- コード生成環境をカスタマイズする。
- 操作を安全に実行する。
- Issue のスコープを明確にする重要性を理解する。
- Issue を Copilot に割り当てる。

Cloud agent がバックグラウンドで作業している間、カスタムエージェントの作成と使用に注目しましょう。[Copilot cloud agent は MCP サーバーも使用でき][cloud-agent-mcp]、カスタム指示も利用できます。これらは前のモジュールで確認しました。

## リソース

- [Copilot cloud agentについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
