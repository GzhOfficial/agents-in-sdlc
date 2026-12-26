---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここまでの演習で、Copilot cloud agent に、ユーザー体験の改善と機能追加を目的とした 3 件のタスクを依頼しました。Cloud agent は非同期かつ自律的に動作するよう設計されていますが、これらのタスクを監視する機能も重要です。

GitHub.com の[エージェントページ][agents-page]など、Cloud agent に割り当てたタスクを管理するためのツールがあります。この Mission control では、オープンなプルリクエスト（PR）を持つすべてのエージェントタスクを確認できます。実行された操作を確認したり、進行中のセッションを誘導して作業をガイドしたりできます。

このレッスンでは、次のことを行います。

- エージェントページで cloud agent のタスクを監視します。
- 進行中のセッションに誘導して追加機能を依頼します。

## シナリオ

ハイコントラストモードを作成するようエージェントに依頼した後、ライトモードも追加するとよい時期だとチームが判断しました。サイトのスタイル更新と切り替え機能の追加をすでに進めているため、この機能も含めるのが自然です。エージェントの作業を誘導し、ハイコントラストに加えてライトモードも追加するようにします。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認しましょう。

1. [Copilot エージェントページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインの両方でタスク一覧を確認します。Copilot に割り当てたタスクが表示されます。たとえば、次のものがあります。
    - コードベースのドキュメントを更新する。
    - ゲームを変更する API を生成する。
    - Web サイトにハイコントラストモードを追加する。
3. 実行中のタスクを 1 件選択します。Copilot が実行したタスクを確認します。次のような項目があります。
    - リポジトリからコードをチェックアウトする。
    - Copilot の作業環境を作成する。
    - MCP サーバーをセットアップする。
    - 割り当てられたタスクを完了するためのさまざまな手順を実行する。

> [!NOTE]
> 表示される正確な手順は、Copilot の作業状態や使用したアプローチによって異なります。

4. 右側に表示されるプルリクエスト（PR）ペインにも注目します。追加の監視として、PR と変更されたファイルを確認できます。

## cloud agent を誘導する

アクティブなタスクを確認できたので、ハイコントラストモードの作業中にライトモード切り替えも含めるよう Copilot に依頼しましょう。

1. ハイコントラストモードの追加に関するセッションを選択します。タイトルは Copilot が使用した名前や現在の作業状態によって異なります。

    ![Mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業を開始したことを示すまで数分間セッションを確認します。次のようなメッセージが表示されたら開始しています。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![エージェントページの cloud agent タスクと、誘導ダイアログを強調したスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> キーを押してプロンプトを送信します。
5. Copilot がプロンプトを受け入れ、作業フローに反映する様子を確認します。

## Copilot に作業を任せる

前回と同様に、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行中だったステップが完了した後、新しいリクエストを作業フローに組み込みます。

前回と同様に、完了まで数分かかるため、ここで一時停止してこれまでに学んだことや確認したことを振り返る良い機会です。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視および誘導する中心的なハブである Copilot エージェントページを確認しました。この Mission control を使うと、アクティブなタスクと完了したタスクをすべて追跡し、実行中の作業をレビューし、進行中のタスクをリダイレクトしてスコープを調整したり追加のガイダンスを提供したりできます。

次の概念を確認しました。

- Mission control とエージェントページを使って cloud agent のタスクを監視します。
- 進行中のセッションをリダイレクトし、追加機能を依頼します。

アクセシビリティ機能の作業を Copilot が完了したら、Copilot が作成したプルリクエストの[反復改善][next-lesson]に進みます。

## リソース

- [Copilot エージェントページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
