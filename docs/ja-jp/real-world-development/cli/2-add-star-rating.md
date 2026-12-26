---
title: "レッスン2 - 星評価を追加する：手軽な成功体験"
description: "Copilot CLIを使用してゲームカードを小規模に変更し、転送されたブラウザーで確認して、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLIをインストールして会話を試したので、次はプロジェクトに最初の変更を加えます。変更は小さくします。ゲームのデータにはすでに星評価がありますが、ホームページのゲームカードにはまだ表示されていません。エージェントに表示を依頼し、変更をレビューし、最初のプルリクエストとしてマージします。

このレッスンでは、次のことを行います。

- 機能ブランチでCopilotに集中した会話を開始します。
- エージェントにプロジェクトへの小規模な変更を依頼します。
- `/diff`で変更をレビューします。
- アプリを起動し、転送されたブラウザーで変更を確認します。
- 最初のプルリクエストを作成してマージします。

## シナリオ

Tailspin Toysの各ゲームには星評価を設定でき、ゲーム詳細ページにはすでに表示されています。一方、ホームページのゲームカードには、タイトル、カテゴリ、発行元、説明しか表示されていません。ウォームアップとして、エージェントに各カードへ既存の評価を表示させます。これは、小規模で自己完結した変更であり、最初のセッションに適しています。

## 会話の構成

**会話**は、Copilot CLIでタスクを進める場です。Copilot appとは異なり、通常のCLI会話では専用のworktreeを作成せず、ターミナルで現在チェックアウトされているリポジトリとGitブランチを使用します。保存した会話により、ファイルとブランチがディスク上の通常のGit状態として残るため、後から同じ検討を再開できます。

会話には主に3つの要素があります。プロンプトとエージェントの応答、エージェントがプロジェクトを調査・編集する際のツール操作、`/diff`で確認できる変更です。

## 会話を開始して変更を依頼する

新しい会話を開始し、機能を実装します。

1. Codespaceに戻ります。
2. ターミナルが以前のまま開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または<kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押します。
3. Copilotが起動していない場合は、次のコマンドを使用します。

   ```bash
   copilot --yolo
   ```

4. スラッシュコマンド `/new` を使用し、<kbd>Enter</kbd>を押して新しいセッションを開始します。
5. 次のプロンプトを使用して変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilotはプロジェクトを調査し、ゲーム詳細の表示に使用されるファイルを特定し、必要なコードを作成します。これで、Copilot CLIを使用して新しい機能を追加できました。

## 差分を確認する

AI生成の変更は、規模が小さくてもマージ前に必ずレビューしてください。ここでCopilot CLIから変更内容を確認します。

1. `/diff`を入力し、変更されたファイルをすべて確認します。
2. 評価がある場合はゲームカードに数値が表示され、`starRating`が`null`の場合は`No rating yet`が表示されることを確認します。
3. テストが両方の状態をカバーしていることを確認します。
4. Copilotが実行したチェックの結果を確認し、失敗があれば修正を依頼します。
5. 確認が完了したら、<kbd>Esc</kbd>を押して差分画面を終了します。

> [!NOTE]
> すべての生成AIツールと同様にCopilotは確率的であり決定論的ではないため、実際のコードは異なる場合があります。一つの実装を期待するのではなく、動作を確認してください。

## 変更を確認する

コードを読むだけで動作すると決めつけるべきではありません。CopilotにWebサイトの起動を依頼し、Codespacesが転送したブラウザーで更新されたユーザーインターフェイス（UI）を確認します。

1. Copilotにアプリの起動を依頼します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespacesからポート`4321`が利用可能になったという通知が表示されたら、**Open in Browser**を選択します。
3. ゲームカードに評価が5段階で表示されることを確認します。
4. Copilotに戻り、起動したサーバーの停止を依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初のプルリクエストを作成してマージする

機能を作成できました。次に新しいコードをプロジェクトへマージするためのプルリクエスト（PR）を作成します。

1. デフォルトエージェントに変更のコミットを依頼します。

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. `/pr create`を入力します。Copilot CLIはPR作成時に既存のコミットをプッシュし、PR URLを表示します。
3. <kbd>Command</kbd>（Mac）または<kbd>Ctrl</kbd>（Windows/Linux）を押しながら、Copilot CLIが表示したURLを選択してPRを開きます。
4. 変更されたファイルとチェックを確認します。
5. 準備ができたら、**Merge pull request**を選択し、マージを確認します。
6. Codespaceに戻り、`/exit`でCopilot CLIを終了します。
7. ローカルの`main`を更新します。

   ```bash
   git checkout main
   git pull
   ```

## まとめと次のステップ

お疲れさまです。GitHub Copilot CLIを使用して最初の変更を作成しました。具体的には、次を行いました。

- 機能ブランチでCopilotに集中した会話を開始しました。
- エージェントにゲームカードへの小規模な変更を依頼しました。
- `/diff`で変更をレビューしました。
- アプリを起動し、転送されたブラウザーで星評価を確認しました。
- 最初のプルリクエストを作成してマージしました。

次に、[フィルターIssueから開始し、PlanモードとAutopilotモードを使用][next-lesson]して、より大きな機能を作成します。

## リソース

- [GitHub Copilot CLIについて][about-copilot-cli]
- [Copilot CLIコマンドリファレンス][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
