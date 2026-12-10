---
title: "レッスン 4 - custom instructions を使って Copilot をガイドする"
description: "リポジトリ instruction を確認し、ドキュメント基準を追加し、フィルターコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI と連携する際はコンテキストが重要です。タスクを特定の方法で実行する必要がある場合、そのガイドラインを Copilot が利用できるようにします。[Instruction ファイル][instruction-files]は、どのコードを作成するかだけでなく、どのような構造にするかも記述します。フィルター機能を構築したので、Copilot が使用した instruction を確認し、ドキュメント基準を追加してコードに適用します。

このレッスンでは、次の作業を行います。

- リポジトリ instruction とパススコープの instruction ファイルがエージェントに届く仕組みを確認します。
- coding standards に従わせるため instruction ファイルを更新します。
- instruction ファイルがコードに与える影響を確認します。

## シナリオ

優れた開発チームと同様、Tailspin Toys には開発方法に関するガイドラインと要件があります。具体的には次のとおりです。

- コメントはコードの言い換えではなく、意図や分かりにくい判断を説明する。
- `db/` と `src/lib/` の exported functions は、目的、引数、戻り値を TSDoc/JSDoc で文書化し、該当する場合は inject可能な `db` 引数を含める。
- 再利用可能な Astro コンポーネントは `Props` コントラクトを文書化し、関連コードが変わったらコメントも更新する。
- 既存の formatting と lint guidance を維持する。

instruction ファイルを使うことで、Copilot にチームの慣行に沿って作業するための適切な情報を提供できます。

## Instruction ファイル

Custom instructions を使うと、Copilot がコーディングスタイルと要件を理解しやすくなるコンテキストと設定を提供できます。この機能は、より適切な提案やコードスニペットを得るのに役立ちます。リポジトリ全体または特定のファイル種類向けに、タスクレベルのコンテキストを定義できます。

Instruction ファイルには2種類あります。

- `.github/copilot-instructions.md`: リポジトリへのすべてのリクエストに送信される単一の instruction ファイルです。ほとんどのリクエストに関連するプロジェクトレベルの情報を記載します。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル種類、タスク向けのガイドラインを提供します。

> [!NOTE]
> 環境により、ほかの instruction形式とサポート範囲が異なります。特定の形式に依存する前に、[custom instructions support reference][custom-instructions-support] を確認してください。

## プロジェクトの custom instructions ファイルを確認する

スタータープロジェクトには instruction ファイルのセットが含まれています。変更前に現在の内容を確認し、その影響を理解しましょう。

1. Codespace に戻ります。
2. Codespaces のエディターで `.github/copilot-instructions.md` を開きます。
3. プロジェクト概要とコーディングガイドラインを確認します。これらの instruction はリポジトリ内の Copilot 操作すべてに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro、Drizzle データ層、テストなどに関する instruction があることを確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。この glob は instruction が適用されるファイルを決定します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction ファイルと既存プロジェクトファイルへのリンクを確認します。これにより、大きな instruction セットを再利用可能な小規模ファイルに分割し、生成時に参照する例を Copilot に示せます。

## チームのガイドラインに合わせて instruction を更新する

既存ファイルは出発点として十分ですが、不足があります。新しく生成する TypeScript に TSDoc コメントを追加するよう、中心となる `copilot-instructions.md` を変更します。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクションを探します。通常は35行目付近です。
2. 次を最後の箇条書きとして追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新されたガイドラインを使用する

Copilot CLI は会話開始時にリポジトリ instruction を読み込みます。instruction を保存したら、フィルター会話を終了して再開し、機能コンテキストを失わずに新しいガイドラインを適用します。

1. フィルター会話が開いている場合は `/exit` を入力して終了します。Copilot CLI は会話を自動保存します。
2. リポジトリルートの `game-filters-cli` ブランチから保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   指示が表示されたらフィルター会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に更新済みガイドラインの適用を依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しく生成された TSDoc コメントがコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction ファイルからコンテキストを取得する仕組みを確認し、新しい基準を機能へ適用しました。具体的には、次の作業を行いました。

- リポジトリ instruction とパススコープの instruction ファイルがエージェントに届く仕組みを確認した。
- coding standards に従わせるため instruction ファイルを更新した。
- instruction ファイルがコードに与える影響を確認した。

次は、[再利用可能な quality-checks skill をカスタマイズして実行][next-lesson]し、lint とテストを一貫して実行できるようにします。

## リソース

- [Copilot CLI に custom instructions を追加する][instruction-files]
- [Custom instructions のサポート][custom-instructions-support]
- [Custom instructions 作成のベストプラクティス][instructions-best-practices]
- [Awesome Copilot - instruction、custom agent、リソースのコレクション][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
