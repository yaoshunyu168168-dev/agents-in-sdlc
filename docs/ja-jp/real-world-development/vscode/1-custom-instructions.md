---
title: "演習 1 - custom instructions (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI と連携する際はコンテキストが重要です。タスクを特定の方法で実行する必要がある場合、または Copilot が知っておくべき背景情報がある場合、そのコンテキストに確実にアクセスできるようにします。[Instruction ファイル][instruction-files]は、コード生成方法を Copilot に伝える手段です。

この演習では、次の作業を行います。

- リポジトリの custom instructions とパススコープの instruction ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント基準が Copilot に届く仕組みを確認します。
- 現在の instruction を使用してフィルタリング用の最初のデータを生成します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい基準を追加します。
- 同じプロンプトを再実行し、生成されたコードが新しい基準を採用する様子を確認します。
- instruction の更新とフィルター用データを `main` にコミットし、次の演習で更新されたガイドラインを使用できるようにします。

> [!CAUTION]
> 生成されたコードは設定した基準と完全には一致しない場合があります。Copilot は非決定的です。この演習の目的は、instruction 更新後の動作傾向を確認することであり、出力を文字通り一致させることではありません。

## Instruction ファイル

### シナリオ

優れた開発チームと同様、Tailspin Toys には開発方法に関するガイドラインと要件があります。具体的には次のとおりです。

- データ層には常に unit test が必要です。
- UI はダークモードでモダンな印象にします。
- コードには TSDoc doc comments の形でドキュメントを追加します。
- 各ファイルの先頭には、そのファイルが何をするかを説明するコメントブロックを追加します。

instruction ファイルを使うことで、強調された慣行に沿って Copilot が作業できる適切な情報を提供できます。

### Custom instructions

custom instructions を使うと、コーディングスタイルと要件をより正確に理解するためのコンテキストと設定を Copilot に提供できます。推奨するコーディング規約、ライブラリ、コメントの種類などを指定でき、リポジトリ全体または特定のファイル種類向けに instruction を作成できます。

instruction ファイルには2種類あります。

- `.github/copilot-instructions.md`: リポジトリへのすべてのリクエストに送信される単一の instruction ファイルです。プロジェクトレベルの情報、ほとんどのチャットや CLI リクエストに関連するコンテキストを記載します。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル種類、タスク向けのガイドラインを提供します。

> [!NOTE]
> IDE で作業する場合、instruction ファイルは Copilot Chat のコード生成にのみ使用されます。コード補完や次の編集候補には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの instruction と `applyTo` frontmatter を持つ `*.instructions.md` の両方を使用します。
>
> 最後に、Copilot は [AGENTS.md と CLAUDE.md を含むほかの standards][custom-instructions-support] を使った instruction ファイルもサポートします。

### Instruction ファイル管理のベストプラクティス

instruction ファイルの作成を詳細に説明することは、このワークショップの対象外です。サンプルプロジェクトの例は代表的な方法を示しています。基本的には次のとおりです。

- `copilot-instructions.md` は、構築する内容、プロジェクト構成、全体的なコーディング基準など、プロジェクトレベルのガイドラインに集中させます。
- `*.instructions.md` は、unit test、Astro コンポーネント、データ層など、ファイル種類や特定タスク向けのガイドラインに使用します。
- 自然言語で記述し、ガイドラインを明確にし、コードがどのような場合に適切か、どのような場合に避けるべきかを例示します。

AI の利用方法と同様に instruction ファイルにも唯一の正しい方法はありません。試行錯誤を通じて、プロジェクトに最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使用するすべてのプロジェクトには、充実した instruction ファイルコレクションを用意することを推奨します。[UI 更新][ui-instructions]や [Astro][astro-instructions] など、多数のタスク向けファイルがあります。
>
> Copilot は instruction ファイルの生成も支援できます。たとえば VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` を使用します。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトの custom instructions ファイルを確認する

このリポジトリには、使用する instruction ファイルと、さまざまなタスク向けの `*.instructions.md` ファイルが含まれています。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクト概要に加え、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** を確認します。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle、テストなどの instruction を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドが適用対象ファイルを決定する glob を設定することを確認します。
5. unit test 作成に特化した instruction を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction ファイルや既存ファイルへのリンクを確認します。

> [!NOTE]
> `.github/copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング基準がありますが、インコードドキュメントはまだ必須になっていません。次の手順で TSDoc doc comments とファイルコメントヘッダーのルールを追加します。

## 作業ブランチを作成する

ベストプラクティスに従い、作業用ブランチを作成します。

1. 前の演習の Codespace に戻ります。
2. 次のショートカットで新しいターミナルを開きます。<kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux)。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instruction 更新前に Copilot Chat を使用する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。

custom instructionsの影響を見るため、現在の instruction ファイルを使用したプロンプトを送信します。後で更新し、同じプロンプトを再送信して違いを確認します。

1. 前の演習で開いていたエディタータブを閉じ、必要なコンテキストだけを Copilot に渡します。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置場所を Copilot に示します。
3. Chat view のエージェントドロップダウンから **Agent** を選択します。
4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot は提案されたヘルパーを型付き関数として生成する場合があります。
6. 提案されたコードに TSDoc doc comments とファイルレベルのコメントヘッダーがないことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、instruction がなくても doc comments を追加する場合があります。その場合でも、instruction 更新後の一貫性の改善を確認してください。

## リポジトリ全体の基準を追加する

1. `.github/copilot-instructions.md` を再度開きます。
2. 通常35行目付近の **Code formatting requirements** セクションを探します。
3. 次の Markdown を既存の基準の直下に追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択します。
2. `src/lib/publishers.ts` を開きます。
3. 前と同じプロンプトを送信します。
4. 提案されたファイルが次のようなコメントブロックで始まることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に TSDoc コメントが含まれることを確認します。

## instruction とヘルパーをコミットして pushする

1. ターミナルで `git status` を実行し、変更を確認します。
2. instruction 更新と Copilot が変更したファイルをステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. ブランチを pushします。

   ```bash
   git push -u origin custom-instructions
   ```

## pull request を作成してマージする

ブランチを pushしたら、バックログの instruction 更新 Issue に関連付けた pull request を作成し、Copilot に支援を依頼できます。

1. Codespace 内で Copilot Chat を開きます。
2. Copilot Chat ビューを開き、エージェントピッカーで **Agent** を選択します。
3. instruction ファイル更新の Issue を探し、現在のブランチから PR を作成するよう依頼します。
4. Copilot が GitHub アクションを実行できるよう確認をレビューして許可します。
5. PR 作成後、PR を `main` にマージし、ローカルの `main` を最新にするよう依頼します。

## まとめと次のステップ

このプロジェクトの instruction ファイルから Copilot がコンテキストを取得する仕組みを確認し、VS Code の Copilot Chat で次の作業を行いました。

- コード生成プロンプトを送信し、既存の instruction に対する Copilot の出力を確認した。
- リポジトリ全体の新しい基準を追加した。
- 同じプロンプトを再実行し、新しい基準を提案コードに適用する様子を確認した。
- instruction 更新とヘルパーの基盤を `main` にコミットした。

次は、[エージェントモード][next-lesson]でこの instruction を使い、コードベース全体に新機能を追加します。

## リソース

- [GitHub Copilot customization の instruction ファイル][instruction-files]
- [custom instructions 作成のベストプラクティス][instructions-best-practices]
- [より適切な custom instructions を書くためのヒント][copilot-instructions-five-tips]
- [個人用 custom instructions][personal-instructions]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
