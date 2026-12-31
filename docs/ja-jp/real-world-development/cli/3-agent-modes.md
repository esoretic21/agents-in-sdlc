---
title: "レッスン 3 - エージェントモード: Plan と Autopilot"
description: "Plan で方針を決め、Autopilot で issue のフィルター機能を構築し、Interactive モードで結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

プロジェクトに小さな機能を追加するところから始めました。大きな変更には、より堅牢なプロセスが必要です。GitHub Copilot CLI は組織の既存の開発フローに合わせて作業できるため、適切なものを適切な方法で構築できます。このレッスンから、エージェント主導の開発プロセスに取り組みます。issue から新機能を実装し、コードの有効性と機能の動作を確認し、最後にプロジェクトへマージします。

> [!NOTE]
> 機能開発の各レッスンでは、同じ会話とブランチを引き続き使用します。通常はファイルの種類ごとに異なるブランチや PR を使いますが、ここでは中心となる概念に集中できるよう簡略化します。

このレッスンでは、次のことを行います。

- GitHub issue から Copilot の新しい会話を開始します。
- Plan モードで要件を定義します。
- Autopilot モードで新機能を実装します。
- コードをレビューします。
- ポート転送したブラウザーで機能を手動検証します。

この機能開発の後半では、リポジトリの指示を更新し、既存の `quality-checks` スキルをカスタマイズし、MCP による検証と QA エージェントを追加して、機能の PR を作成します。

## シナリオ

Tailspin Toys のカタログが増えてきたため、訪問者がカテゴリや発行元でゲームを絞り込めるようにします。バックログの issue には機能が記載されていますが、複数カテゴリを組み合わせる方法など、コーディング前に合意が必要な詳細があります。Plan モードで決定し、Autopilot に範囲を限定した実装を依頼します。

## 背景

AI コーディング エージェントを開発フローに導入しても、基本は変わりません。むしろ重要性が高まります。多くの開発者は、次のような流れで作業します。

1. 作業内容を説明する issue を作成します。
2. 構築するものを計画します。
3. コードを作成してレビューします。
4. テストを実行してコードを検証します。
5. 新機能を手動で検証します。
6. プルリクエスト (PR) を作成します。
7. コードレビューと継続的インテグレーションが成功したら、コードをマージします。

> [!NOTE]
> 詳細な手順はチームや組織によって異なりますが、多くの場合、上記の流れを基本にしています。

標準的な方法で進めると、AI が生成したコードが要件を満たし、手作業で書いたコードと同じ検証プロセスを経ることを確認できます。

## 会話モード

**会話モード**は、エージェントの自律性の度合いを制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> を押すとモードを切り替えられます。

- **Interactive**: エージェントが変更を提案し、次の作業に進む前に入力を待ちます。
- **Plan**: エージェントが最初に計画を作成します。プロジェクト ファイルの編集は行いません。
- **Autopilot**: エージェントがコードを書き、テストを実行し、タスクが完了するまで自律的に反復します。

まず Plan モードで計画を確認してから、Autopilot で実装します。

## issue から開始する

フィルター機能の作業を始める前に、Codespace とターミナルを準備します。

1. Codespace に戻ります。停止している場合は再起動します。
2. 星評価の PR がマージされていることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押します。
4. `main` を更新してから、フィルター機能用のブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての issue を表示します。
8. 矢印キーで **Allow users to filter games by category and publisher** というタイトルの issue を選択します。
9. <kbd>C</kbd> を押して issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトの先頭に `#7` (または同様の番号) が表示されます。`#` を使うと、GitHub 上の issue やプルリクエスト (PR) をコンテキストに追加できます。

## フィルター機能を計画する

計画を立てると、機能を実装したりタスクを Copilot に依頼したりする前に、進め方を決められます。複雑な作業では、計画に時間をかけることをお勧めします。Plan モードに切り替えて、計画を作成するよう Copilot に依頼します。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan モードに切り替えます。プロンプトの下に **Plan** と表示されていることを確認します。
2. 先ほど追加した issue の後に、次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot はプロジェクトを調査して、適切なアプローチを判断し、計画を作成します。

3. フィルターの動作について質問された場合は、希望する方法に基づいて回答します。正解は 1 つではありません。
4. 計画が完成したら、<kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して展開します。
5. 計画全体を確認します。
6. 決定した内容と異なる箇所があれば、Copilot に修正を依頼します。

## Autopilot を承認する

計画を作成してレビューしたので、機能を実装します。Autopilot モードを使って Copilot に作業を任せます。

1. **Accept plan and build on autopilot (recommended)** またはインストール済みバージョンで同様の名前の選択肢を選びます。
2. プロンプトの下に **Autopilot** と表示されていることを確認します。
3. Copilot が計画に沿って反復し、コードを生成してテストを実行する様子を確認します。

> [!NOTE]
> 承認すると、すぐに実装が始まる場合があります。必ず計画を先に確認してください。依存関係がない、またはポートが競合していると Copilot が報告した場合は、チェックが完了したと判断する前に環境の問題を解決します。

## 実装をレビューして検証する

ほかのコードと同様、生成されたコードはマージする前にレビューします。コードを確認し、サイトを起動して問題がないか確かめます。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive モードに入ります。モード表示に **Plan** や **Autopilot** がないことを確認します。
2. `/diff` を入力し、フィルター機能とテストの変更を調べます。
3. 結果を issue と計画で決めた内容に照らし合わせます。
4. レビューが終わったら <kbd>Esc</kbd> を押して diff 表示を終了します。
5. プロジェクトのチェック結果を確認し、失敗があれば Copilot に解決を依頼します。

## 新機能を試す

コードが適切に見えても、実際に動作することを確認します。前と同じようにアプリを起動し、Codespaces の転送ポートから Web サイトを開きます。

1. 次のコマンドを使ってアプリを起動するよう Copilot に依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces でポート `4321` が使用可能と表示されたら、**Open in Browser** を選択します。
3. 計画で合意したカテゴリ、発行元、その組み合わせで絞り込みます。
4. リセットと該当結果がない場合の動作が、issue と決定した内容に合っていることを確認します。
5. Codespace に戻り、Copilot に起動した開発サーバーを停止するよう依頼します。

## まとめと次のステップ

会話モードを使い分けて、機能を構築しレビューしました。このレッスンでは、次のことを行いました。

- GitHub issue から Copilot の新しい会話を開始しました。
- Plan モードで要件を定義しました。
- Autopilot モードで機能を実装しました。
- コードをレビューしました。
- ポート転送したブラウザーで機能を手動検証しました。

次に、コードが指示に従って生成されるよう、[カスタム指示を使います][next-lesson]。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンド リファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
