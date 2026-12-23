---
title: "レッスン 7 - QA agent を作成して使う"
description: "Issue の要件、quality-checks skill、Playwright MCP を組み合わせた QA custom agent を作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

これまでに `quality-checks` skill で自動チェックを実行し、Playwright MCP でブラウザーからフィルタリング機能を確認しました。次は、この機能を組み合わせ、明確な QA プロセスを定義した custom agent を作成します。

このレッスンでは、次のことを行います。

- custom agent が instruction、skill、MCP tool と連携する方法を確認します。
- 再利用可能な品質保証プロファイルを作成して確認します。
- QA agent を選択し、フィルタリング Issue に照らして報告内容をレビューします。

## シナリオ

Tailspin Toys では、プル リクエスト（PR）を作成する前に、要件、コード品質、自動チェック、test coverage、ブラウザー上の動作を一貫して確認したいと考えています。Custom agent を使うと、QA プロセスを調整し、再利用できるレポートを作成できます。

## Custom agent とは

Custom agent は、Markdown プロファイルで定義する Copilot の特化バージョンです。プロファイルにはエージェントの目的、instruction、利用可能な tool を記載します。このワークショップでは `.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

ここまでに使ったカスタマイズには、それぞれ異なる役割があります。リポジトリの instruction はチームの標準を説明し、`quality-checks` skill は繰り返し実行できるチェックをまとめ、Playwright MCP はブラウザー tool を提供します。QA プロファイルは、これらの機能を要件の確認と報告にどう使うかを Copilot に伝えます。既存の機能を置き換えるものではなく、別の会話も必要ありません。

## QA プロファイルを作成する

機能の PR を開く前に、再利用可能な QA プロファイルを Copilot に作成してもらいます。プロファイルには QA が行うチェックと、従うべき境界の両方を定義します。

1. Codespace に戻り、フィルタリングの会話が Interactive モードであることを確認します。
2. default agent に、次の custom agent を作成するよう依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しい agent を使う前に、意図した QA ワークフローと境界がプロファイルに含まれていることを確認します。検証だけを依頼しているのに、機能を変更するような不完全または広範すぎる agent を防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須です。`name` は省略できますが、設定すると agent の表示名が明確になります。
3. プロファイルの instruction を読み、QA が要件を起点とし、リポジトリの instruction に従い、`quality-checks` skill と Playwright MCP を使うことを確認します。
4. QA が根拠を示し、実装コードの変更前に確認を求め、変更を commit したり PR を開いたりしないことを確認します。
5. 必要な役割や制約が不足していたら、先に default agent に修正を依頼します。

## Issue を基に QA を実行する

Copilot CLI は会話の開始時にプロジェクトの agent を読み込みます。プロファイルを作成したら同じフィルタリングの会話を再開し、QA を選択します。これにより、Issue と計画の決定事項をコンテキストとして利用できます。

1. 次の prompt で agent を有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Agent を作成した直後は、利用可能な agent の一覧に表示されない場合があります。その場合も、上記のコマンドで有効にできます。

2. 次の prompt で、機能のレビューを QA agent に依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA agent が作業を開始します。
4. 作業が完了したら、レポートを確認します。

## まとめと次のステップ

再利用可能な専門的な役割をワークフローに加え、結果を確認しました。このレッスンでは、次のことを行いました。

- custom agent が instruction、skill、MCP tool と連携する方法を確認しました。
- 再利用可能な品質保証プロファイルを作成して確認しました。
- QA agent を選択し、フィルタリング Issue に対する報告内容をレビューしました。

実装、skill の更新、QA プロファイル、test、検証レポートの準備ができました。次は、これらを[機能 PR にまとめ、Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用の custom agent を作成する][create-agents]
- [Custom agent の構成][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
