---
title: "演習 1 - custom instructions (cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI と連携する際はコンテキストが重要です。タスクを特定の方法で実行する必要がある場合、または Copilot が知っておくべき背景情報がある場合、そのコンテキストに確実にアクセスできるようにします。[Instruction ファイル][instruction-files]は、実行内容だけでなく、**実行方法**も Copilot に伝える手段です。

この演習では、次の作業を行います。

- リポジトリの custom instructions とパススコープの instruction ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント基準が Copilot に届く仕組みを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい基準を追加します。

> [!NOTE]
> VS Code と CLI のハーネスとは異なり、この演習では *before/after* のプロンプト比較を行いません。Copilot cloud agent は GitHub Issue 上で非同期に作業するため、リアルタイムで影響を並べて比較することが難しいためです。cloud agent が作成した pull request を後続の演習でレビューするときに、instruction ファイルの影響を確認できます。

## Instruction ファイル

### シナリオ

優れた開発チームと同様、Tailspin Toys には開発方法に関するガイドラインと要件があります。具体的には次のとおりです。

- データ層には常に unit test が必要です。
- UI はダークモードでモダンな印象にします。
- コードには TSDoc ドキュメントコメントの形でドキュメントを追加します。
- 各ファイルの先頭には、そのファイルが何をするかを説明するコメントブロックを追加します。

instruction ファイルを使うことで、Copilot に強調された慣行に沿ってタスクを実行するための適切な情報を提供できます。

### Custom instructions

custom instructions を使うと、コンテキストと設定を Copilot に提供し、コーディングスタイルと要件をより正確に理解させることができます。推奨するコーディング規約、ライブラリ、コメントの種類などを指定でき、リポジトリ全体または特定のファイル種類に対する instruction を作成できます。

instruction ファイルには2種類あります。

- `.github/copilot-instructions.md`: リポジトリへのすべてのリクエストに送信される単一の instruction ファイルです。プロジェクトレベルの情報、ほとんどのチャットや CLI リクエストに関連するコンテキストを記載します。
- `.github/instructions/*.instructions.md`: TypeScript や Astro、UI コンポーネント、unit test の追加など、特定の言語、ファイル種類、タスク向けのガイドラインを提供します。

> [!NOTE]
> IDE で作業する場合、instruction ファイルは Copilot Chat のコード生成にのみ使用されます。コード補完や次の編集候補には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの instruction と `applyTo` frontmatter を持つ `*.instructions.md` の両方を使用します。
>
> 最後に、Copilot は [AGENTS.md と CLAUDE.md を含むほかの standards][custom-instructions-support] を使った instruction ファイルもサポートします。

### Instruction ファイル管理のベストプラクティス

instruction ファイルの作成を詳細に説明することは、このワークショップの対象外です。ただし、サンプルプロジェクトの例は代表的な方法を示しています。基本的には次のとおりです。

- `copilot-instructions.md` は、構築する内容、プロジェクト構成、全体的なコーディング基準など、プロジェクトレベルのガイドラインに集中させます。
- `*.instructions.md` は、unit test、Astro コンポーネント、データ層など、ファイル種類や特定タスク向けのガイドラインに使用します。
- 自然言語で記述します。ガイドラインは明確にし、コードがどのような場合に適切か、どのような場合に避けるべきかを例示します。

AI の利用方法と同様に instruction ファイルにも唯一の正しい方法はありません。試行錯誤を通じて、プロジェクトに最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使用するすべてのプロジェクトには、充実した instruction ファイルコレクションを用意することを推奨します。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、多数のタスク向けファイルがあります。
>
> Copilot は instruction ファイルの生成も支援できます。各インターフェイスで操作方法は異なります。たとえば VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` です。
>
> テンプレートや出発点を探していますか。[awesome-copilot][awesome-copilot]には instruction ファイル、custom agents、ほかのリソースがまとめられています。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトの custom instructions ファイルを確認する

このリポジトリには、使用する instruction ファイルと、さまざまなタスク向けの `*.instructions.md` ファイルが含まれています。エディターまたは GitHub Web UI で開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要に加え、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 配下の、入れ子になった **GitHub Actions Workflows** ガイドラインにも注目してください。これは Copilot のすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ層、テストなどの instruction があることを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、リポジトリルートを基準に instruction の適用対象ファイルを決定する glob を設定します。たとえば、`**/*.test.ts` に一致する TypeScript テストファイルに適用されます。
5. このプロジェクトで unit test を作成するための instruction を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。ほかの instruction ファイル（`unit-tests.instructions.md`など）やプロジェクト内の既存ファイルへのリンクがあることを確認します。これにより、大規模な instruction セットを再利用可能な小規模ファイルに分割し、コード生成時に Copilot が参照する例を示せます。リンク先のパスは instruction ファイルではなくリポジトリルートを基準にしています。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング基準が記載されていますが、インコードドキュメントはまだ必須になっていません。次の手順で、TSDoc doc comments とファイルコメントヘッダーのルールを追加します。

## リポジトリ全体の新しい基準を追加する

次に行う唯一の編集は、ドキュメントをコード内の TSDoc doc comments とファイルレベルのコメントヘッダーとして管理することを定めるプロジェクト全体のルールを追加することです。cloud agent は、この後の演習で割り当てる Issue を処理するときに、このルールを読み込みます。

まず作業用ブランチを作成します。cloud agent は Issue の対象ブランチから instruction を読み込みますが、編集内容はこのブランチで確実にコミットします。

1. Codespace のターミナルから、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前述のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクトレベルの情報を提供するためのファイルです。リポジトリのコーディング基準を記載し、提案されるコードを改善しましょう。

1. `.github/copilot-instructions.md` を再度開きます。
2. 通常35行目付近にある **Code formatting requirements** セクションを探します。ここにはプロジェクトのコーディング基準が記載されていますが、インコードドキュメントのルールはまだありません。そのため、生成されたヘルパーにも doc comments がありません。
3. 次の Markdown を既存の基準の直下に追加し、Copilot にファイルコメントヘッダーと TSDoc doc comments を追加させます。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したとおり、instruction ファイルはリポジトリレベルの全体ガイドライン用（`.github/copilot-instructions.md`）または特定の言語、ファイル種類、タスク用（`*.instructions.md`）に作成できます。リポジトリレベルのファイルは、追加したばかりの doc commentルールなど、プロジェクト全体の基準に適しています。

## instruction の更新をコミット、push、マージする

cloud agent は Issue の対象ブランチから instruction ファイルを読み込みます。次の演習で Issue を Copilot に割り当てる際、Copilot は `main` からブランチを作成します。そのため、instruction の変更を `main` に反映する必要があります。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを pushします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.comで `custom-instructions-cloud` から `main` への pull request を作成してマージします。これで次の演習で割り当てる Issue を処理する際に、cloud agent がこの instruction を読み込めます。

> [!TIP]
> このワークショップでは `main` で直接作業してもかまいません。ブランチを作成せず、変更を直接 `main` にコミットできます。ブランチ手順は、実際のプロジェクトで行う方法を再現するために含めています。

## まとめと次のステップ

このプロジェクトの instruction ファイルから Copilot がコンテキストを取得する仕組みを確認し、リポジトリ全体の新しい基準を `.github/copilot-instructions.md` に追加しました。この基準が、以降の演習で cloud agent が生成する pull request にどのように反映されるかを確認します。

次は、[Copilot cloud agent に最初の Issue を割り当てます][next-lesson]。

## リソース

- [GitHub Copilot customization の instruction ファイル][instruction-files]
- [custom instructions 作成のベストプラクティス][instructions-best-practices]
- [より適切な custom instructions を書くための5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction ファイルやほかのリソースのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
