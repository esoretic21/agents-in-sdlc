---
title: "演習 2 - Copilot エージェントモードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションに小さな変更を加えるだけでも、複数のファイルを更新し、テストを実行する必要がある場合があります。開発者は通常、必要なファイルを探し、変更し、テストを実行して、問題をデバッグし、見落としたファイルを見つけてさらに更新します。作業は続きます。

こうした作業には Copilot のエージェントモードが役立ちます。

Copilot のエージェントモードは IDE 内でより自律的に動作します。開発者と同じように、まず既存のプロジェクト構造を調べ、必要な変更を行い、テストなどを実行し、見つかった問題を自動で修正します。エージェントモードを使ってサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードと cloud agent は異なる用途に合わせて設計されています。エージェントモードは IDE 内で作業するため、短いフィードバック サイクルでやり取りできます。cloud agent はチームのメンバーのように非同期で作業し、issue とプルリクエストを介してやり取りします。

この演習では、次のことを学びます。

- Copilot のエージェントモードでプロジェクトを調査し、関連するファイルを特定して、複数のファイルをまとめて変更する方法。
- エージェントモードを使って UI とデータ層にまたがる機能を実装する方法。
- コードベースにマージする前に、Copilot が生成した変更とテストをレビューする方法。

## シナリオ

ゲームの一覧が増えてきたため、ユーザーがカテゴリや発行元で絞り込めるようにします。前の演習で publishers ヘルパーを追加しました。Copilot のエージェントモードを使って、残りのデータ層、UI、テストを仕上げます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に Tailspin Toys の Web サイトを確認し、現在の機能を把握します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディング プラットフォームです。ゲームの一覧と詳細を表示できます。単一の Astro アプリであり、ビルド時にページを静的 HTML としてレンダリングします。ページは frontmatter 内で Drizzle ORM を使ってローカルの SQLite データベースを直接検索します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータ アクセス ヘルパーは `src/lib/` にあり、インタラクティブな動作には標準 DOM API を使う小さな Astro `<script>` を使います。

### Web サイトを起動する

単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。GitHub Codespace で次の手順を実行します。

1. codespace に戻ります。前の演習を終えている場合は `main` に戻っています。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、Codespace 内で新しいターミナルを開きます。
3. フィルター機能用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL を含むメッセージが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` をブラウザーで開くかどうかを確認するダイアログが表示されたら、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> codespace で localhost の URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的にリダイレクトされます。これは、Web サーバーを実行している codespace への非公開トンネルです。

### Web サイトを確認する

Web サイトが起動したら、機能を確認します。

- **ホーム ページ**: ボードゲームのタイトル、画像、説明を一覧表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発行元、カテゴリなどの情報を含む詳細ページが表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に、codespace に戻って Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。必要な場合は各手順で説明します。

Web サイトの初期実装は動作しますが、新しい機能を追加します。まずバックログを確認しましょう。テンプレートからプロジェクトをセットアップすると issue のバックログも自動作成されます。GitHub Copilot に一覧を表示してもらいます。

1. Chat ビューのエージェント ドロップダウンで **Agent** を選択します。Agent は複数のファイルにまたがる変更を計画して実装し、ターミナル コマンドやツールを実行できます。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 使用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者が特定のモデルを推奨するものではありません。このワークショップを作成したときに Claude Sonnet 4.5 を使用したため、手順にも記載しています。提案内容を比較的一貫させ、学習しやすくすることを期待しています。ただし、LLM は確率的に動作するため、説明と異なる提案が表示される場合があります。これは正常な動作です。

> [!NOTE]
> 確率的な動作により Copilot が別の MCP コマンドを使う場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信し、バックログの issue を確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての issue を一覧表示するコマンドを実行します。
5. 生成された issue の一覧を確認します。

Copilot がユーザーにとって有用と思われる順に issue を並べ替えたことを確認します。

## 指示ファイルを確認する

コード生成エージェントを実行する前に、Copilot にコンテキストを与える指示ファイルを確認します。Web サイトの機能を追加する方法が記載された [ユーザー インターフェイス (UI)][ui-instructions] ファイルを使います。

1. codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加の方法に関する全体的な指針を確認します。次の内容が含まれています。
   - アーキテクチャの概要
   - コンポーネント設計、テスト容易性、アクセシビリティの原則
   - Astro、Tailwind CSS、Drizzle などのファイル形式別の指示へのリンク

> [!TIP]
> 指示ファイルから、ほかの指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルの場所を基準にします。指示を再利用したり、複雑な指示を小さいファイルに分割したり、例やテンプレートを示したりできます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md

## フィルター機能を実装する

フィルター機能を完成させるには、少なくとも次の 3 つの更新が必要です。

- データ層 (`src/lib/`) に残りのフィルター ロジックを追加または調整する
- フィルターの動作をテストするテストを追加または更新する
- ゲーム一覧ページにフィルター UI を追加する

さらに、コードベースにマージする前にテストを実行して成功を確認します。Copilot のエージェントモードに作業を依頼しましょう。

1. 現在の Copilot 会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択し、指示ファイルを追加します。

   ![UI 指示ファイルを選択する例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント ドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルに **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログにある関連 issue の要件に沿って機能を実装するよう、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、必要な機能に関係するファイルを特定します。データ層のヘルパー、UI、テストを確認した後、ファイルを変更してテストを実行します。

   ![Copilot がプロジェクト ファイルを調査している様子を示すスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストの実行などを行います。複雑さやコードベースの規模によって、数分かかる場合があります。作業中に、コード エディターに **Keep** と **Undo** が表示される場合があります。完了すると、すべての変更に対して **Keep** または **Undo** を選択できます。作業中に操作する必要はありません。

7. Copilot に求められたら **Continue** を選択してテストを実行します。

   ![Copilot Chat でテストの実行を確認するダイアログを示すスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理の途中で一時停止したり、テストが失敗したりする場合があります。問題ありません。Copilot はエラーがなくなるまでコード生成とテストを繰り返します。

   ![Copilot エージェントモードの完了した Chat セッションを示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードを確認し、問題がないか調べます。

> [!CAUTION]
> Copilot や AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いたブラウザーに戻り、新しい機能を試します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

この演習では、GitHub Copilot のエージェントモードを使って Tailspin Toys の Web サイトに機能を追加しました。次のことを学びました。

- GitHub Copilot のエージェントモードを使って、UI とデータ層にまたがる機能を実装する方法。
- Copilot のエージェントモードでプロジェクトを調査し、関連するファイルを特定して、複数のファイルをまとめて変更する方法。
- コードベースにマージする前に、Copilot が生成した変更とテストをレビューする方法。

次に [Playwright MCP サーバーで機能をテスト][next-lesson]し、プルリクエストを作成します。

### 発展演習 - ページネーションを実装する

ゲームの一覧が増えると、ページネーションが必要になります。この演習で学んだことを使い、Copilot にページネーションの実装を依頼してみましょう。次の点を検討してください。

- 既存の指示ファイルを使うなど、プロジェクトのベスト プラクティスに従います。
- ページ サイズをユーザーが選べるようにするか、固定するかなど、実装方法を検討します。
- 希望する実装に必要な情報をプロンプトで Copilot に伝えます。
- Copilot に変更を依頼し、コンテキストを提供しながら反復する必要がある場合があります。これは Copilot と作業するときの通常の流れです。

## リソース

- [Copilot の ask、edit、agent モード: それぞれの機能と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
