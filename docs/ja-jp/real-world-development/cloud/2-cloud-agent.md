---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom instructions][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどないでしょう。未解決のセキュリティ課題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能要望などがあります。GitHub Copilot cloud agent は、コードの更新や機能追加などのタスクを自律的に実行できます。作業が終わると、人間の開発者がレビューできる draft PR を作成します。手間のかかるタスクを任せることで、開発を加速し、より大きな課題に集中できます。

Copilot cloud agent を使って、次のことを学びます。

- コード生成環境をカスタマイズする。
- 操作を安全に行う。
- 範囲を明確にした Issue が重要であることを理解する。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には対処したい技術的負債があります。初期サイトを作成した開発者は、ドキュメントを十分に整備していません。まず、アプリケーションの export 関数に TSDoc doc comment を追加します。

さらに、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示し、閲覧を続けられるようにします。完成度の高い実装はまだ必要なく、UX の受け入れテストに使える状態にしたいと考えています。これは現在の課題ですが、より優先度の高い Issue もあります。

どちらも優先順位が下がりやすいタスクであり、Copilot cloud agent に任せるのに適しています。Cloud agent が非同期で作業している間、開発者は別の作業に取り組み、後から Copilot の変更をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)は、人間の開発者のようにバックグラウンドで作業できます。たとえば、[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)方法があります。割り当て後、Copilot は進行状況を追跡する draft pull request を作成し、環境を準備してタスクに取り組みます。作業中または完了後にセッションを確認できます。提案された解決策のレビュー準備ができると、プル リクエストで通知されます。

## 適切な範囲の instruction が重要な理由

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。単純に見える操作でも、詳しく見ると複雑な場合があります。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を明確にしてください。AI pair programmer として扱い、段階的に作業し、学び、試し、適宜調整します。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

## このリポジトリの custom instructions

前の演習では、custom instruction と Copilot への影響を確認しました。まだ `.github/copilot-instructions.md` を見ていない場合は、この機会に確認してください。Cloud agent に作業を割り当てる前に、このリポジトリに含まれる instruction file を読み取り専用で確認すると、後でその影響を把握できます。

GitHub の Web UI または起動中の codespace から、次の file を開きます。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript の規約と TSDoc doc comment の要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `**/*.test.ts` file に適用される `applyTo` frontmatter を確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てたら、作成された PR に TSDoc doc comment、TypeScript の規約、コメント header が含まれていることを確認します。後の演習で PR をレビューするときにも取り上げます。

## Copilot cloud agent の開発環境を設定する

誰が作業する場合でも、コードを作成するには通常、環境の準備やセットアップ script の実行が必要です。SWE のようにタスクに取り組む Copilot に作業を割り当てる場合も同じです。

Cloud agent は GitHub Actions の環境を使って作業します。`.github/workflows/copilot-setup-steps.yml` に設定した[専用のセットアップ workflow][setup-workflow]を作成すると、作業開始前に必要な開発 tool や依存関係を用意できます。ラボの手順と学習を支援するため、この workflow はあらかじめ設定されています。単一の Astro app に必要な Node.js、プロジェクト依存関係、end-to-end test 用ブラウザー、migration と seed 済みの SQLite データベースを準備します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 手順に必要な最小限の権限だけを設定します。Copilot は操作用の独自 token を使います。
    permissions:
      # セットアップ手順でリポジトリを clone する場合（依存関係のインストールなど）は contents: read が必要です。clone しない場合は、手順の完了後に Copilot が自動的に clone します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / app のセットアップ — Node.js（app は Astro + Drizzle/libSQL）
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

      # ローカル SQLite データベースを migration して seed し、build と test で利用できるようにします
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub workflow と似ていますが、重要な点が 2 つあります。

- `copilot-setup-steps` という単一の job があり、Copilot が PR に取り組む前に GitHub Actions で実行されます。
- `workflow_dispatch` trigger を使うと、リポジトリの **Actions** タブから手動で workflow を実行できます。Copilot が作業を始めるのを待たずに、workflow が成功するか確認できます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、古い情報しかなかったり、ドキュメント自体がなかったりするプロジェクトは少なくありません。こうした技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメントの作成を得意とするため、Copilot cloud agent に依頼するのに適したタスクです。後の演習で、作業結果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue の dialog を開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選択し、割り当て dialog を開きます。

   ![Issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成された PR を開きます。タイトルは `[WIP]: Code lacks documentation` のような内容です。新しい PR が一覧に表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後に、Copilot が todo list を作成したことを確認します。

> [!NOTE]
> Copilot の todo list が PR に表示されるまで数分かかる場合があります。Copilot は環境を準備し（先ほど確認した workflow を実行）、プロジェクトを分析して、最適な進め方を検討しています。

13. todo list と、Copilot が実行するタスクを確認します。
14. PR の timeline を下にスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot の session view](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するために、ブラウザーを更新する必要がある場合があります。

16. 実行中のセッションをスクロールして、Copilot がどのように問題を解決しているかを確認します。コードを調査して状態を理解し、計画を考えて判断し、コードを作成する様子を確認できます。

作業には数分かかります。Copilot cloud agent の主な目的は、作業を非同期で進め、開発者が別のタスクに集中できるようにすることです。この機能を使って、別のタスクも Copilot cloud agent に割り当て、その間にアプリケーションへ機能を追加する作業を始めましょう。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の大きな利点は、作業を分けられることです。デザイン チームが求める関連ゲームの表示は、それほど時間がかからないかもしれません。それでも、その時間を別の作業に使えます。Copilot cloud agent に依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue の dialog を開きます。
4. 空の template を使うため、**Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選択し、割り当て dialog を開きます。

   ![Issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Copilot が作業中であることを示す 👀 が Issue の最初のコメントに表示されます。

![Copilot が Issue の作業中であることを示す eyes emoji](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組んでいます。SWE と同じように作業するため、常に監視する必要はありません。完了後にレビューできます。次は custom agent の作成と使用を確認します。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents]について学びました。Cloud agent に Issue を割り当てると、非同期で作業できます。技術的負債への対応、新機能の作成、ある framework から別の framework へのコード移行などに利用できます。

次のことを確認しました。

- コード生成環境をカスタマイズする。
- 操作を安全に行う。
- 範囲を明確にした Issue が重要であることを理解する。
- Issue を Copilot に割り当てる。

Cloud agent がバックグラウンドで作業している間に、custom agent の作成と使用に進みます。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで確認した custom instruction も使えます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent setup workflow のベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: Custom agents →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
