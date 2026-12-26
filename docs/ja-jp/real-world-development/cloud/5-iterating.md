---
title: "演習 5: GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、GitHub Copilot を使って、ユーザー体験の改善と機能追加に関する複数のタスクに取り組んできました。コードへのドキュメントの追加、デザインチーム向けの関連ゲーム機能の構築、ハイコントラストモードとライトモードの切り替えを含むアクセシビリティ機能の実装を依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックして作業を改善しましょう。

### シナリオ

生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードは常にレビューし、通常の DevOps プロセスを適用します。そのため、チームのほかのメンバーにレビューを依頼する前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能を作成する GitHub Copilot の提案を確認しましょう。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は監督なしで非同期にタスクを実行するため、安全性を確保するためのセキュリティ制約が設けられています。これには次の項目が含まれます。

- Copilot にリポジトリへの読み取り権限が与えられ、書き込み権限はコードを配置するブランチにのみ与えられます。
- Cloud agent は GitHub Actions 内で実行され、作業用の一時的な環境が別途作成されます。
- GitHub Actions ワークフローは、人間の承認がないと実行できません。
- [外部リソースへのアクセスはデフォルトで制限されます][agent-firewall]。MCP サーバーも含まれます。

## 生成されたドキュメントをレビューする

まず、GitHub Copilot cloud agent が生成した最初のプルリクエスト（PR）である、コードへのドキュメント追加を確認しましょう。このタスクでは、GitHub.com の標準的な PR インターフェイスを使用します。

> [!NOTE]
> PR を確認すると、GitHub Copilot がファイアウォールによってブロックされたという警告が表示される場合があります。これは**想定された動作**です。Copilot はデフォルトでは外部リソースへのアクセスが制限されており、外部 MCP サーバーへの呼び出しも含まれます。必要に応じて、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択してプルリクエスト一覧を開きます。
3. **Add missing documentation** などのタイトルが付いたプルリクエストを開きます。

> [!NOTE]
> Copilot がまだタスクを処理中の場合、プルリクエストには **[WIP]** フラグが付いています。その場合は、Copilot が作業を完了するまで待ちます。数分かかることがあります。休憩するか、これまでに学んだことを振り返ってください。

4. プルリクエストの準備ができたら、**Files changed** タブを選択して変更を確認します。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく作成された TSDoc ドキュメントコメントなどを含む、更新されたコードを確認します。正確な変更はタスクによって異なります。

    変更を確認する際は、TSDoc ドキュメントコメント、TypeScript の規約、コメントヘッダーに注目します。これらは演習 2 の冒頭で確認したカスタム指示ファイルに由来します。

6. 更新内容を確認して問題がなければ、**Conversation** タブに戻って下にスクロールします。
7. 一部のワークフローが承認待ちになっているインジケーターが表示されます。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. プルリクエストの Checks セクションでワークフローがキューに追加されます。問題がなければ、単一の Astro アプリに関するプロジェクトチェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

PR で Copilot と作業することは、一方向のやり取りではありません。チームのほかのメンバーと同じように、PR 内やコードのインラインコメントで Copilot にタグ付けできます。Copilot はコメントを検出し、新しいセッションを開始して対応します。結果は非決定的なので、依頼内容を一律に指定することはできません。Copilot に更新を依頼する例は次のとおりです。

- 各コードファイルの先頭に、役割を簡潔に説明するコメントヘッダーを追加する。
- TypeScript ファイルと Astro ファイルに TSDoc ドキュメントコメントを追加する。
- Astro アプリの構造を説明する README を作成する。

1. 生成されたドキュメントに変更を依頼するコメントを追加し、ほかのユーザーと同じように **@copilot** をタグ付けします。上記の案を使用するか、コードベースで実現したいドキュメントに関するほかの提案を使用してください。
2. **View Session** を選択して、Copilot の作業を確認します。Copilot が更新を行うため新しいセッションを開始します。
3. **Back to pull request** を選択して、プルリクエストに戻ります。

    ![プルリクエストに戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、プルリクエストに新しいコミットが追加されます。
5. **Files changed** タブを選択して変更を確認します。

満足するまで反復して構いません。満足できたら、PR をドラフトから Ready for review に変更し、main ブランチにマージします。

![PR をレビュー準備完了に変更する](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue を解決するために Copilot が生成した PR を確認しましょう。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルが付いた PR を選択します。
4. **Files changed** タブを選択して、生成されたコードを確認します。
5. 更新内容を確認して問題がなければ、**Conversation** タブに戻って下にスクロールします。
6. 一部のワークフローが承認待ちになっているインジケーターが表示されます。
7. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

8. プルリクエストの Checks セクションでワークフローがキューに追加されます。問題がなければ、単一の Astro アプリに関するプロジェクトチェックが成功します。完了まで数分かかる場合があります。
9. **省略可能:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動テストできます。Codespace に移動し、ターミナルを開いて次のコマンドを実行します（`<branch-name>` は Copilot が作成したブランチ名、例: **copilot/fix-8** に置き換えてください）。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot は関連ゲーム機能を実装しました。前回と同様に、Copilot cloud agent と反復的に作業して更新を依頼できます。たとえば、表示する関連ゲームの件数を調整したり、カスタム指示の更新前に割り当てた Issue に合わせてコメントヘッダーと TSDoc ドキュメントコメントを追加したりできます。前回と同様に、**Conversation** タブに新しいコメントを追加して依頼すると、Copilot が新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、カスタムアクセシビリティエージェントで実装されたアクセシビリティ機能を確認します。この PR に、演習 3 で割り当てたハイコントラストモードと、演習 4 の Mission control で依頼したライトモードの両方が含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot がまだタスクを処理中の場合、プルリクエストには **[WIP]** フラグが付いています。その場合は、Copilot が作業を完了するまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選択して、生成されたコードを確認します。
5. 実装を確認し、特に次の点に注目します。
   - モードを切り替えるトグル UI コンポーネント。
   - ユーザー設定を永続化する local storage の使用。
   - ハイコントラストモードとライトモードの CSS またはスタイル変更。
   - アクセシビリティ属性（ARIA ラベル、キーボードナビゲーションなど）。
   - モード切り替えを管理する JavaScript/TypeScript コード。

6. 更新内容を確認して問題がなければ、**Conversation** タブに戻って下にスクロールします。
7. 一部のワークフローが承認待ちになっているインジケーターが表示されます。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. プルリクエストの Checks セクションでワークフローがキューに追加されます。問題がなければ、単一の Astro アプリに関するプロジェクトチェックが成功します。完了まで数分かかる場合があります。
10. **省略可能:** Codespace でこのブランチに切り替えて、アクセシビリティ機能を手動テストできます。Codespace に移動し、ターミナルを開いて次のコマンドを実行します（`<branch-name>` は Copilot が作成したブランチ名に置き換えてください）。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    次にアプリケーションを起動し、ブラウザーでハイコントラストモードとライトモードの切り替えをテストして、期待どおりに動作し、ページ再読み込み後も設定が保持されることを確認します。

カスタムアクセシビリティエージェントが、アクセシビリティのベストプラクティスに従ってこれらの機能を実装するよう Copilot をガイドしたことに注目してください。アクセシビリティ上の懸念や改善点がある場合は、前の PR と同様にコメントで **@copilot** をタグ付けして更新を依頼できます。

## 任意演習 — 引き続き委任する

Cloud agent は、実際のバックログ項目を引き継げる場合に最も効果的です。リポジトリで追加の Issue を作成し、Copilot に割り当てて作業を任せましょう。次のようなアイデアがあります。

- ゲーム詳細ページに支援希望者向けのフォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。これらのレッスンで次のことを行いました。

- **このリポジトリに含まれるカスタム指示ファイルを確認**し、後から cloud agent の出力に与えた影響を確認しました。
- **Issue を Copilot cloud agent に割り当て**、環境のセットアップ、計画、非同期実行を確認しました。
- アクセシビリティ用の**カスタムエージェントを作成して使用**し、ハイコントラストモードとライトモードの切り替えを追加しました。
- **Copilot エージェントページを Mission control として使用**し、アクセシビリティセッションを監視および作業中に誘導しました。
- **cloud agent のプルリクエストをレビューして反復改善**し、`@copilot` をタグ付けして変更を依頼し、ワークフローを承認しました。

## 確認と次のステップ

Cloud agent ハーネスを完了しました。さらに学習を続ける場合は、ほかのハーネスでここで実践した内容を補完できます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat のエージェントモードと MCP 統合を確認します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan モードと Autopilot モード、エージェントスキル、カスタム QA エージェント、Playwright MCP、Agent Merge、任意の `/delegate` による cloud agent へのブリッジを使って、レビュー済みの変更をターミナルから 2 件提供します。

自分のリポジトリで次のアイデアを試してください。

- リファクタリングまたはテストカバレッジに関する Issue を cloud agent に割り当てます。
- 別の領域向けにカスタムエージェントを作成します。
- 別のスタック向けに `copilot-setup-steps.yml` をセットアップします。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent ファイアウォールの設定][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
