---
title: "レッスン4 - カスタム指示でCopilotを案内する"
description: "リポジトリの指示を確認し、ドキュメント標準を追加してフィルターコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成AIを使用する際は、コンテキストが重要です。タスクを特定の方法で実施する必要がある場合は、そのガイダンスをCopilotが利用できるようにする必要があります。[指示ファイル][instruction-files]には、必要なコードだけでなく、どのような構造にするかも記述します。フィルターを作成したので、Copilotが使用した指示を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの指示とパススコープの指示ファイルがエージェントにどのように渡されるかを確認します。
- コーディング標準が守られるように指示ファイルを更新します。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

優れた開発チームなら、開発プラクティスに関するガイドラインと要件を定めています。Tailspin Toysにも次のルールがあります。

- コメントはコードを言い換えるのではなく、意図や自明でない判断を説明する必要があります。
- `db/` と `src/lib/` 内のエクスポートされた関数は、TSDoc/JSDocを使用して目的、パラメータ、戻り値を文書化し、存在する場合は注入可能な`db`引数も含める必要があります。
- 再利用可能なAstroコンポーネントは`Props`契約を文書化し、関連コードを変更する際はコメントも最新の状態に保つ必要があります。
- 既存のフォーマットおよびlintガイダンスは維持する必要があります。

指示ファイルを使用することで、Copilotに対し、強調されたプラクティスに沿ってタスクを実行するための適切な情報を提供できます。

## 指示ファイル

カスタム指示を使用すると、Copilotにコンテキストや設定を提供し、コーディングスタイルや要件をより正確に理解させることができます。この強力な機能は、Copilotの提案やコードスニペットをより適切なものへ導くのに役立ちます。好みのコーディング規約やライブラリ、コメントの種類を指定できます。リポジトリ全体または特定のファイルタイプ向けの指示を作成し、タスクレベルのコンテキストを提供できます。

指示ファイルには次の2種類があります。

- `.github/copilot-instructions.md`：リポジトリへの**すべての**リクエストでCopilotに送信される単一の指示ファイルです。ほとんどのリクエストに関連するプロジェクトレベルの情報を記述します。
- `.github/instructions/*.instructions.md`：特定の言語、ファイルタイプ、タスクに関するガイドラインを提供します。

> [!NOTE]
> その他の指示形式とサポート状況は環境によって異なります。特定の形式に依存する前に、[カスタム指示のサポートリファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示ファイルを確認する

スタータープロジェクトには、あらかじめ一式の指示ファイルが含まれています。変更による影響を確認するため、まず既存の内容を確認します。

1. Codespaceに戻ります。
2. Codespacesエディターで（ターミナルではなく）`.github/copilot-instructions.md`を開きます。
3. プロジェクトの簡潔な説明とコーディングガイダンスを確認します。これらの指示は、このリポジトリでCopilotとやり取りするすべての場面に適用されます。
4. `.github/instructions`フォルダーを開き、ファイルを確認します。Astroファイル、Drizzleデータ層、テストなどに関する指示があることを確認してください。
5. `.github/instructions/unit-tests.instructions.md`を開きます。先頭の`applyTo`フィールドに、指示が適用されるファイルを決定するglobが設定されています。
6. `.github/instructions/drizzle.instructions.md`を開き、ほかの指示ファイルや既存のプロジェクトファイルへのリンクを確認します。これにより、大規模な指示セットを小さく再利用可能なファイルに分割し、Copilotが従う例を指定できます。

## チームのガイダンスに合わせて指示ファイルを更新する

既存のファイルは有効な出発点ですが、まだ不足があります。コアの`copilot-instructions.md`を変更し、新しく生成するTypeScriptにTSDocコメントを追加させます。

1. `.github/copilot-instructions.md`で、**Code formatting guidance**というセクションを探します。おおよそ35行目です。
2. 次を最後の箇条書きとして追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使用する

会話の開始時に、Copilot CLIはリポジトリの指示を読み込みます。指示を保存したら、フィルター会話を終了して再開し、機能のコンテキストを失わずにCopilotが新しいガイダンスを使って開始できるようにします。

1. フィルター会話がまだ開いている場合は、`/exit`を入力して終了します。Copilot CLIは会話を自動保存します。
2. `game-filters-cli`ブランチのリポジトリルートから、保存済み会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたらフィルター会話を選択し、`game-filters-cli`ブランチがチェックアウトされていることを確認します。
3. 更新したガイダンスの適用をCopilotに依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff`を入力し、変更されたTypeScriptファイルを確認します。新しく生成されたTSDocコメントに、コードが正確に説明されていることを確認します。

## まとめと次のステップ

Copilot CLIが指示ファイルからコンテキストを取得する仕組みを確認し、新しい標準を機能に適用しました。具体的には、次を行いました。

- リポジトリの指示とパススコープの指示ファイルがエージェントにどのように渡されるかを確認しました。
- コーディング標準が守られるように指示ファイルを更新しました。
- 指示ファイルがコードに与える影響を確認しました。

次に、lintとテストが一貫して実行されるよう、[再利用可能なquality-checksスキルをカスタマイズして実行][next-lesson]します。

## リソース

- [Copilot CLIにカスタム指示を追加する][instruction-files]
- [カスタム指示のサポート][custom-instructions-support]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルやその他のリソースのコレクション][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
