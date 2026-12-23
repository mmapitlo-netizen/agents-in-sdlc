---
title: "演習 3 - Custom agents"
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

Custom agent について、次のことを学びます。

- custom agent の定義方法。
- custom agent にタスクを割り当てる方法。

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを利用できるようにしたいと考えています。最近のユーザー フィードバックでは、現在のダーク テーマは文字と背景のコントラストが不十分で、読みにくいと感じる人がいることが分かりました。この課題に対応するため、デザイン チームはユーザーがオン・オフを切り替えられる高コントラスト モードを求めています。

アクセシビリティは重要なため、できるだけ早く実装します。Custom agent に機能を生成させます。

## アクセシビリティ custom agent を確認する

アクセシビリティ用の custom agent はすでに作成されています。Copilot をどのように導くかを理解するため、内容を確認しましょう。

codespace に戻り、アクセシビリティ custom agent file を確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` field を含む YAML frontmatter を確認します。

> [!CAUTION]
> Custom agent には `name` と `description` を含む frontmatter が必要です。

3. 続くセクションを読み、次の内容を確認します。
   - アクセシブルな Web サイトのコード生成で agent が担う基本的な役割。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある問題や間違い。

## Issue を作成して割り当てる

Mission control は、この環境の agent を管理する中心的な場所です。Copilot cloud agent にタスクを割り当て、進捗を監視し、追加の指示を出せます。まず、高コントラスト モードを作成するタスクを Copilot に割り当てます。

1. リポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue の dialog を開きます。
4. **Blank issue** を選択します。
5. **Title** に `Add high contrast mode to website` と入力します。
6. **Description** に次を入力します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当て dialog を開きます。
9. custom agent の一覧から **Accessibility agent** を選択します。

   ![Accessibility agent を選んだ cloud agent の割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot はバックグラウンドで作業を開始します。

## まとめと次のステップ

GitHub Copilot の [custom agent][custom-agents]は、特定のタスクや分野に特化した AI アシスタントです。チームの専門知識や標準を再利用可能な agent にまとめ、Copilot が作業を効率よく進められるようにします。

次のことを学びました。

- custom agent の定義方法。
- custom agent にタスクを割り当てる方法。

Copilot が高コントラスト モードを実装している間に、mission control から[agent のセッションを監視して方向付け][next-lesson]ます。

## リソース

- [Custom agent について][custom-agents]
- [組織で custom agent を使う準備をする][org-custom-agents]
- [Enterprise で custom agent を使う準備をする][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
