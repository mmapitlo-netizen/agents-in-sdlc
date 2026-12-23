---
title: "演習 4 - Custom agents"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agent とは

GitHub Copilot の [custom agent][custom-agents-concept]を使うと、開発ワークフロー内の特定のタスクや分野に合わせて、特化した AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown file を置いて agent を定義し、目的に沿った instruction、ベスト プラクティス、コーディング パターン、専門知識を Copilot に提供します。チームの知識を再利用できる agent としてまとめられます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ agent、安全なコーディング プラクティスに従うセキュリティ agent、一貫した test パターンを保つテスト agent などです。

Custom agent は、プロジェクト内の `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` にある Markdown file で定義します。各 file には最低限 `name` と `description` を含む YAML frontmatter を記述し、その後に agent の動作、専門分野、instruction を定義する Markdown prompt を記載します。

### Custom agent と agent skill の違い

Custom agent と [agent skill][agent-skills-concept]には一部共通点があります。どちらも主に Markdown file で定義され、AI が作業を行う方法を説明します。簡単に区別すると、**custom agent は作業者、skill は tool** です。

Custom agent は独自のコンテキスト ウィンドウを持ち、作業の一部として skill や別の agent を調整します。このラボのアクセシビリティ custom agent は、ガイドラインに沿ってサイトをレビュー・更新します。その作業の中で、pull request ワークフローや test の実行・管理を行う skill を呼び出すこともできます。

> [!NOTE]
> Custom agent の作成に唯一の正解はありません。AI を使うほかの場面と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを利用できるようにしたいと考えています。最近のユーザー フィードバックでは、現在のダーク テーマは文字と背景のコントラストが不十分で、読みにくいと感じる人がいることが分かりました。このアクセシビリティ上の課題に対応するため、デザイン チームはユーザーがオン・オフを切り替えられる高コントラスト モードを求めています。

アクセシビリティは重要なため、できるだけ早く実装します。Custom agent に機能を生成させます。

この演習では、次のことを行います。

- 既存のアクセシビリティ custom agent を確認します。
- Copilot Chat でアクセシビリティ agent を使い、高コントラスト モードを実装します。

## アクセシビリティ custom agent を確認する

アクセシビリティ用の custom agent はすでに作成されています。Copilot をどのように導くかを理解するため、内容を確認しましょう。

codespace に戻り、アクセシビリティ custom agent file を確認します。まず、アクセシビリティ作業用の新しいブランチを `main` から作成します。Exercise 3 のフィルタリング PR とは分けておきます。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` field を含む YAML frontmatter を確認します。

> [!CAUTION]
> Custom agent には `name` と `description` を含む frontmatter が必要です。

3. 続くセクションを読み、次の内容を確認します。
   - アクセシブルな Web サイトのコード生成で agent が担う基本的な役割。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある問題や間違い。

## Copilot Chat で custom agent を使う

VS Code の Copilot Chat ビュー下部にある agent picker には、`.github/agents` に定義された custom agent が表示されます。Custom agent を選ぶと、その agent の instruction と tool を使う会話を開始できます。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習ごとに異なるため、必要な箇所で説明します。

1. Chat ビューの agent picker で **Agent** がまだ選択されていない場合は選択します。

   ![Chat ビューの agent picker を示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. Chat ビュー下部の agent picker（現在の agent を表示。既定値は **default**）を選択します。
3. 利用可能な agent の一覧から **Accessibility agent** を選択します。
4. 次の prompt をアクセシビリティ agent に送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat がコードベースを調査し、変更を提案してプロジェクトの file に適用します。各編集は file path とレビュー可能な diff とともに chat に表示されます。
6. 編集が適用されると、**Files changed** の表示が更新され、agent が変更した file を確認できます。

> [!NOTE]
> 処理には数分かかることがあります。Copilot は実際にリポジトリを変更し、Astro component、CSS、関連 test などを編集します。

進行中の作業は次の演習でレビューし、agent に方向を示します。

## まとめと次のステップ

GitHub Copilot の [custom agent][custom-agents]は、特定のタスクや分野に特化した AI アシスタントです。チームの知識や標準を再利用可能な agent にまとめ、Copilot が作業を効率よく進められるようにします。

この演習では、次のことを確認しました。

- custom agent の定義方法。
- Copilot Chat の agent mode で custom agent を使う方法。

次は、agent の変更をレビューし、同じセッションにライト モードの切り替えを追加するよう依頼して、[作業を監視して方向付け][next-lesson]します。

## リソース

- [Custom agent について][custom-agents]
- [IDE で custom agent を作成する][creating-custom-agents-ide]
- [VS Code の custom agent][custom-agents-vscode]
- [Custom agent の構成][custom-agents-config]
- [awesome-copilot の custom agent][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
