---
title: "演習 1 - カスタム指示（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を活用する際は、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを利用できるようにする必要があります。[指示ファイル][instruction-files]は、そのガイダンスを提供するための仕組みであり、Copilot が*何を*行うかだけでなく*どのように*行うかを理解できるようにします。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパススコープの指示ファイルを通して、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント規約が Copilot にどのように渡されるかを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい規約を追加します。

> [!NOTE]
> VS Code ハーネスや CLI ハーネスとは異なり、ここでは*実行前・実行後*のプロンプトを比較しません。Copilot cloud agent は GitHub Issue 上で非同期に動作するため、リアルタイムの並べて比較は難しいからです。後ほど cloud agent が作成したプルリクエストを確認するときに、指示ファイルの影響を確認できます。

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

## 新しいリポジトリ規約を追加する

次の手順では、この演習で編集する項目として、ドキュメントを TSDoc ドキュメントコメントとファイルレベルのコメントヘッダーとしてコード内に記載するプロジェクト全体のルールを追加します。後の演習で Issue を割り当てるとき、Cloud agent がこのルールを参照します。

編集前に作業ブランチを作成します（Cloud agent が Issue の対象ブランチから指示を読み取りますが、編集内容はきれいにコミットします）。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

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

## 指示の更新をコミット、プッシュ、マージする

Cloud agent は、Issue が対象とするブランチから指示ファイルを読み取ります。次の演習で Copilot に Issue を割り当てるとき、Copilot は `main` からブランチを作成します。そのため、指示の変更を `main` に反映しておく必要があります。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けたプルリクエストを作成し、マージします。次の演習で Issue を割り当てるとき、Cloud agent はこの指示を読み取ります。

> [!TIP]
> このワークショップでは `main` に直接作業したい場合は、ブランチを省略して `main` に直接コミットできます。ブランチ手順は、実際のプロジェクトで行う方法にこのワークショップを合わせるためのものです。

## まとめと次のステップ

このプロジェクトの指示ファイルから Copilot がコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md` にリポジトリ全体の新しい規約を追加しました。この規約は、このハーネスで Cloud agent が作成するプルリクエストで利用されます。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot カスタマイズ用の指示ファイル][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善するための 5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot - 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
