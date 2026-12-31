---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連のワークフローで GitHub Copilot CLI を使いました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトと用意されたフィルター機能の issue を確認しました。
- 星評価を追加し、ポート転送したブラウザーで結果をレビューし、最初のプルリクエスト (PR) を手動でマージしました。
- フィルター機能の issue から始め、Plan モードで方針を決め、Autopilot モードで構築し、Interactive モードでレビューしました。
- カスタム指示でエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズして単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルター機能を確認しました。
- 品質保証 (QA) カスタムエージェントを作成して選択し、要件、カバレッジ、スキルの結果、ブラウザーでの検証結果を評価しました。
- フィルター機能全体をレビューし、その PR に Agent Merge を許可しました。
- コンテキスト、モデル、共有、cloud agent への任意の委任に使うスラッシュ コマンドを確認しました。

## 提出した変更

このワークショップでは、更新済みの `main` から作成した別々のブランチで、2 つの PR を作成します。

1. **星評価**: ゲーム カードに既存の `starRating` と、評価がない場合の明示的な表示を追加します。
2. **フィルター機能と品質ワークフロー**: フィルター機能を実装し、指示を更新して機能に適用し、`quality-checks` の報告形式をカスタマイズし、QA プロファイルを作成して関連するテストを追加します。

フィルター機能の計画から PR 作成までは、同じ会話とブランチを使います。ワークショップを簡略化するため、これらの作業を 1 つの PR にまとめました。

## さまざまな検証方法

自動テスト、自分で行うブラウザー確認、MCP を通じた Copilot のブラウザー操作という複数の方法でコードを確認しました。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA は、PR 作成前に要件とテスト カバレッジの確認にこれらの結果をまとめました。

追加のテストは、実際に不足しているカバレッジを補うものにします。QA の実行で新しいテストが不要と判断される場合もあります。変更を承認する前に、コードと検証結果を確認してください。変更後は、関連する検証結果を更新します。

## ベスト プラクティス

Copilot に提供するコンテキストとツールが、作業内容を左右します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを構成しました。これらのカスタマイズを会話間で再利用し、チームのニーズに合わせて調整できます。指示は標準を、スキルは繰り返し行うタスクを、カスタムエージェントは専門的な役割を、MCP サーバーは外部ツールとの接続を定義します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選びます。構築前の計画には **Plan**、範囲を絞った変更を確認しながら進めるには **Interactive**、明確に定義されたタスクには **Autopilot** を使います。定型的な変更には高速なモデル、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同じくらいコンテキストも重要です。何を、なぜ、どのように構築するかを明確に説明すると、出力の質が大きく変わります。

## さらに確認する

コア ワークフローは完了しました。Copilot CLI の次の機能も確認できます。

- `/review` を使い、コードレビュー エージェントに変更の分析を依頼します。
- `/rubber-duck` を使って問題を整理し、別の視点から意見を得ます。
- `/fleet` を使って独立したサブタスクを並行して進めます。
- `/worktree` を使って別の作業を分離します。
- `/delegate` を使って Copilot cloud agent にタスクを送信します。

## 次のステップ

ツールを上達させるには、実際に使い続けることが大切です。プロダクション コード、個人のコード、長年作ろうと思っていた小さなアプリなどで試してください。学んだことをチームと共有し、チームからも学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張する場合は、省略可能な [Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境での手順を比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のカスタマイズ][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
