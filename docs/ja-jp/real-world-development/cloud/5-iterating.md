---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善や機能追加を目的とする複数のタスクに GitHub Copilot を使いました。コードへのドキュメント追加、デザイン チームが改善を重ねられる関連ゲーム機能、ハイ コントラストとライトモードの切り替えを含むアクセシビリティ機能を依頼しました。生成されたコードを確認し、必要に応じて Copilot にフィードバックを送り、作業を改善します。

### シナリオ

生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスを実施します。チームにレビューを依頼する前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が提案した変更を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期かつ監視なしでタスクを実行するため、安全性を保つためのセキュリティ制約が設定されています。

- Copilot はリポジトリへの読み取りアクセスを持ち、コードを作成するブランチに限って書き込みアクセスを持ちます。
- cloud agent は GitHub Actions 内で、個別の一時的な作業環境を作成して実行されます。
- GitHub Actions ワークフローを実行するには、人間による承認が必要です。
- [外部リソースへのアクセスは既定で制限されています][agent-firewall]。MCP サーバーも対象です。

## 生成されたドキュメントをレビューする

最初に、GitHub Copilot cloud agent が作成した最初のプルリクエスト (PR)、つまりコードへのドキュメント追加を確認します。GitHub.com の通常の PR インターフェイスを使います。

> [!NOTE]
> PR の確認中に、ファイアウォールによって GitHub Copilot がブロックされたという警告が表示される場合があります。既定で Copilot の外部リソースへのアクセス (外部 MCP サーバーへの呼び出しなど) が制限されているため、これは想定どおりです。必要に応じて、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して、プルリクエストの一覧を開きます。
3. **Add missing documentation** またはそれに近いタイトルのプルリクエストを開きます。

> [!NOTE]
> Copilot が作業中の場合、プルリクエストのタイトルに **[WIP]** が含まれます。その場合は Copilot が作業を完了するまで待ちます。数分かかる場合があるため、休憩したり学んだ内容を振り返ったりしてください。

4. PR の準備ができたら **Files changed** タブを選択し、変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく追加された TSDoc doc コメントやその他のドキュメントを確認します。変更内容は状況によって異なります。

    変更を確認するときは、TSDoc doc コメント、TypeScript 規約、ファイル先頭のコメントを探します。これらは演習 2 の冒頭で確認したカスタム指示ファイルに基づいています。

6. 更新内容を確認し問題がなければ、**Conversation** タブに戻り、下にスクロールします。
7. ワークフローの実行承認を待っていることを示す表示を確認します。
8. 承認を求められている場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. プルリクエストのチェック欄にワークフローが表示されます。単一の Astro アプリのプロジェクト チェックが成功するまで数分待ちます。

## GitHub Copilot に変更を依頼する

プルリクエストで Copilot にコメントを送ると、作業を改善できます。チーム メンバーと同様に PR のコメントやコードへのインライン コメントで Copilot を指定します。Copilot はコメントを確認し、対応する新しいセッションを開始します。結果は確率的に変わるため、具体的な依頼文を固定することはできません。たとえば、次のような変更を依頼できます。

- 各コード ファイルの先頭に、そのファイルの役割を簡潔に説明するコメントを追加する
- TypeScript と Astro ファイルに TSDoc doc コメントを追加する
- Astro アプリの構造を説明する README を作成する

1. コードベースに追加したいドキュメントについて、上記の例などを参考にして **@copilot** を指定したコメントを追加します。
2. **View Session** を選択し、Copilot が作業する様子を確認します。更新を適用する新しいセッションが開始されます。
3. **Back to pull request** を選択すると PR に戻れます。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を終えると、プルリクエストに新しいコミットが表示されます。
5. **Files changed** タブを選択し、変更をレビューします。

問題がなくなるまで反復して改善できます。準備ができたら、ドラフト PR をレビュー可能にして `main` ブランチにマージします。

![Convert PR to ready](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue に対して Copilot が作成した PR に戻ります。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page**、またはそれに近いタイトルの PR を選択します。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 更新内容を確認し問題がなければ、**Conversation** タブに戻り、下にスクロールします。
6. ワークフローの実行承認を待っていることを示す表示を確認します。
7. 承認を求められている場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. プルリクエストのチェック欄にワークフローが表示されます。単一の Astro アプリのプロジェクト チェックが成功するまで数分待ちます。
9. **省略可能:** Codespace でこのブランチをチェックアウトして、関連ゲーム機能を手動でテストできます。Codespace のターミナルを開き、Copilot が作成したブランチ名 (例: **copilot/fix-8**) を `<branch-name>` に置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。cloud agent に追加の変更を依頼して、反復して改善できます。たとえば表示する関連ゲームの数を調整したり、コメントと TSDoc doc コメントを追加したりできます (この issue は指示を更新する**前に**割り当てました)。これまでと同じように、**Conversation** タブでコメントを追加すると Copilot が確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ カスタムエージェントを使って実装した機能をレビューします。この PR には、演習 3 で依頼したハイ コントラスト モードと、演習 4 で Mission control から追加を依頼したライトモードの両方が含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** またはそれに近いタイトルの PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合は、プルリクエストのタイトルに **[WIP]** が含まれます。Copilot が作業を終えるまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 次の点を中心に、実装を確認します。
   - モードを切り替える UI コンポーネント
   - ユーザー設定を保持するローカル ストレージの使用
   - ハイ コントラスト モードとライトモードの CSS またはスタイル変更
   - ARIA ラベル、キーボード ナビゲーションなどのアクセシビリティ属性
   - モード切り替えを管理する JavaScript/TypeScript コード

6. 更新内容を確認し問題がなければ、**Conversation** タブに戻り、下にスクロールします。
7. ワークフローの実行承認を待っていることを示す表示を確認します。
8. 承認を求められている場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. プルリクエストのチェック欄にワークフローが表示されます。すべてのチェックが成功するまで数分待ちます。
10. **省略可能:** Copilot が作成したブランチを Codespace でチェックアウトして、アクセシビリティ機能を手動でテストできます。Codespace のターミナルを開き、Copilot が作成したブランチ名に置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリを起動し、ブラウザーでハイ コントラストとライトモードの切り替えを試します。ページを再読み込みした後も設定が保持されることを確認します。

アクセシビリティ カスタムエージェントが、アクセシビリティのベスト プラクティスに沿って機能を実装するよう Copilot をガイドしたことを確認します。アクセシビリティに関する懸念や改善点があれば、前の PR と同じようにコメントで **@copilot** を指定し、更新を依頼します。

## 省略可能な演習 - 作業を継続して委任する

cloud agent にバックログの作業を依頼し、その間に別の作業を進められます。練習として、リポジトリにいくつか issue を作成して Copilot に割り当ててみましょう。たとえば、次のようなタスクがあります。

- ゲーム詳細ページに支援者の関心登録フォームを作成する
- ゲーム一覧ページにページネーションを実装する
- データ アクセス ヘルパーに入力検証とエラー処理を追加する

## まとめ

Cloud agent ハーネスを完了しました。このレッスンでは、次のことを行いました。

- **このリポジトリのカスタム指示ファイルを確認しました。** cloud agent が作成するコードに与える影響を確認できるようにしました。
- **GitHub Copilot cloud agent に issue を割り当てました。** 作業環境を準備し、計画し、非同期で実行する様子を確認しました。
- **アクセシビリティ用のカスタムエージェントを作成して使いました。** ハイ コントラストとライトモードの切り替えを追加しました。
- **Copilot agents ページを Mission control として使いました。** 作業中のアクセシビリティ セッションを監視し、指示を追加しました。
- **cloud agent のプルリクエストをレビューして改善しました。** `@copilot` を指定して変更を依頼し、ワークフローを承認しました。

## レビューと次のステップ

cloud agent ハーネスを完了しました。ほかの環境で Copilot を学ぶには、次のハーネスも確認してください。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE で Copilot Chat のエージェントモードと MCP 統合を確認します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot モード、エージェント スキル、QA カスタムエージェント、Playwright MCP、Agent Merge、cloud agent に戻る `/delegate` の任意のブリッジを使って、ターミナルから 2 つの変更をレビューして提供します。

自分のリポジトリでは、次のアイデアも試せます。

- リファクタリングやテスト カバレッジの issue を cloud agent に割り当てる
- 別の分野向けのカスタムエージェントを作成する
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定する

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
