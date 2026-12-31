---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの演習では、ユーザー体験の改善と機能追加を目的とする 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクは、GitHub.com の[エージェント ページ][agents-page]などから管理できます。この Mission control では、オープンなプルリクエスト (PR) を持つエージェントのタスクを確認できます。実行した操作を調べたり、進行中のセッションに指示を出したりできます。

このレッスンでは、次のことを行います。

- エージェント ページで cloud agent のタスクを監視します。
- セッションの進行中に追加機能を依頼します。

## シナリオ

高コントラスト モードを作成するようエージェントに依頼した後、チームはライトモードも追加するのにちょうどよいタイミングだと考えました。サイトのスタイルを更新して切り替え機能を追加しているところなので、ライトモードも含めることが理にかなっています。高コントラストに加えてライトモードを作成するようエージェントに指示します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左ペインに表示されたタスクの一覧を確認します。割り当てたタスクには、次のようなものがあります。
   - コードベースのドキュメントを更新する
   - ゲームを変更する API を生成する
   - Web サイトに高コントラスト モードを追加する
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。たとえば、リポジトリのチェックアウト、作業環境の作成、MCP サーバーのセットアップ、タスクを完了するための処理などがあります。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や選択したアプローチによって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。ここから PR と変更されたファイルを確認できます。

## cloud agent に指示を追加する

実行中のタスクを確認したので、高コントラスト モードの作業中にライトモードも追加するよう Copilot に依頼します。

1. 高コントラスト モードを追加しているセッションを選択します。Copilot が使用するタイトルや作業状況によって、正確な表示は異なります。

    ![Mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まったことが表示されるまで数分間待ちます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![cloud agent タスクの Steer active session while Copilot is working ダイアログを強調表示したスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に追加したことを確認します。

## Copilot の作業を待つ

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行中の手順が終わると、新しい依頼が作業に加わります。

処理には数分かかるため、待っている間にここまでに学んだことを振り返ります。

## まとめと次のステップ

Copilot cloud agent タスクを監視し、ガイドする中心的な場所である Copilot agents ページを確認しました。この Mission control では、実行中および完了済みのタスクを追跡し、進行中の作業を確認して、タスクの範囲を調整したり追加の指示を与えたりできます。

このレッスンでは、次のことを行いました。

- Mission control とエージェント ページで cloud agent のタスクを監視しました。
- 進行中のセッションに指示を追加し、機能の追加を依頼しました。

Copilot がアクセシビリティ機能を作成している間に、次は[Copilot が作成したプルリクエストを反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
