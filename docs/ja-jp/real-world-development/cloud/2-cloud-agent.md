---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩まされていない組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシー コード、実装の時間がなくバックログに残った機能要求などがあります。GitHub Copilot の cloud agent は、コードの更新や機能の追加を自律的に行います。作業が終わると、人間の開発者がレビューできるドラフト PR を作成します。時間のかかる作業を委任して開発を加速し、開発者はより大きな課題に集中できます。

この演習では、Copilot cloud agent を使って次のことを行います。

- コード生成環境をカスタマイズします。
- 操作が安全に行われるようにします。
- issue の範囲を明確にする重要性を学びます。
- issue を Copilot に割り当てます。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを作成した開発者はドキュメントを十分に整備していません。まず、アプリケーションのエクスポートされた関数すべてに TSDoc の doc コメントを追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属するほかのタイトルを「関連ゲーム」として表示します。最初から完成度の高い実装は必要ありません。UX の受け入れテストに使えることが目標です。現在はブロッカーですが、優先度がさらに高い issue があります。

どちらも優先順位が下がりやすいタスクです。Copilot cloud agent に割り当てると、開発者は別の作業を進めながら非同期の結果を待ち、後で変更をレビューできます。

## GitHub Copilot cloud agent の紹介

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行します。[GitHub issue を Copilot に割り当てる][start-session]など、複数の方法で作業を依頼できます。割り当てられると、Copilot は進行状況を追跡するドラフト プルリクエストを作成し、環境を準備してタスクに取り組みます。作業中または完了後に Copilot のセッションを確認できます。提案された解決方法をレビューできる状態になると、プルリクエストで通知されます。

## 範囲を適切に定めた指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な操作でも、詳細を掘り下げると複雑さが分かります。[cloud agent に依頼する作業の範囲][cloud-agent-best-practices]を適切に定めてください。AI ペア プログラマーとして扱い、段階的に作業し、学び、試し、調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習ではカスタム指示と、Copilot のガイドに使う方法を確認しました。カスタム指示の演習に取り組んだ場合は `.github/copilot-instructions.md` の効果を確認済みです。まだの場合は、cloud agent に作業を割り当てる前に、このリポジトリの指示ファイルを読み取り専用で確認し、後から影響を調べられるようにします。

リポジトリの GitHub Web UI、または起動済みの codespace で次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards** セクション、特に TypeScript 規約と TSDoc doc コメントの要件を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter を確認します。この指示は `**/*.test.ts` ファイルに適用されます。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てたら、プルリクエストに TSDoc doc コメント、TypeScript 規約、ファイル先頭のコメントが含まれているか確認します。演習の後半で PR をレビューするときにも、これらの指示を取り上げます。

## Copilot cloud agent の開発環境を準備する

コードを作成するときは、必要な開発ツールや依存関係を利用できるように環境を準備します。Copilot にタスクを割り当てる場合も同じです。Copilot は SWE と同じように作業します。

cloud agent は [GitHub Actions][github-actions] を使って作業環境を準備します。`.github/workflows/copilot-setup-steps.yml` に設定する[セットアップ ワークフロー][setup-workflow]を作成し、必要な開発ツールや依存関係を利用できるようにできます。このワークショップでは、学習を進めやすいように事前設定されています。単一の Astro アプリに Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー バイナリ、移行とシードを実行した SQLite データベースを用意します。

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Set the permissions to the lowest permissions possible needed for *your steps*. Copilot will be given its own token for its operations.
    permissions:
      # If you want to clone the repository as part of your setup steps, for example to install dependencies, you'll need the `contents: read` permission. If you don't clone the repository in your setup steps, Copilot will do this for you automatically after the steps complete.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app setup - Node.js (the whole app is now Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migrate + seed the local SQLite database so builds and tests have data.
      - name: Set up the database
        run: npm run db:setup
```

このファイルは通常の GitHub ワークフローと似ていますが、次の点に注目してください。

- `copilot-setup-steps` というジョブが 1 つあります。Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使っているため、リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot の実行を待たずにワークフローの成功を確認できます。

## ドキュメントを追加する

ドキュメントの重要性は誰もが知っていますが、多くのプロジェクトでは情報が古かったり、ドキュメントがなかったりします。こうした技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメント作成に役立ちます。Copilot に issue を割り当て、バックグラウンドでドキュメントを作成してもらいます。次の演習で作業をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![issue を Copilot に割り当てている様子](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルの新しいプルリクエスト (PR) を開きます。一覧に新しい PR がない場合は、少し待ってブラウザーを更新します。
12. 数分後、Copilot が作業項目の一覧を作成します。

> [!NOTE]
> Copilot の作業項目が PR に表示されるまで数分かかる場合があります。先ほどのワークフローを実行して環境を準備し、プロジェクトを分析して、問題に取り組む方法を検討しています。

13. 作業項目と実行予定のタスクを確認します。
14. プルリクエストのタイムラインをスクロールし、Copilot が issue の作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示が見つからない場合は、ウィンドウを更新してください。

16. ライブ セッションをスクロールして、Copilot が問題を解決する様子を確認します。コードを調べて状態を理解し、解決方法を考えて計画し、コードを作成します。

通常、完了まで数分かかります。cloud agent の主な利点は、開発者がほかの作業をしている間にタスクを非同期で実行できることです。別のタスクも Copilot cloud agent に割り当てて、その間にアプリの機能を作成します。

## ゲーム詳細ページに関連ゲームを追加する

デザイン チームが希望する関連ゲームのセクションは、長い作業ではないかもしれませんが、その時間をほかの作業に使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![issue を Copilot に割り当てている様子](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく issue の最初のコメントに 👀 が表示され、Copilot が作業を開始したことが分かります。

![Copilot が issue に取り組んでいることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。cloud agent は SWE と同じように作業するため、常に監視する必要はありません。完了後にレビューできます。次に、カスタムエージェントを作成して使います。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents]を確認しました。issue を Copilot に割り当てると、非同期で作業を進められます。技術的負債への対応、新機能の作成、別のフレームワークへのコード移行などに活用できます。

この演習では、次のことを行いました。

- コード生成環境をカスタマイズしました。
- 操作を安全に行う方法を確認しました。
- issue の範囲を明確にする重要性を学びました。
- issue を Copilot に割り当てました。

cloud agent がバックグラウンドで作業している間に、次は[カスタムエージェントを作成して使います][next-lesson]。[Copilot cloud agent は MCP サーバーも使用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
