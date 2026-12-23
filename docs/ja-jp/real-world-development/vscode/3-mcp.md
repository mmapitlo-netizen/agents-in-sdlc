---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: Custom agents →][next-lesson]

Agent mode でフィルタリング機能を作成しました。プル リクエストを開く前に、ブラウザーで実際に動くことを確認します。自分でアプリを操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーを操作させて機能をテストします。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol（MCP）とは何か、MCP サーバーが Copilot に tool を追加する方法を学びます。
- Playwright MCP サーバーを workspace に追加します。
- ブラウザーでフィルタリング機能を手動テストするよう Copilot に依頼します。
- ブランチを公開し、フィルタリング作業の PR を作成します。

## Model Context Protocol（MCP）とは

Agent mode は、エディターの外にある tool を使えると、さらに便利になります。Copilot が外部 tool を使うための標準的な方法が Model Context Protocol（MCP）です。

![agent mode の内部構造と、MCP サーバーや VS Code 拡張機能が提供する tool を含むコンテキスト、LLM、tool の連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)を使うと、AI agent は外部の tool やサービスと通信できます。外部の tool やサービスとリアルタイムにやり取りすることで、最新情報（resource）にアクセスし、代理で操作（tool）を実行できます。

これらの tool や resource には MCP サーバーを通じてアクセスします。MCP サーバーは AI agent と外部の tool やサービスをつなぎ、既存の API や npm package のようなローカル tool との通信を管理します。それぞれの MCP サーバーは、AI agent が利用できる異なる tool と resource のセットを提供します。

よく使われている MCP サーバーの例を紹介します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API にアクセスできます。AI agent は、新しいリポジトリの作成、既存リポジトリの更新、Issue やプル リクエストの管理などを実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化機能を提供します。AI agent は、Web ページへの移動、フォームへの入力、ボタンの選択などを行えます。

ほかにもさまざまな MCP サーバーがあり、異なる tool や resource を利用できます。GitHub は、エコシステム内で MCP サーバーを見つけやすくし、コントリビューションを促すために [MCP registry](https://github.com/mcp)を公開しています。

> [!CAUTION]
> セキュリティの観点では、MCP サーバーもプロジェクト内のほかの依存関係と同じように扱ってください。利用する前にソース コードを慎重に確認し、公開元を検証して、セキュリティ上の影響を検討します。信頼できる MCP サーバーだけを使い、機密性の高い resource や操作へのアクセスを許可する際は注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` は、この VS Code workspace で利用できる MCP サーバーを構成します。

1. codespace で `.vscode/mcp.json` を開きます。
2. 次のような `github` サーバーがすでに設定されています。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

`github` の設定はプロジェクト テンプレートに含まれています。そのため、前の演習で Copilot が Issue のバックログを読めました。これは[リモート GitHub MCP サーバー][remote-github-mcp-server]を使います。ローカルにインストールする必要はありません。VS Code は HTTP 経由で接続し、Copilot が初めて tool を使うときに GitHub で認証します。

## Playwright MCP サーバーを追加する

次に 2 つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot がブラウザーを操作できるため、機能をテストできます。

1. `.vscode/mcp.json` に `github` と並べて `playwright` の設定を追加し、次のようにします。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. file を保存します。

リモートの `github` サーバーとは異なり、`playwright` は **ローカル** サーバーです。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` flag は Playwright にブラウザーを画面表示なしで実行させます。画面を表示するデスクトップ環境がない codespace では、この設定が必要です。

> [!NOTE]
> Tailspin Toys プロジェクトは end-to-end test に Playwright をすでに使っているため、必要なブラウザーは通常インストール済みです。後で Copilot がブラウザーが見つからないと報告した場合は、`npx playwright install chromium` を実行して再試行します。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**必要に応じて起動**します。Copilot がサーバーの tool を初めて必要としたときに VS Code が起動し、サーバーを信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` 設定の上に **Start** 操作が表示されます。選択してサーバーを起動し、設定が正しいことを確認します。
2. VS Code からサーバーを信頼するか確認されたら、設定を確認して信頼することを選択し、サーバーを起動します。

手動で起動する必要はありません。省略した場合は、次の手順で Copilot が tool を必要としたときに VS Code が起動し、信頼を確認します。

## フィルタリング機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot が実際のブラウザーを操作できます。自分でアプリを操作して確認する代わりに、agent がページを開き、移動し、filter を適用して、その結果を読み取って要約します。会話を離れずに機能を確認できます。

Playwright MCP サーバーは、スクリーンショットではなくページの [accessibility tree][playwright-mcp-server]を使って動作します。つまり、agent は支援技術と同じように、ボタン、リンク、リスト項目などの構造化されラベル付けされた要素を扱います。簡単な機能確認が、アクセシビリティの基本確認にもなります。

サーバーを接続してアプリを起動したら、次の prompt で Copilot にフィルタリング機能を試してもらいます。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、各手順を実行して結果を報告します。Issue の受け入れ条件に照らし合わせて報告を確認します。想定外の動作があれば、追跡質問をしたり、PR を開く前にコードの修正を依頼したりします。

> [!NOTE]
> このテストには、`http://localhost:4321` で実行中のアプリが必要です。dev server を停止した場合は、prompt を送る前に再起動します。Copilot が初めて Playwright MCP サーバーを使うときは、ブラウザーのダウンロードが必要になる場合があります。ブラウザーが見つからないと報告されたら、`npx playwright install chromium` を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプル リクエストを作成する

機能が動作することを確認できたので、チームでレビューするために PR を作成します。まず `filtering-vscode` ブランチを公開します。

1. codespace の **Source Control** パネルに移動し、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更を stage します。
3. **Sparkle** ボタンを選択して commit message を生成します。

   ![変更内容を表示する Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリに push します。

## プル リクエストを作成する

PR は github.com や GitHub command-line interface（CLI）などで作成できます。ここでは GitHub Copilot に作成を依頼します。関連する Issue を見つけ、PR と関連付けられます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. agent picker で **Agent** が選択され、GitHub tool を使えることを確認します。
3. 次の prompt で PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、情報の取得と操作を許可します。GitHub tool を初めて使う場合は GitHub への認証を求められることがあります。画面の指示に従います。
5. Copilot が Issue を検索し、該当するものを見つけ、PR を作成することを確認します。
6. Copilot が生成したリンクを選択して PR を確認します。ただし、まだマージしないでください。

## まとめと次のステップ

この演習では、次のことを行いました。

- Model Context Protocol（MCP）とは何か、MCP サーバーが Copilot に tool を追加する方法を学びました。
- Playwright MCP サーバーを workspace に追加しました。
- ブラウザーでフィルタリング機能を手動テストするために使いました。
- ブランチを公開し、フィルタリング作業の PR を作成しました。

機能のテストに MCP サーバーを使いました。Copilot の拡張方法は MCP だけではありません。次は、アクセシビリティ レビューなどの作業を効率化する[custom agent][next-lesson]を作成します。

## リソース

- [MCP とは何か、なぜいま注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
