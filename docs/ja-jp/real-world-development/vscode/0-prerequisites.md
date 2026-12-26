---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の演習を始める前に、必要な準備をすべて整える必要があります。Tailspin Toys リポジトリのコピーを作成し、作業に使用する[codespace][codespaces]を起動して、エディターで GitHub Copilot Chat が動作していることを確認します。

## ラボリポジトリをセットアップする

作成するコード用リポジトリのコピーを作成するには、[テンプレート][template-repository]からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれ、演習を進める際に使用します。

1. 新しいブラウザーウィンドウで、[Tailspin Toys テンプレート][tailspin-template]を開きます。
2. ラボリポジトリページの **Use this template** ボタンを選択し、自分用のリポジトリコピーを作成します。続いて **Create a new repository** を選択します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの一環としてワークショップを受講している場合は、メンターから提供された手順に従ってください。それ以外の場合は、GitHub Copilot にアクセスできる組織に新しいリポジトリを作成できます。

    ![リポジトリテンプレートの設定を入力する](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリパス（**organization-or-user-name/repository-name**）をメモしてください。ラボ内で後から参照します。

> [!NOTE]
> **バックログの準備が完了しています**
>
> テンプレートからリポジトリを作成すると、GitHub Issue のバックログが自動的に作成されます。ワークショップ全体を通してこの Issue を使用するため、自分で新しく作成する必要はありません。

## Codespace を作成する

次に、codespace を使用してラボの演習を完了します。

[GitHub Codespaces][codespaces]は、ブラウザーから直接コードの作成、実行、デバッグを行えるクラウドベースの開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする、完全な機能を備えた IDE を利用できます。

1. 新しく作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択する](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、 **+** ボタンを選択して新しい Codespace を作成します。

    ![新しい Codespace を作成する](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかります。ただし、すべてのサービスを手動でインストールする場合と比べると、はるかに迅速です。この間、次に取り上げる GitHub Copilot のほかの機能を確認しておくこともできます。

> [!CAUTION]
> 今後の演習でこの Codespace を使用します。現在はブラウザーのタブで開いたままにしておいてください。

> [!NOTE]
> このワークショップは、Codespace またはローカルの[dev container][dev-containers]内で実行できるように構築されています。どちらでも、スムーズに進めるために必要な前提条件がインストールされた環境が提供されます。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、プロンプトが表示されたら **Reopen in Container** を選択してください。VS Code は Codespace と同じ dev container を構築します。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## GitHub Copilot Chat とエージェントモードを使用する

GitHub Copilot Chat のエージェントモードを利用するには、IDE に GitHub Copilot Chat 拡張機能がインストールされている必要があります。GitHub Codespace を使用している場合は、通常すでにインストールされています。

> [!TIP]
> GitHub Copilot Chat 拡張機能がインストールされていない場合は、[Visual Studio Code Marketplace][copilot-chat-extension]からインストールできます。または、Visual Studio Code の拡張機能ビューを開き、**GitHub Copilot Chat** を検索して **Install** を選択します。

拡張機能をインストールしたら、GitHub アカウントで認証し、有効化する必要があります。

1. Codespace に戻ります。
2. エディターの右側に Copilot Chat が表示されていない場合は、Codespace の上部にある **Copilot Chat** アイコンを選択します。
3. Copilot Chat ウィンドウに "Hello world" のようなメッセージを入力し、Enter キーを押します。これで Copilot Chat が有効になります。
4. 認証していない場合は、GitHub アカウントへのサインインを求められます。手順に従って認証します。

    ![Copilot Chat 認証プロンプトの例](../../../_images/ex1-copilot-authentication.png)

5. 認証後、Copilot Chat ウィンドウが表示されます。

## まとめ

お疲れさまです。ラボリポジトリのコピーを作成し、コードの作成時に使用する Codespace の作成も開始しました。

## 次のステップ

Copilot の活用を始めましょう。[演習 1 - カスタム指示][next-lesson]に進み、プロジェクトの規約を Copilot に教えます。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使ってみる][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
