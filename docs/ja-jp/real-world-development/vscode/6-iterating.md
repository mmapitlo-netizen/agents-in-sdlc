---
title: "演習 6 - GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← 前のレッスン: エージェントの監視と管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善に関するいくつかのタスクで GitHub Copilot と作業しました。Agent mode でクライアントとサーバーにまたがるフィルタリングを追加し、Playwright MCP サーバーでブラウザーから動作を手動テストしました。その後、custom agent でアクセシビリティ機能（高コントラストとライト モードの切り替え）を実装し、作業中のセッションに追加の指示を出して対応範囲を広げました。ここでは、ローカルの変更を公開し、チームと同じようにレビューします。

### シナリオ

生成 AI を利用しても、ソフトウェア設計と DevOps の基本は変わりません。Copilot が作成したものにも、実際のレビュー サイクルが必要です。codespace からアクセシビリティの変更を push し、プル リクエストを作成して、チームにレビューしてもらう前に差分を確認しましょう。

## アクセシビリティ機能を公開する

[演習 4][exercise-4]と[演習 5][exercise-5]でアクセシビリティ custom agent を使って実装した高コントラストとライト モードの toggle は、codespace に commit 済みです。ブランチを push して PR を作成し、チームにレビューしてもらいます。

1. codespace に戻ります。
2. VS Code で **Source Control** ビューを開きます。
3. アクセシビリティの変更が commit 済みであることを確認します。演習 5 の未 commit 変更がある場合は、stage して、`Add high-contrast and light-mode toggles` などの内容を説明するメッセージで commit します。
4. **Publish Branch** を選択してブランチを公開します（または **...** メニューから **Push** を選択します）。
5. VS Code から github.com で新しいブランチを開くように求められた場合は、プロンプトを受け入れます。あるいは、手動でリポジトリに移動して、ブランチのバナーから **Compare & pull request** を選択します。
6. 明確なタイトル（例: `Add high-contrast and light-mode toggles`）を設定し、行った変更とその理由を短く説明します。
7. **Create pull request** を選択します。
8. PR を開いたら、**Files changed** タブを選択し、変更全体をレビューします。特に次の点を確認します。
   - モード切り替え用の UI toggle component。
   - ユーザー設定の保持に local storage を使っていること。
   - 高コントラストとライト モードの CSS またはスタイルの変更。
   - アクセシビリティ属性（ARIA label、キーボード操作など）。
   - モード切り替えを管理する JavaScript/TypeScript code。
9. **Conversation** タブに戻ります。
10. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

    ![ワークフローを承認して実行する画面](../../../_images/shared-approve-workflows.png)

11. ワークフローが完了するのを待ちます。問題がなければ、すべて成功します。

> [!TIP]
> アクセシビリティの変更について別の意見が必要ですか。PR のコメントで `@copilot` をタグ付けし、「この PR に追加の WCAG の問題がないかレビューしてください」や「キーボード操作の改善を提案してください」などと依頼します。Copilot はコメントに対応する新しいセッションを開始します。

## 省略可能な演習 - ローカルで試し続ける

IDE で agent と反復的に作業するには、実際に繰り返し試すことが大切です。VS Code で実行できる追加セッションのアイデアを紹介します。

- ゲーム詳細ページに、支援に関心のある人向けのフォームを追加します。
- ゲーム一覧ページにページネーションを実装します。
- `src/lib/` のデータ アクセス helper に入力検証とエラー処理を追加します。
- アクセシビリティ agent の対応範囲を広げます。たとえば、サイト全体でキーボード フォーカスの順序を監査します。

## まとめ

おめでとうございます。VS Code ハーネスを完了しました。このラボでは、次のことを行いました。

- **Playwright MCP で機能を手動テストしました。** Playwright MCP サーバーを追加し、PR を作成する前に Copilot にブラウザーを操作させてフィルタリング機能を確認しました。
- **Agent mode でスタック全体の変更を調整しました。** 1 つのセッションで、クライアント、サーバー、test にまたがるフィルタリング機能を追加しました。
- **Custom agent を使いました。** Agent picker からアクセシビリティ向け custom agent を選び、高コントラスト モードを実装する様子を確認しました。
- **Agent session を管理して方向付けしました。** 提案された変更をインラインでレビューし、必要なものを受け入れ、ライト モードを追加する follow-up prompt でセッションを拡張しました。
- **Pull request で作業を完了しました。** ローカルの変更を公開し、チームと同じようにすべてをレビューしました。

## 振り返りと次のステップ

これで必須の VS Code ハーネスは完了です。ここでワークショップを終えてもかまいません。

Copilot の agent 機能をさらに学びたい場合は、ほかのハーネスで異なる環境から関連するシナリオに取り組めます。

- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot モード、skill、QA custom agent、Playwright MCP、Agent Merge、コンテキストを保った引き継ぎを使い、ターミナルからレビュー済みの変更を 2 つ届けます。
- ☁️ **[Cloud agent ハーネス](../../cloud/)** — Issue を cloud agent に割り当て、agents page でセッションを監視し、プル リクエストを非同期で改善します。

ここで始めた作業をさらに発展させることもできます。[awesome-copilot][awesome-copilot] には、自分のプロジェクトに応用できる instruction file、custom agent、skill が豊富にあります。

省略可能な拡張演習の[省略可能: Foundry を組み込む][exercise-7]では、VS Code と Microsoft Foundry Toolkit を使ってモデルを準備し、Backer Concierge をデプロイしてサイトに接続します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot Chat in VS Code][copilot-chat-vscode]
- [Agent mode の使用][agent-mode]

---

| [← 前のレッスン: エージェントの監視と管理][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
