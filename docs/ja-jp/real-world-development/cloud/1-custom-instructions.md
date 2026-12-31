---
title: "演習 1 - カスタム指示 (cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときはコンテキストが重要です。特定の方法でタスクを実行する必要がある場合や、Copilot に背景情報を伝えたい場合は、そのコンテキストにアクセスできるようにします。[指示ファイル][instruction-files]を使うと、Copilot に「何を」するかだけでなく、「どのように」実行するかも伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパス別の指示ファイルを使って、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に伝える方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体で適用する新しい標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここでは指示を追加する前後でプロンプトを比較しません。Copilot cloud agent は GitHub issue を使って非同期に作業するため、リアルタイムで違いを並べて示すのが難しいためです。このハーネスの後半で cloud agent が作成したプルリクエストをレビューするときに、指示ファイルの影響を確認できます。

## 指示ファイル

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。

- データ層には必ず単体テストを追加します。
- UI はダーク モードにし、現代的な印象にします。
- コードには TSDoc の doc コメントでドキュメントを追加します。
- 各ファイルの先頭に、そのファイルの役割を説明するコメントを追加します。

指示ファイルを使って、Copilot がこれらのプラクティスに沿って作業できるようにします。

### カスタム指示

カスタム指示を使うと、コーディング スタイルや要件などのコンテキストを Copilot に提供できます。推奨するコーディング規約、ライブラリ、コメントの形式などを指定して、より適切な提案やコード スニペットを得られます。リポジトリ全体に適用する指示と、特定のファイルを対象とする指示を作成できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、このリポジトリに対する**すべての**リクエストで Copilot に送信される単一の指示ファイルです。チャットや CLI でのリクエストの多くに関係する、技術スタック、プロジェクトの概要、ベスト プラクティスなどを記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類に適用する指示です。TypeScript や Astro などの言語や、UI コンポーネントや単体テストの作成などのタスクを対象にできます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat でのコード生成にのみ使用されます。コード補完や次の編集候補には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルの指示ファイルと、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準の指示ファイルにも対応しています。[指示ファイルのサポート][custom-instructions-support]を参照してください。

### 指示ファイルを管理するためのベスト プラクティス

指示ファイルの作成方法について詳しく説明することは、このワークショップの範囲外です。サンプル プロジェクトのファイルは、代表的な方法を示しています。基本的な考え方は次のとおりです。

- `copilot-instructions.md` は、作成するもの、プロジェクトの構造、全体的なコーディング標準など、プロジェクト全体に関する指針に絞ります。
- `*.instructions.md` は、単体テストや Astro コンポーネントなど特定の言語やファイル形式、または特定のタスク向けに使います。
- 自然な言葉で、明確な指示と例を示します。

指示ファイルの作り方は一通りではありません。AI を使うほかの場面と同様に、プロジェクトに合った方法を試しながら見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した指示ファイルを用意することをお勧めします。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスクに対応したファイルがあります。
>
> Copilot に指示ファイルの作成を手伝ってもらうこともできます。各環境で操作方法は異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions** や、Copilot CLI の `/init`)。該当するレッスンで説明します。
>
> テンプレートやひな形を探している場合は、指示ファイル、カスタムエージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリにある指示ファイルを確認します。コアとなる `copilot-instructions.md` と、さまざまなタスク用の `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要や **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** の各セクションを確認します。**Code standards** の下には、ネストされた **GitHub Actions Workflows** の指針があります。これらは Copilot とのやり取り全般に適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ層、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭にある `applyTo` フィールドは、指示が適用されるファイルの glob を指定します。この例では `**/*.test.ts` に一致する TypeScript テスト ファイルが対象です。
5. このプロジェクトで単体テストを作成するときの指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` の末尾までスクロールします。`unit-tests.instructions.md` などの指示ファイルや、プロジェクト内のファイルへのリンクがあります。これにより、大きな指示を小さく再利用可能なファイルに分け、参考例を Copilot に示せます。そこにあるパスはリポジトリのルートではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング標準が記載されていますが、コード内ドキュメントの要件はまだありません。次の手順で、TSDoc の doc コメントとファイル先頭のコメントを追加します。

## リポジトリに新しい標準を追加する

ここで行う編集は 1 つです。コード内ドキュメントを TSDoc の doc コメントとファイル先頭のコメントとして追加する、プロジェクト全体のルールを設定します。cloud agent は、このハーネスの後半で割り当てる issue に取り組むときにこの指示を使用します。

編集する前に、作業用のブランチを作成します (cloud agent は issue の対象ブランチから指示を読み込みますが、ここでは変更を整理してコミットします)。

1. codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

先ほど説明したように、`.github/copilot-instructions.md` は Copilot にプロジェクト全体の情報を提供します。コーディング標準を更新し、コードの提案を改善しましょう。

1. `.github/copilot-instructions.md` を再度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。現在の標準にはコード内ドキュメントのルールがなく、そのため生成されたヘルパーに doc コメントがなかったことを確認します。
3. 次の Markdown を既存の標準のすぐ下に追加し、ファイル先頭のコメントと TSDoc の doc コメントを Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、指示ファイルはリポジトリ レベル (`.github/copilot-instructions.md`) に配置して全体に適用することも、特定の言語、ファイル形式、タスク向けに `*.instructions.md` として作成することもできます。doc コメントのルールのようなプロジェクト全体の標準には、リポジトリ レベルのファイルが適しています。

## 指示の変更をコミット、プッシュ、マージする

cloud agent は、issue の対象となるブランチから指示ファイルを読み込みます。次の演習で Copilot に issue を割り当てると、cloud agent は `main` からブランチを作成します。指示を利用できるように、変更を `main` に反映する必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けたプルリクエストを作成し、マージします。次の演習で issue を割り当てるときに、cloud agent が指示を読み込めるようになります。

> [!TIP]
> このワークショップで `main` に直接作業したい場合は、ブランチの作成を省略して `main` に直接コミットできます。ここでは、実際のプロジェクトで行う方法に合わせています。

## まとめと次のステップ

Copilot がこのプロジェクトのコンテキストを指示ファイルからどのように取得するかを確認し、リポジトリ全体に適用する標準を `.github/copilot-instructions.md` に追加しました。このハーネスの残りの演習で cloud agent が作成するプルリクエストに、その標準が反映されます。

次に [初めての issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot 向けのよりよいカスタム指示を作成する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
