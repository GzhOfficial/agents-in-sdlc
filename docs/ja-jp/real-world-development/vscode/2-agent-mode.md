---
title: "演習 2 - Copilot エージェントモードで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの簡単な更新でも、複数のファイルの更新やテストの実行が必要になるのが一般的です。開発者は通常、必要なファイルをすべて探し、変更を加え、テストを実行し、デバッグして、変更を見落としたファイルを見つけてから更新します。この繰り返しが続きます。

ここで Copilot エージェントモードが役立ちます。

Copilot エージェントモードは、IDE 内でより自律的に動作するよう設計されています。開発者と同様に、既存のプロジェクト構造を調査し、必要な更新を行い、テストなどのタスクを実行し、検出した問題を自動修正します。エージェントモードを使ってサイトに新機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードと cloud agent は異なる操作体験向けに構築されています。エージェントモードは IDE 内でタスクを実行し、迅速なフィードバックと対話ができます。cloud agent はチームメンバーとして非同期に動作し、Issue とプルリクエストを通して対話するペアプログラマーとして設計されています。

この演習では、次のことを学びます。

- Copilot エージェントモードがプロジェクトを調査し、関連ファイルを特定して連携した変更を行う方法。
- GitHub Copilot エージェントモードが UI とデータ層全体にわたる新機能を実装する方法。
- コードベースにマージする前に、Copilot エージェントモードが生成した変更とテストを確認する方法。

## シナリオ

ゲームの数が増えるにつれて、ユーザーがカテゴリと公開元で絞り込めるようにしたいと考えています。前の演習で publishers ヘルパーを追加したため、ここでは残りのデータ層、UI、テスト作業を Copilot エージェントモードで完了します。

## Tailspin Toys の Web サイトを実行する

変更を始める前に、Tailspin Toys の Web サイトを確認して現在の機能を理解しましょう。

この Web サイトは、開発者向けテーマのボードゲームクラウドファンディングプラットフォームです。ゲームの一覧表示と詳細表示ができます。この Web サイトは単一の Astro アプリで、ビルド時にページを静的 HTML としてレンダリングします。ページはフロントマター内から Drizzle ORM を介してローカル SQLite データベースを直接照会します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` に配置され、標準 DOM API を使用した小規模かつスコープを限定した Astro `<script>` でインタラクティブ機能を追加します。

### Web サイトを起動する

Web サイトの実行を簡単にするため、単一の Astro 開発サーバーを起動する `npm run dev` タスクを用意しています。GitHub Codespace で次の手順を実行できます。

1. Codespace に戻ります。前の演習後は `main` ブランチに戻っているはずです。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して Codespace 内に新しいターミナルウィンドウを開きます。
3. フィルター作業用の新しいブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備が完了すると、次のような URL を示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じてください。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルの Astro サーバーアドレス `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace を使用している場合、Codespace ターミナルから localhost URL のリンクを選択すると、`https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。これは Codespace がホストする Web サーバーへのプライベートトンネルです。

### Web サイトを確認する

Web サイトの起動後、機能を確認できます。主な機能は次のとおりです。

- **ホームページ**: タイトル、画像、説明付きのボードゲーム一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、公開元、カテゴリなどの詳細を確認できます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なるため、該当する手順で案内します。

Web サイトの初期実装は動作していますが、新しい機能を追加して拡張します。まずバックログを確認しましょう。プロジェクトをテンプレートからセットアップすると、Issue のバックログが自動的に作成されています。GitHub Copilot に項目を一覧表示させます。

1. Chat ビューのエージェントドロップダウンから **Agent** を選択します。**Agent** エージェントは、ファイル全体の変更を計画し、タスクを実装し、ターミナルコマンドを実行し、ツールを呼び出します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者は、特定のモデルを推奨しているわけではありません。このワークショップでは Claude Sonnet 4.5 を使用したため、その設定を手順に含めています。得られるコード提案が比較的一貫していて良好な学習体験につながることを期待しています。ただし、LLM は確率的に動作するため、ワークショップに記載した内容と異なる提案になる場合があります。これは正常で想定された動作です。

> [!NOTE]
> LLM は確率的に動作するため、Copilot がワークショップと異なる MCP コマンドを使用する場合があります。ただし、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信し、バックログの Issue を確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot がユーザーにとって最も有用な項目に基づいてバックログの優先順位を付けたことに注目してください。

## 指示ファイルを確認する

エージェントを使ってコードを生成する前に、Copilot に作業のコンテキストを提供する指示ファイルを確認することをおすすめします。[ユーザーインターフェイス（UI）][ui-instructions]ファイルには、Web サイトに機能を追加する際のガイダンスが含まれています。

1. Codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加の方法に関する全体的なガイダンスを確認します。次の項目があります。
   - アーキテクチャの概要。
   - コンポーネント設計、テスト容易性、アクセシビリティの原則。
   - 各ファイルタイプ向けの指示ファイルへのリンク。
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 指示ファイルでは、ほかの指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルの位置からの相対パスです。これにより再利用が可能になり、複雑な指示を管理しやすい小さな単位に分割でき、例やテンプレートを提供できます。

## フィルター機能を実装する

フィルター機能を完成させるには、アプリケーションに少なくとも 3 種類の更新が必要です。

- データ層（`src/lib/`）の残りのフィルター処理を追加または改善する。
- フィルター動作に関するテストを追加または更新する。
- ゲーム一覧ページにフィルター UI を追加または更新する。

さらに、コードベースにマージする前にテストを実行し、すべて成功させる必要があります。Copilot エージェントモードでこれらのタスクを実行できます。機能を追加しましょう。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択して指示ファイルを選びます。

   ![UI 指示ファイルの選択例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェントドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルとして **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログの関連 Issue の要件に基づいて機能を実装するよう、次のプロンプトで Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、対象機能に関連するファイルを特定する様子を確認します。データ層のヘルパー、UI、テストが見つかります。その後、ファイルを変更してテストを実行します。

   ![Copilot がプロジェクトファイルを調査する様子を示すスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot は、プロジェクトの調査、ファイルの変更、テストの実行などを行います。タスクとコードベースの複雑さによっては数分かかる場合があります。その間、コードエディターに **Keep** および **Undo** ボタンが表示される場合があります。Copilot が完了すると、すべての変更について **Keep** または **Undo** を選択できるため、作業中に選択する必要はありません。

7. Copilot の指示に従い、**Continue** を選択してテストを実行します。

   ![テストの実行を確認するダイアログを示すスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理中に一時停止したり、テストが失敗したりする場合があります。それで問題ありません。Copilot はコード生成とテストを繰り返し、タスクを完了してエラーがなくなるまで作業します。

   ![Copilot エージェントモードの完了した Chat セッションを示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot またはほかの AI ツールが生成したコードは、必ずレビューすることが重要です。

10. 実行中の Web サイトをブラウザーで開きます。新しい機能を確認しましょう。
11. 動作とコードを確認できたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

お疲れさまです。この演習では、GitHub Copilot エージェントモードを使って Tailspin Toys の Web サイトに新機能を追加しました。次のことを学びました。

- GitHub Copilot エージェントモードが UI とデータ層全体にわたる新機能を実装する方法。
- Copilot エージェントモードがプロジェクトを調査し、関連ファイルを特定して連携した変更を行う方法。
- コードベースにマージする前に、Copilot エージェントモードが生成した変更とテストを確認する方法。

ここで [Playwright MCP サーバーで機能をテスト][next-lesson]し、プルリクエストを作成しましょう。

### ボーナス演習 - ページングを実装する

ゲームの数が増えるにつれて、ページングを有効にする必要があります。この演習で学んだスキルを使い、Copilot にプロンプトを送信してページングを実装させましょう。コード作成時の考慮事項は次のとおりです。

- 既存の指示ファイルを使用するなど、既存のベストプラクティスに従います。
- ユーザーにページサイズを選択させるか、ハードコードするかなど、ページングの実装方法を検討します。
- プロンプトに必要なガイダンスを含め、Copilot が希望どおりに実装できるようにします。
- GitHub Copilot と反復して変更やコンテキストを提供する必要があります。これは Copilot と作業する際の通常の流れです。

## リソース

- [Copilot の Ask、Edit、Agent モード: 概要と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
