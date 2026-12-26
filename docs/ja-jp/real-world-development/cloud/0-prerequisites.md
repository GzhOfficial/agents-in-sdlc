---
title: "演習0：前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agentの演習を始める前に、必要な準備をすべて整えておく必要があります。Tailspin Toysリポジトリのコピーを作成し、指示ファイルの編集やcloud agentが生成する作業内容の確認に使用できる[codespace][codespaces]を起動します。

## ラボリポジトリをセットアップする

作成するコード用リポジトリのコピーを作成するには、[テンプレート][template-repository]からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれ、演習を進める際に使用します。

1. 新しいブラウザーウィンドウで、[Tailspin Toysテンプレート][tailspin-template]を開きます。
2. ラボリポジトリページで **Use this template** ボタンを選択し、自分用のリポジトリコピーを作成します。続いて **Create a new repository** を選択します。

    ![Use this templateボタン](../../../_images/ex0-use-template.png)

3. GitHubまたはMicrosoftが主催するイベントの一環としてワークショップを受講している場合は、メンターから提供された手順に従ってください。それ以外の場合は、GitHub Copilotにアクセスできる組織に新しいリポジトリを作成できます。

    ![リポジトリテンプレートの設定を入力する](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリパス（**organization-or-user-name/repository-name**）をメモしてください。ラボ内で後から参照します。
## Codespaceを作成する

次に、codespaceを使用してラボの演習を完了します。

[GitHub Codespaces][codespaces]は、ブラウザーから直接コードの作成、実行、デバッグを行えるクラウドベースの開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする、完全な機能を備えたIDEを利用できます。

1. 新しく作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。

    ![Codeボタンを選択する](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、 **+** ボタンを選択して新しいCodespaceを作成します。

    ![新しいcodespaceを作成する](../../../_images/ex0-create-codespace.png)

Codespaceの作成には数分かかりますが、すべてのサービスを手動でインストールする場合と比べると、はるかに迅速です。この間、次に取り上げるGitHub Copilotのほかの機能を確認しておくこともできます。

> [!CAUTION]
> 今後の演習でこのcodespaceを使用します。現在はブラウザーのタブで開いたままにしておいてください。

> [!NOTE]
> このワークショップは、codespaceまたはローカルの[dev container][dev-containers]内で実行されるように構築されています。どちらも、スムーズに進めるために必要な前提条件がすべてインストールされた環境を提供します。ローカルで実行する場合は、クローンしたリポジトリをVS Codeで開き、プロンプトが表示されたら **Reopen in Container** を選択してください。VS Codeは、codespaceと同じdev containerを構築します。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
## まとめ

お疲れさまです。ラボリポジトリのコピーを作成しました。また、Copilot cloud agentと協力する際に使用するcodespaceの作成プロセスを開始しました。

## 次のステップ

cloud agentが従うカスタム指示を追加しましょう。[演習1 - カスタム指示][next-lesson]に進んでください。

## リソース

- [GitHub Codespacesの概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespacesを使ってみる][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
