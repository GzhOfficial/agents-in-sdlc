---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使用すると、開発ワークフロー内の特定のタスクや領域に合わせた専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルでエージェントを定義することで、特定の作業をより効果的に実行するための指示、ベストプラクティス、コーディングパターン、ドメイン固有の知識を Copilot に提供できます。チームの専門知識を再利用可能なエージェントとして定義できます。たとえば、[WCAG][wcag]準拠を強制するアクセシビリティエージェント、安全なコーディングプラクティスに従うセキュリティエージェント、一貫したテストパターンを維持するテストエージェントがあります。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダーまたはグローバルな `~/.copilot/agents` ディレクトリにある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を持つ YAML フロントマターを記述し、その後にエージェントの動作、専門知識、指示を定義する Markdown プロンプトを記述します。

### カスタムエージェントとエージェントスキルの違い

カスタムエージェントと[エージェントスキル][agent-skills-concept]には論理的な重複があります。どちらも主に Markdown ファイルで定義され、AI に操作方法を指示します。分け方としては、**カスタムエージェント**が作業者、**スキル**がツールです。

カスタムエージェントには独自のコンテキストウィンドウがあり、作業の一環としてスキルやほかのエージェントをオーケストレーションするために構築されています。このラボでは、アクセシビリティカスタムエージェントがアクセシビリティガイドラインに照らしてサイトをレビューおよび更新します。その作業の一環として、プルリクエストワークフローのスキルやテストの実行と管理を行うスキルを呼び出す場合があります。

> [!NOTE]
> カスタムエージェントを作成する方法は一つではありません。AI のほかの用途と同様に、テストと反復を通して環境やシナリオに合う方法を見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

カスタムエージェントでは次のことを確認します。

- カスタムエージェントの定義方法。
- カスタムエージェントにタスクを割り当てる方法。

## シナリオ

Tailspin Toys は、視覚的な能力や設定にかかわらず、すべてのユーザーがクラウドファンディングプラットフォームを利用できるようにすることを目指しています。最近のユーザーからのフィードバックでは、テキストと背景色のコントラストが十分でないため、現在のダークテーマを読みにくいと感じるユーザーがいることが示されました。このアクセシビリティ上の懸念に対応するため、デザインチームはユーザーがオン・オフを切り替えられるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要な要素なので、できるだけ迅速に実装できるようにしたいと考えています。カスタムエージェントを使用して機能を生成します。

## アクセシビリティカスタムエージェントをレビューする

アクセシビリティ用のカスタムエージェントはすでに作成されています。その内容を確認し、Copilot にどのようにガイドするか理解しましょう。

Codespace に戻り、アクセシビリティカスタムエージェントのファイルを確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML フロントマターに注目します。

> [!CAUTION]
> カスタムエージェントには、`name` と `description` を含むフロントマターが必須です。

3. 続いて、次の項目を確認します。
   - アクセシブルな Web サイトのコードを生成する際の中核となる責務。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴と間違いの一覧。

## Issue を作成して割り当てる

Mission control は、環境内のすべてのエージェントで作業するための中心的な場所です。タスクを Copilot cloud agent に割り当てたり、タスクを監視したり、作業をリダイレクトして追加のガイダンスを提供したりできます。それでは、ハイコントラストモードを作成するタスクを割り当てましょう。

1. リポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択して新しい Issue を作成します。
5. **Title** を `Add high contrast mode to website` に設定します。
6. **Description** を次のように設定します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当てダイアログを開きます。
9. カスタムエージェントの一覧から **Accessibility agent** を選択します。

    ![カスタムエージェントとアクセシビリティエージェントを強調した cloud agent の割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドでタスクの作業を開始します。

## まとめと次のステップ

この演習では、特定のタスクや領域に合わせた専門 AI アシスタントである GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントを使用すると、チームの専門知識と規約を再利用可能なエージェントとして定義し、特定の作業をより効果的に実行するよう Copilot をガイドできます。

次の概念を確認しました。

- カスタムエージェントの定義方法。
- カスタムエージェントにタスクを割り当てる方法。

Copilot がハイコントラストモードの実装を進めている間、Mission control から[エージェントセッションの監視と誘導][next-lesson]に進みます。

## リソース

- [カスタムエージェントについて][custom-agents]
- [組織でカスタムエージェントを使用する準備][org-custom-agents]
- [Enterprise でカスタムエージェントを使用する準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
