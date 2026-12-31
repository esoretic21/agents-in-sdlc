---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースを確認し、クイックチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェント主導の開発に使うデスクトップ アプリケーションです。GitHub Copilot CLI を基盤とし、GitHub とネイティブに統合されているため、リポジトリ、ブランチ、CI パイプラインをすぐに利用できます。自分だけですべての作業を行うのではなく、分離された各自のワークスペースで複数のエージェントを並行して指揮し、繰り返し作業を自動化するワークフロー向けに設計されています。Node.js をインストールし、プロジェクトのコピーを用意できたので、アプリをインストールしてリポジトリを接続します。

このレッスンでは、次のことを行います。

- GitHub Copilot app をインストールしてサインインします。
- GitHub リポジトリからプロジェクトをアプリに追加します。
- テンプレートで作成されたバックログを含め、ワークスペースを確認します。
- クイックチャットを試して、アプリについて質問します。

## シナリオ

チームは、増え続けるバックログに対応するために AI エージェントを導入しています。Copilot app では、issue の選択、エージェントの実行、変更のレビュー、プルリクエストのマージを一か所から行えます。このレッスンでは、アプリをインストールして接続し、プロジェクトについての会話を始められるようにします。

> [!NOTE]
> Copilot Free、Copilot Student、またはいずれかの有料プラン (Pro、Pro+、Business、Enterprise) が必要です。Copilot Business または Copilot Enterprise では、管理者が **GitHub Copilot app** ポリシーを有効にする必要があります。

## GitHub Copilot app をインストールして構成する

GitHub Copilot app を使うには、最初にアプリをインストールします。Windows、macOS、Linux 向けのバージョンが用意されています。アプリをインストールして認証し、Tailspin Toys リポジトリを追加しましょう。

1. ブラウザーで [GitHub Copilot app のランディング ページ][download-app]を開きます。
2. 使用するプラットフォーム向けのアプリをダウンロードし、ページに記載された手順に従ってインストールします。
3. インストール後にアプリを開きます。
4. **Sign in to GitHub** を選択し、GitHub.com または GHE.com のアカウントでサインインします。データ所在地に対応した GitHub Enterprise Cloud を使用している場合は、**GitHub Enterprise Cloud** を選択し、求められたら `*.ghe.com` のホスト名を入力します。

   GitHub Enterprise Server を使用している場合は、まずクラウド アカウントでオンボーディングを完了します。その後、**Settings** を開き、**Accounts**、**Add account**、**GitHub Enterprise Server** の順に選択します。[Enterprise Server のサインイン ガイド][ghes-sign-in]に従って、ブラウザーでアプリを認証してください。

5. オンボーディング中にリポジトリの選択が表示されたら、テンプレートから作成した Tailspin Toys リポジトリを選択します。リポジトリの選択を省略し、オンボーディングの後で追加することもできます。
6. テーマを選択し、オンボーディングを完了します。
7. サイドバーの **Sessions** の下にリポジトリがあることを確認します。すでに表示されている場合は、再度追加する必要はありません。
8. まだリポジトリを接続していない場合は、**Sessions** の横にある **+** を選択して新しいセッションを作成し、**Add GitHub repository** を選択します。前提条件のレッスンで控えた所有者名とリポジトリ名を使います。
9. サイドバーにリポジトリが表示されたことを確認します。ここで使用するレイアウトでは、`tailspin-toys` などのリポジトリ フォルダーが **Sessions** の下にまとめられ、その下に個々のセッションが表示されます。

## ワークスペースを確認する

プロジェクトを接続したら、アプリの使い方を確認します。サイドバーは次の領域で構成されています。

- **New** - Copilot との新しいチャット セッションを開始します。
- **Pull requests** - アプリの GitHub ネイティブ統合でプルリクエストを表示します。アプリを離れずに PR の閲覧と絞り込み、CI の状態確認、レビューを行えます。
- **Issues** - issue の閲覧と絞り込み、issue からのセッション開始ができます。
- **Automations** - スケジュールまたはオンデマンドで実行する、保存済みのエージェント タスクです。やることリストの管理、定期的なプロジェクトの保守など、時間のかかる作業を任せるのに役立ちます。振り返りでは次のステップとして紹介します。このワークショップの演習ではありません。
- **Customize** - MCP サーバー、プラグイン、スキルなどを追加して Copilot app を拡張します。後で Playwright MCP を設定するときに使います。
- **Chats** - ブランチや専用のワークスペースが不要な質問やブレインストーミング向けの簡単な会話です。初めてチャットを開始すると表示されます。見えない場合は、**Sessions** の横にある **+** を選択して最初のチャットを始めます。
- **Sessions** - リポジトリ フォルダーとエージェントのセッションをまとめます。`tailspin-toys` などのリポジトリ名を選ぶと、リポジトリ ビューを開けます。その下のセッションを選ぶと、会話に戻れます。各セッションは分離された独自のワークスペースで実行されるため、変更を競合させずに複数のセッションを実行できます。星評価の追加で最初のセッションを開始します。

ワークショップを進めながら、ワークスペースの使い方を学びます。

> [!TIP]
> 迷ったときは Copilot に質問してください。操作方法や機能について尋ねると、案内してくれます。

### 用意されたバックログを確認する

ほとんどのプロジェクトにはバックログがあります。Tailspin Toys も例外ではありません。テンプレートの作成時に用意されたバックログを確認しましょう。

1. サイドバーの **Sessions** で、個々のセッションではなく Tailspin Toys のリポジトリ フォルダーを選択します。次に、リポジトリの上部ナビゲーションで **Issues** を選択します。
2. issue 番号を決めつけず、次のタイトルを探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. issue を選択して詳細を読みます。各 issue からエージェント セッションを開始できます。最初の小さな変更を終えた後、フィルター機能の issue から作業を開始します。

> [!NOTE]
> **Issues** と **Pull requests** の一覧には、Copilot app に追加したリポジトリの項目だけが自動的に表示されます。ほかのリポジトリの作業項目を表示するには、そのリポジトリもアプリに追加してください。

## クイックチャットを試す

アプリに慣れるため、アプリ自体について質問してみましょう。**クイックチャット**ではブランチや worktree を作らずに質問やブレインストーミングができるため、セッションを必要としない簡単な質問に適しています。

1. サイドバーの **Chats** の横にある **+** を選択して新しいチャットを開きます。**Chats** がまだ表示されない場合は、**Sessions** の横にある **+** を選択して最初のチャットを開始します。その後 **Chats** が表示されます。
2. アプリのセッションの仕組みについて質問します。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで応答を読みます。各セッションは独立した Git worktree で実行されるため、変更を競合させずに複数のエージェントを並行して実行できます。会話は続けることも、いつでも新しく始めることもできます。

## まとめと次のステップ

GitHub Copilot app をインストールし、プロジェクトを接続して、ワークスペースを確認しました。次のことを学びました。

- アプリをインストールして GitHub にサインインする方法
- GitHub リポジトリからプロジェクトを追加する方法
- ワークスペースを確認し、**Issues** で用意されたバックログを見つける方法
- クイックチャットでその場限りの質問をする方法

次に[最初のエージェント セッションを開始し][next-lesson]、ゲーム カードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app の概要][getting-started]
- [GitHub Copilot app でエージェント セッションを操作する][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
