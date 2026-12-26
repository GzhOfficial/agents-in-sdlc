---
title: "レッスン 12 - GitHub Pagesでサイトをデプロイする"
description: "GitHub Copilotアプリを使用してPagesワークフローを設定し、プルリクエストをレビューして、公開中のSpace Quizを確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pagesを使用してデプロイすることで、Space Quizに公開ホームを用意します。Copilotはワークフローの準備とデプロイの案内を支援できますが、変更を確認し、サイトが公開されていることを確認する責任はあなたにあります。

このレッスンでは、次のことを行います。

- CopilotにGitHub Pagesのデプロイを設定するよう依頼します。
- マージ前にワークフローとプルリクエストを確認します。
- デプロイを追跡し、公開されたサイトを確認します。

## シナリオ

Space QuizはすでにGitHubリポジトリにありますが、利用者が試せる簡単な方法が必要です。単一ファイルのサイトをGitHub Pagesで公開すると、サーバーやランタイム依存関係を追加せずに、公開URLから利用できるようになります。

## Copilotにデプロイの準備を依頼する

> [!WARNING]
> プルリクエストの作成では、コードのコミットとプッシュが行われる場合があります。このプロンプトを送信する前に、承認設定と対象リポジトリを確認してください。**Approve all** を選択している場合、個別の確認プロンプトは表示されません。

`space-quiz` のCopilotアプリセッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプルリクエストを確認する

1. リポジトリにREADMEがまだない場合にのみ、READMEが追加されていることを確認します。
2. ビルドとデプロイの手順、トリガー、権限など、プルリクエストの変更を確認します。
3. ワークフローがマージされていないプルリクエストではなく、デフォルトブランチからデプロイすることを確認します。
4. 必要な修正を依頼し、更新された差分を確認します。マージを承認する前に、必要なプルリクエストチェックがすべて成功するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、エージェントにプルリクエストのマージ、リポジトリのPages設定の変更、サイトの公開を承認するものです。確認とレビューを完了し、リポジトリとプルリクエストを確認した後にだけ送信してください。承認設定によっては、確認プロンプトなしでこれらの操作が実行される場合があります。

`<PR_NUMBER>` を確認済みのプルリクエスト番号に置き換えて、この別のプロンプトを送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされたspace-quizのプルリクエスト、Build website、Upload artifact、Deploy to Pagesのステップを含む成功したGitHub ActionsのDeploy website実行、およびyourname.github.io/space-quiz/で公開中のSpace Quizを示す3段階の図。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actionsのデプロイ実行を追跡し、成功するまで確認します。
2. 報告されたURLを開き、Space Quizが読み込まれることを確認します。

エージェントがPagesを有効にできない場合やプルリクエストをマージできない場合は、エージェントが提示する具体的な手順に従います。デプロイが成功し、公開サイトが読み込まれるまで、タスクを完了したとはみなさないでください。

## まとめと次のステップ

Space Quizを公開サイトとして利用できるようになり、エージェントの報告だけに頼らずにデプロイを確認しました。[レッスン13: 確認と次のステップ][next-lesson]に進みます。

[next-lesson]: ../13-review/
