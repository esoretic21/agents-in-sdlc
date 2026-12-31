---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使うときはコンテキストが重要です。特定の方法でタスクを実行する必要がある場合や、Copilot に背景情報を伝えたい場合は、そのコンテキストにアクセスできるようにします。コンテキストを伝える方法はいくつかあります。特に重要なのが[指示ファイル][instruction-files]です。指示ファイルを使うと、コード生成のガイダンスを Copilot に提供できます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパス別の指示ファイルを使って、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に伝える方法を確認します。
- 現在の指示を適用して、フィルター機能のデータ層の最初の部分 (publishers ヘルパー) を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体で適用する標準を追加します。
- 同じプロンプトを再送信し、生成コードに新しい標準が適用されることを確認します。
- 次の演習で Copilot が更新後の指示を使えるように、指示とフィルター機能の変更を `main` にコミットします。

> [!CAUTION]
> 生成されたコードは、設定した標準の一部に従わない場合があります。Copilot の出力は確率的です。この演習の目的は、指示を更新した後に出力の傾向がどう変わるか確認することです。出力を一字一句同じにすることではありません。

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

## 変更用のブランチを作成する

ベスト プラクティスに従い、変更用のブランチを作成します。

1. 前の演習で使用した codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する**前**に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に、codespace に戻って Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。必要な場合は各手順で説明します。

カスタム指示の効果を確認するため、まず現在の指示ファイルがある状態でプロンプトを送ります。その後、指示を更新して同じプロンプトを再送し、違いを確認します。

1. 前の演習で開いたエディター タブを閉じ、Copilot が必要なコンテキストだけを取得できるようにします。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置先を Copilot に知らせます。
3. Chat ビューのエージェント ドロップダウンで **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べ、ヘルパー ファイルやテストなどにコード変更を適用します。
6. 提案されるヘルパーは型付きの関数で、最初の引数として `db` クライアントを受け取り、publisher の型付き配列を返します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ層規約に基づいています。
7. 提案されたコードに TSDoc の doc コメントとファイル先頭のコメントが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc コメントが追加される場合があります。その場合も問題ありません。指示を更新した後の一貫性の向上がこの演習の要点です。

## リポジトリに新しい標準を追加する

`.github/copilot-instructions.md` は Copilot にプロジェクト全体の情報を提供します。コーディング標準を更新し、コードの提案を改善しましょう。

1. `.github/copilot-instructions.md` を再度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。現在の標準にはコード内ドキュメントのルールがなく、そのため生成されたヘルパーに doc コメントがなかったことを確認します。
3. 次の Markdown を既存の標準のすぐ下に追加し、ファイル先頭のコメントと TSDoc の doc コメントを Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 指示ファイルはリポジトリ レベル (`.github/copilot-instructions.md`) に配置して全体に適用することも、特定の言語、ファイル形式、タスク向けに `*.instructions.md` として作成することもできます。doc コメントのルールのようなプロジェクト全体の標準には、リポジトリ レベルのファイルが適しています。

## プロンプトを再送信して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` をもう一度選択し、Copilot が適切なファイルに注目するようにします。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

これで、新しいプロジェクト標準に従うよう Copilot をガイドし、次の演習で使う実際のコードに適用できました。

## 指示ファイルをコミットしてブランチをプッシュする

指示ファイルもリポジトリのほかのファイルと同様に、ソース管理で管理します。変更をコミットしてリポジトリにプッシュします。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. 指示とヘルパーの変更を確認します。

   ```bash
   git status
   ```

3. 指示と Copilot がヘルパーの基礎として変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント標準の issue に関連付けたプルリクエストを作成します。手動でも作成できますが、GitHub ツールに接続した Copilot に依頼します。issue を検索し、issue をクローズするプルリクエストを作成し、マージするようプロンプトを送ります。

> [!NOTE]
> この演習では、Copilot に GitHub 上で操作してもらいます。プロジェクト テンプレートには GitHub のツールがあらかじめ接続されているため、設定は不要です。Copilot がツールを初めて使うときに、VS Code で GitHub へのサインインを求められる場合があります。画面の指示に従って許可してください。後の演習では、この接続の仕組み (Model Context Protocol) を説明します。

1. codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択で **Agent** が選ばれていることを確認します。
3. 指示ファイルの更新に関する issue を探し、現在のブランチからプルリクエストを作成して、指示の更新と publisher ヘルパーの追加の両方を説明するよう Copilot に依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が GitHub 操作を許可するよう求めたら、コマンドを確認して適切な場合に **Allow** を選択します。
5. プルリクエストが作成されたら、マージしてローカルのブランチを `main` に戻すよう Copilot に依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. Copilot が GitHub 操作とシェル コマンドの実行を許可するよう求めたら、コマンドを確認して適切な場合に **Allow** を選択します。

GitHub Copilot の助けを借りて、プルリクエストを作成してマージできました。

## まとめと次のステップ

このプロジェクトの指示ファイルから Copilot がどのようにコンテキストを取得するかを確認し、VS Code の Copilot Chat を使って次のことを行いました。

- コード生成プロンプトを送信し、既存の指示で Copilot が生成する内容を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体で適用する標準を追加しました。
- 同じプロンプトを再送信し、提案されたコードに新しい標準が適用されることを確認しました。
- 次の演習で利用できるよう、指示とヘルパーの基礎を `main` にコミットしました。

次に、Copilot がコードベース全体に新機能を追加するときに[エージェントモード][next-lesson]で指示を活用します。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot 向けのよりよいカスタム指示を作成する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
