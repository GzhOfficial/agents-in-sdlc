---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使用すると、開発ワークフロー内の特定のタスクや領域に合わせた専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルでエージェントを定義することで、特定の作業をより効果的に実行するための指示、ベストプラクティス、コーディングパターン、ドメイン固有の知識を Copilot に提供できます。チームの専門知識を再利用可能なエージェントとして定義できます。[WCAG][wcag]準拠を強制するアクセシビリティエージェント、安全なコーディングプラクティスに従うセキュリティエージェント、一貫したテストパターンを維持するテストエージェントがあります。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダーまたはグローバルな `~/.copilot/agents` ディレクトリにある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を持つ YAML フロントマターを記述し、その後にエージェントの動作、専門知識、指示を定義する Markdown プロンプトを記述します。

### カスタムエージェントとエージェントスキルの違い

カスタムエージェントと[エージェントスキル][agent-skills-concept]には論理的な重複があります。どちらも主に Markdown ファイルで定義され、AI に操作方法を指示します。分け方としては、**カスタムエージェント**が作業者、**スキル**がツールです。

カスタムエージェントには独自のコンテキストウィンドウがあり、作業の一環としてスキルやほかのエージェントをオーケストレーションするために構築されています。このラボでは、アクセシビリティカスタムエージェントがアクセシビリティガイドラインに照らしてサイトをレビューおよび更新します。その作業の一環として、プルリクエストワークフローのスキルやテストの実行と管理を行うスキルを呼び出す場合があります。

> [!NOTE]
> カスタムエージェントを作成する方法は一つではありません。AI のほかの用途と同様に、テストと反復を通して環境やシナリオに合う方法を見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚的な能力や設定にかかわらず、すべてのユーザーがクラウドファンディングプラットフォームを利用できるようにすることを目指しています。最近のユーザーからのフィードバックでは、テキストと背景色のコントラストが十分でないため、現在のダークテーマを読みにくいと感じるユーザーがいることが示されました。このアクセシビリティ上の懸念に対応するため、デザインチームはユーザーがオン・オフを切り替えられるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要な要素なので、できるだけ迅速に実装できるようにしたいと考えています。カスタムエージェントを使用して機能を生成します。

この演習では、次のことを行います。

- 既存のアクセシビリティカスタムエージェントを確認します。
- Copilot Chat でアクセシビリティエージェントを使用してハイコントラストモードを実装します。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントはすでに作成されています。その内容を確認し、Copilot にどのようにガイドするか理解しましょう。

Codespace に戻り、ターミナルを開いて、アクセシビリティ作業用に `main` から新しいブランチに切り替えます（演習 3 のフィルター PR は別にしておきます）。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML フロントマターに注目します。

> [!CAUTION]
> カスタムエージェントには、`name` と `description` を含むフロントマターが必須です。

3. 続いて、次の項目を確認します。
   - アクセシブルな Web サイトのコードを生成する際の中核となる責務。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴と間違いの一覧。

## Copilot Chat でカスタムエージェントを使用する

VS Code は、`.github/agents` に定義されたすべてのカスタムエージェントを Copilot Chat ビュー下部のエージェントドロップダウンに表示します。カスタムエージェントを選択すると、そのエージェントの指示とツールにスコープを合わせたチャットセッションを開始できます。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なるため、該当する手順で案内します。

1. まだ選択されていない場合は、Chat ビューのエージェントドロップダウンから **Agent** を選択します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. チャットビュー下部のエージェントドロップダウンを選択します（アクティブなエージェント、デフォルトでは **default** が表示されています）。
3. 利用可能なエージェントの一覧から **Accessibility agent** を選択します。
4. アクセシビリティエージェントに次のプロンプトを送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat が作業を開始します。コードベースを調査し、変更を提案して、プロジェクトファイルに編集を適用します。各編集はファイルパスと、確認できる差分とともにチャット内にインライン表示されます。
6. 編集が適用されると、**Files changed** インジケーターが更新され、このセッションでエージェントが変更した作業セットを確認できます。

> [!NOTE]
> この処理には数分かかる場合があります。Copilot はリポジトリに実際の変更を加えます。作業中に、Astro コンポーネント、CSS、関連テストなどの既存ファイルを編集します。

次の演習で、この進行中の作業を確認して誘導します。

## まとめと次のステップ

このレッスンでは、特定のタスクや領域に合わせた専門 AI アシスタントである GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントを使用すると、チームの専門知識と規約を再利用可能なエージェントとして定義し、特定の作業をより効果的に実行するよう Copilot をガイドできます。

次の概念を確認しました。

- カスタムエージェントの定義方法。
- Copilot Chat エージェントモードでカスタムエージェントを使用する方法。

次は、[エージェントの作業を監視して誘導][next-lesson]します。変更が発生するたびに確認し、同じセッションにライトモード切り替えを追加します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDE でカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの設定][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
