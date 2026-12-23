---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリの小さな更新でも、複数の file の変更や test の実行が必要になることがあります。必要な file を探し、変更し、test を実行して問題を修正し、見落とした file を見つけて再度変更する、という作業が続きます。

ここで役立つのが Copilot Agent Mode です。

Copilot Agent Mode は IDE 内でより自律的に作業します。既存のプロジェクト構造を調べ、必要な変更を行い、test などのタスクを実行し、見つかった問題を自動的に修正します。Agent Mode を使ってサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる利用体験を提供します。Agent mode は IDE 内で作業するため、すばやいフィードバックと対話が可能です。Cloud agent はチームの一員のように非同期で作業し、Issue やプル リクエストを通じて連携します。

この演習では、次のことを学びます。

- Copilot Agent Mode がプロジェクトを調査し、関連する file を見つけて、複数の file にまたがる変更を行う方法。
- GitHub Copilot Agent Mode で UI とデータ レイヤーの両方に機能を実装する方法。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更と test をレビューする方法。

## シナリオ

ゲームの一覧が増えてきたので、ユーザーがカテゴリやパブリッシャーで絞り込めるようにします。前の演習で publishers helper を追加しました。残りのデータ レイヤー、UI、test の作業を Copilot Agent Mode で完了します。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の Web サイトを確認し、現在の機能を把握しましょう。

この Web サイトは、開発者をテーマにしたボード ゲームのクラウドファンディング プラットフォームです。ゲーム一覧と詳細を表示します。単一の Astro app で、ビルド時にページを静的 HTML として生成します。ページは frontmatter 内で Drizzle ORM を通じてローカル SQLite データベースに直接問い合わせます。別のバックエンド API やクライアント側 UI framework はありません。再利用可能なデータ アクセス helper は `src/lib/` に置き、操作性は標準 DOM API を使う小さな Astro `<script>` で追加します。

### Web サイトを起動する

`npm run dev` task で Astro dev server を起動します。

1. codespace に戻ります。前の演習の後、`main` に戻っているはずです。
2. <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押して、Codespace で新しいターミナルを開きます。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro dev server の準備ができると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` のブラウザー ウィンドウを開くか確認するダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルに表示された Astro server のアドレス `http://localhost:4321` を、<kbd>Command</kbd>（Mac）または <kbd>Ctrl</kbd>（Windows/Linux）を押しながら選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost URL のリンクを選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Web server を実行している Codespace へのプライベート トンネルです。

### Web サイトを確認する

Web サイトを起動したら、機能を確認します。主なページは次のとおりです。

- **Home Page**: タイトル、画像、説明を含むボード ゲームの一覧を表示します。
- **Game Details Page**: ゲームを選択すると、そのタイトル、説明、パブリッシャー、カテゴリなどの詳細を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習ごとに異なるため、必要な箇所で説明します。

Web サイトの初期実装は動作しますが、さらに機能を追加します。まずバックログを確認しましょう。テンプレートからプロジェクトを作成すると Issue のバックログも自動的に用意されます。GitHub Copilot に内容を表示するよう依頼します。

1. Chat ビューの agent picker で **Agent** を選択します。Agent は複数の file にまたがる変更を自律的に計画・実装し、ターミナル コマンドを実行して tool を呼び出します。

   ![Chat ビューの agent picker を示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨しているわけではありません。ワークショップの作成時に Claude Sonnet 4.5 を使ったため、手順に含めています。コードの提案が比較的一貫し、よい体験になることを期待していますが、LLM は確率的に動作するため、提案が説明と異なる場合があります。これは正常な動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が異なる MCP command を使う場合がありますが、タスク自体は完了できるはずです。

3. 次の prompt を Copilot に送信して、Issue のバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、Issue 一覧を取得する command を実行します。
5. 生成された Issue の一覧を確認します。

Copilot は、ユーザーに最も役立つと考える項目を優先順位付けしています。

## Instruction file を確認する

Agent にコードを生成させる前に、Copilot にコンテキストを与える instruction file を確認します。Web サイトへの機能追加方法が記載された [user interface（UI）instruction file](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) を使います。

1. codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加のガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要
   - component 設計、テスト可能性、アクセシビリティの原則
   - file 種別ごとの instruction file へのリンク（Astro、Tailwind CSS、Drizzle など）

> [!TIP]
> Instruction file から、別の instruction file やプロジェクト内の file を参照できます。パスは instruction file の場所からの相対パスです。これにより、再利用、複雑なガイダンスの分割、例やテンプレートの提示ができます。

## フィルタリング機能を実装する

フィルタリングを完成させるには、少なくとも 3 つの変更が必要です。

- データ レイヤー（`src/lib/`）の残りのフィルタリング ロジックを追加または調整します。
- フィルタリングの動作を確認する test を追加または更新します。
- ゲーム一覧ページにフィルタリング UI を追加します。

コードベースにマージする前に、test を実行して成功を確認する必要があります。Copilot Agent Mode にこれらの作業を依頼します。

1. Copilot との現在の会話を続けるか、**New Chat** を選んで新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択し、instruction file を追加します。

   ![UI instruction file を選択する例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューの agent picker で **Agent** が選択されていることを確認します。

   ![Chat ビューの agent picker を示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. バックログの関連 Issue に基づいて機能を実装するよう、次の prompt を送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査して機能に関連する file を見つけ、データ レイヤー helper、UI、test を変更して test を実行する様子を確認します。

   ![Copilot がプロジェクトの file を調査する様子を示すスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトを調査し、file を変更して test を実行します。タスクやコードベースの複雑さによっては数分かかります。処理中にコード エディターで **Keep** と **Undo** が表示される場合があります。作業が終わると、すべての変更に対して選択肢が表示されます。作業中に選択する必要はありません。

7. Copilot が求めたら **Continue** を選択して test を実行します。

   ![Copilot Chat ペインで test の実行確認が表示された画面](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理中に一時停止したり test が失敗したりすることがあります。問題ありません。Copilot はタスクを完了し、エラーが見つからなくなるまでコード生成と test を繰り返します。

   ![Copilot Agent Mode の会話が完了した画面](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot やほかの AI tool が生成したコードは、必ずレビューしてください。

10. Web サイトを開いたブラウザーに戻り、新しい機能を試します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って、Tailspin Toys の Web サイトに機能を追加する方法を確認しました。次のことを学びました。

- GitHub Copilot Agent Mode で UI とデータ レイヤーの両方に機能を実装できます。
- Copilot Agent Mode はプロジェクトを調査し、関連する file を見つけて、複数の file にまたがる変更を行えます。
- コードベースにマージする前に、生成された変更と test をレビューします。

次は、[Playwright MCP サーバーで機能をテスト][next-lesson]し、PR を作成します。

### 追加の探索演習 - ページネーションを実装する

ゲーム一覧が増えてきたら、ページネーションが必要になります。この演習で学んだことを使い、Copilot にページネーションを実装するよう依頼します。次の点を検討してください。

- 既存の instruction file を使うなど、既存のベスト プラクティスに従います。
- ユーザーがページ サイズを選べるようにするか、値を固定するかを検討します。
- 希望する実装に必要なガイダンスを prompt に含めます。
- Copilot にコンテキストを与えて変更を依頼し、反復が必要な場合があります。これは Copilot と作業する通常の流れです。

## リソース

- [Copilot の ask、edit、agent mode: 機能と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
