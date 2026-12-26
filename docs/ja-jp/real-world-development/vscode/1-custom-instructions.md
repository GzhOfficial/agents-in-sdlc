---
title: "演習 1 - カスタム指示（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を活用する際は、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを利用できるようにする必要があります。特定のコンテキストを Copilot と共有する方法はいくつかあり、その中心となるのが、コード生成に関するガイダンスを提供する[指示ファイル][instruction-files]です。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパススコープの指示ファイルを通して、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント規約が Copilot にどのように渡されるかを確認します。
- 現在の指示を使用してフィルター用の最初のデータスライス（publishers ヘルパー）を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい規約を追加します。
- 同じプロンプトを再実行し、生成されたコードが新しい規約を採用する様子を確認します。
- 指示の更新とフィルター用スライスを `main` にコミットし、次の演習で Copilot が更新されたガイダンスを使用できるようにします。

> [!CAUTION]
> 生成されたコードは、設定した規約の一部と一致しない場合があります。Copilot は確定的ではありません。この演習の目的は、指示を更新した後に動作がどのように変化する傾向があるかを確認することであり、出力を文字単位で一致させることではありません。

## 指示ファイル

### シナリオ

優れた開発チームであれば、開発プラクティスに関するガイドラインと要件を定めています。Tailspin Toys のガイドラインには、次の項目が含まれます。

- データ層には常に単体テストが必要である。
- UI はダークモードでモダンな外観にする。
- TSDoc ドキュメントコメントの形式でコードにドキュメントを追加する。
- 各ファイルの先頭に、そのファイルの役割を説明するコメントブロックを追加する。

指示ファイルを使用することで、Copilot がこれらのプラクティスに沿った作業を行うために必要な情報を確実に渡せます。

### カスタム指示

カスタム指示を使用すると、Copilot にコンテキストや設定を提供し、コーディングスタイルや要件をより正確に理解させることができます。これは、より適切な提案やコードスニペットを得るために Copilot を誘導する強力な機能です。推奨するコーディング規約、ライブラリ、コード内で使用するコメントの種類などを指定できます。リポジトリ全体の指示を作成したり、タスクレベルのコンテキストとして特定のファイルタイプ向けの指示を作成したりできます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべて**のリクエストで Copilot に送信される単一の指示ファイルです。このファイルには、構築対象の概要、使用している技術スタック、ベストプラクティス、その他の全体的なガイダンスなど、ほとんどのチャットや CLI リクエストに関係するプロジェクトレベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルタイプ向けに作成できます。たとえば TypeScript や Astro などの特定の言語、UI コンポーネントの作成、新しい単体テストのセットに関するガイドラインを提供できます。

> [!NOTE]
> IDE で作業する場合、指示ファイルはコード補完や次の編集候補ではなく、Copilot Chat のコード生成にのみ使用されます。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの指示と、`applyTo` フロントマターを持つ `*.instructions.md` ファイルの両方を使用します。
>
> また、Copilot は AGENTS.md や CLAUDE.md ファイルを含む、[ほかの規格を使用した指示ファイル][custom-instructions-support]にも対応しています。

### 指示ファイル管理のベストプラクティス

指示ファイルの作成について詳しく説明することは、このワークショップの範囲を超えています。ただし、サンプルプロジェクトに含まれる例は、代表的なアプローチを示しています。概要としては、次のようにします。

- `copilot-instructions.md` の指示は、構築対象の説明、プロジェクトの構造、全体的なコーディング規約など、プロジェクトレベルのガイダンスに絞ります。
- `*.instructions.md` を使用して、ファイルタイプ（単体テスト、Astro コンポーネント、データ層）や特定のタスクに関する具体的な指示を提供します。
- 自然言語を使用し、ガイダンスを明確にします。コードがどのような場合に適切か、適切でないかの例を示します。

指示ファイルを作成する方法は AI を使用する方法と同様に一つではありません。プロジェクトに最適な方法は、実験を通して見つけます。

> [!TIP]
> GitHub Copilot を使用するすべてのプロジェクトには、充実した指示ファイルのセットを用意することをおすすめします。このプロジェクトの指示ファイルを確認すると、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、多数のタスクに対応するファイルがあることがわかります。
>
> Copilot を使って指示ファイルを生成することもできます。各操作面で方法は異なります（たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init` など）。関連する演習では、その操作面に応じた手順を案内します。
>
> テンプレートや開始点を探している場合は、指示ファイル、カスタムエージェント、その他のリソースが揃った [awesome-copilot][awesome-copilot]を参照してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれる指示ファイルを確認しましょう。中心となる `copilot-instructions.md` が 1 ファイルと、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure**などのセクションを確認します。**Code standards** の下には、ネストされた **GitHub Actions Workflows** のガイダンスがあります。これらは Copilotとのやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ層、テストなどの指示があることを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、リポジトリルートからの相対パスである glob を指定し、指示を適用するファイルを決定します。ここでは、`**/*.test.ts` に一致する TypeScript テストファイルに適用されます。
5. このプロジェクトの単体テスト作成に固有の指示を確認します。
6. 最後に、`.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。ほかの指示ファイル（`unit-tests.instructions.md`など）や、プロジェクト内の既存ファイルへのリンクがあることを確認します。これにより、大規模な指示セットを小さく再利用可能なファイルに分割し、コード生成時に Copilot が従うべき例を示せます（ここでのパスはリポジトリルートではなく、指示ファイルからの相対パスです）。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング規約が記載されていますが、コード内ドキュメントの要件はまだありません。次の手順で、TSDoc ドキュメントコメントとファイルコメントヘッダーのルールを追加します。

## 変更用ブランチを作成する

ベストプラクティスに従い、変更用のブランチを作成しましょう。

1. 前の演習から Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する*前*に Copilot Chat を使用する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なるため、該当する手順で案内します。

カスタム指示の影響を確認するため、現在の指示ファイルを設定したままプロンプトを送信します。後で指示を更新し、同じプロンプトを再送して違いを確認します。

1. 前の演習で開いていたエディタータブを閉じ、Copilot が必要なコンテキストだけを取得できるようにします。
2. `src/lib/publishers.ts` を開き、ヘルパーを配置する場所を Copilot に示します。
3. Chat ビューのエージェントドロップダウンから **Agent** を選択し、Copilot がファイル変更を適用できるようにします。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調査し、ヘルパーファイルとテストを含むコード更新を適用します。
6. 提案されたヘルパーは、最初の引数として `db` クライアントを受け取り、型付きの publisher 配列を返す型付き関数です。これは `.github/instructions/drizzle.instructions.md`（`src/lib/*.ts` に適用される）にあるデータ層の規約に基づいています。
7. 提案されたコードに TSDoc ドキュメントコメントとファイルレベルのコメントヘッダーがないことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもドキュメントコメントを追加する場合があります。その場合でも問題ありません。指示を更新した後の*一貫性*の向上を確認することがこの演習の目的です。

## 新しいリポジトリ規約を追加する

前述のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクトレベルの情報を提供するためのファイルです。リポジトリのコーディング規約を文書化し、より適切なコード提案を得られるようにしましょう。

1. `.github/copilot-instructions.md` を再度開きます。
2. **Code formatting requirements** セクションを探します。通常は 27 行目付近です。プロジェクトのコーディング規約が記載されているものの、コード内ドキュメントのルールがないことを確認します。そのため、生成されたヘルパーにはドキュメントコメントがありませんでした。
3. 既存の規約の直下に、次の Markdown 行を追加して、ファイルコメントヘッダーと TSDoc ドキュメントコメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前の演習で確認したとおり、指示ファイルはリポジトリレベルの全体ガイダンス用に `.github/copilot-instructions.md` を、特定の言語、ファイルタイプ、タスク用に `*.instructions.md` を作成できます。リポジトリレベルのファイルは、今回追加したドキュメントコメントルールなど、プロジェクト全体の規約を置くのに適しています。

## プロンプトを再実行して変更を確認する

1. Copilot Chat に戻り、**New Chat** を選択してコンテキストをクリアします。
2. `src/lib/publishers.ts` を再度開き、Copilot が正しいファイルに集中できるようにします。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックが追加されていることを確認します。

   ```typescript
   /**
    * Tailspin Toys Crowd Funding プラットフォーム用の Publisher データアクセスヘルパー。
    * データベースから Publisher 情報を取得する関数を提供します。
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが追加されていることを確認します。

   ```typescript
   /**
     * すべての Publisher を ID と名前で返します。
    *
     * @param db - Drizzle データベースクライアント。
     * @returns Publisher オブジェクトの配列に解決する Promise。
    */
   ```

新しいプロジェクト規約を Copilot に適用させ、次の演習で使用する実際のコードに反映できました。

## 指示をコミットしてブランチをプッシュする

指示ファイルはリポジトリ内のほかのファイルと同様に管理されます。そのため、ほかの項目と同じソース管理方法でコミットしてプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルウィンドウを開きます。
2. ターミナルで次のコマンドを実行し、指示の更新とヘルパーの変更が存在することを確認します。

   ```bash
   git status
   ```

3. ターミナルで、指示の更新とヘルパー基盤について Copilot が変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加のサポートファイル（テストなど）が表示された場合は、そのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ターミナルでブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログのドキュメント規約 Issue に関連付けたプルリクエストを作成します。手動でも作成できますが、すでにプロジェクトに接続されている GitHub ツールを使用して Copilot に実行させましょう。Issue を検索し、その Issue をクローズする PR を作成し、マージします。

> [!NOTE]
> これは Copilot が GitHub 上で作業を行う最初の演習です。プロジェクトテンプレートは GitHub のツールをワークスペースに接続済みです。セットアップは不要で、Copilot がツールを初めて使用するときに VS Code が GitHub サインインを求める場合があります。プロンプトに従って許可してください。この接続の仕組み（Model Context Protocol）は後の演習で学びます。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェントピッカーで **Agent** を選択します。
3. Copilot に、指示ファイルの更新に関連する Issue を検索し、現在のブランチから、指示の更新と新しい publishers ヘルパー基盤の両方を説明する PR を作成するよう依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue の検索と PR の作成を開始します。
5. Copilot に GitHub 操作を代行させるよう求められたら、コマンドを確認し、必要に応じて **Allow** を選択します。
6. PR が作成されたら、次のプロンプトを使って PR をマージし、ブランチを main に戻すよう Copilot に依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作やシェルコマンドを代行するよう求められたら、コマンドを確認し、必要に応じて **Allow** を選択します。

GitHub Copilot の支援を受けて、プルリクエストを作成してマージできました。

## まとめと次のステップ

このプロジェクトの指示ファイルから Copilot がコンテキストを取得する仕組みを確認し、VS Code の Copilot Chat を使って次のことを行いました。

- *既存の*指示を使ってコード生成プロンプトを送信し、Copilot の出力を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい規約を追加します。
- 同じプロンプトを再実行し、提案されたコードが新しい規約を採用する様子を確認します。
- 指示の更新とヘルパー基盤を `main` にコミットし、次の演習で使用できるようにします。

次は、Copilot がコードベース全体に新機能を追加する[エージェントモード][next-lesson]でこれらの指示を使用します。

## リソース

- [GitHub Copilot カスタマイズ用の指示ファイル][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善するための 5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot - 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
