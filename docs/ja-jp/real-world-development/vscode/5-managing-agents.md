---
title: "演習 5 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、ユーザー体験を改善して機能を追加する 3 つのタスクを Copilot cloud agent に依頼しました。Cloud agent は非同期かつ自律的に作業しますが、進行中のタスクを監視することも重要です。

GitHub.com の [agents page][agents-page]など、cloud agent に割り当てたタスクを管理する tool は複数あります。この mission control では、オープンなプル リクエスト（PR）を持つ agent task をすべて確認できます。実行内容を調べ、進行中のセッションに追加の指示を出すこともできます。

このレッスンでは、次のことを行います。

- agents page で cloud agent のタスクを監視します。
- 進行中のセッションに追加機能を依頼します。

## シナリオ

高コントラスト モードの作成を agent に依頼した後、チームはライト モードも追加するとよいと気づきました。サイトのスタイルと切り替え機能を更新する作業はすでに進行中なので、同じ作業に含めるのが合理的です。高コントラストに加えてライト モードも実装されるよう、agent の作業に追加の指示を出します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認します。

1. [Copilot agents page](https://github.com/copilot/agents) に移動します。
2. メイン ペインと左ペインのタスク一覧を確認します。割り当てた次のタスクが表示されます。
   - コードベースのドキュメント更新。
   - ゲーム変更用 API の生成。
   - Web サイトへの高コントラスト モードの追加。
3. 実行中の task を 1 つ選択し、Copilot が行った操作を確認します。次のような操作が含まれる場合があります。
   - リポジトリからコードを checkout する。
   - Copilot の作業環境を作成する。
   - MCP サーバーを設定する。
   - 割り当てられたタスクを完了するための作業を行う。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示されるプル リクエスト（PR）ペインも確認します。ここでは、監視中の PR と変更された file を確認できます。

## Cloud agent に追加の指示を出す

進行中のタスクを確認できたので、高コントラスト モードの作業中にライト モードも追加するよう Copilot に依頼します。

1. 高コントラスト モードの追加を示すセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状態によって異なります。

   ![mission control に表示されるアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セッションが数分間進むのを待ちます。セットアップが完了し、作業が始まると、メッセージが表示されます。
3. **Steer active session while Copilot is working** ダイアログに次の prompt を入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Copilot が作業中の agent task と、Steer active session while Copilot is working ダイアログを示すスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押して prompt を送信します。
5. Copilot が prompt を受け取り、作業計画に追加したことを確認します。

## Copilot に作業を続けてもらう

先ほどと同じように、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業中だった手順を終えると、新しい依頼を作業の流れに反映します。

この作業にも数分かかります。その間に、これまでに学んだことを振り返ってみましょう。

## まとめと次のステップ

このレッスンでは、Copilot agents page を使って cloud agent のタスクを監視・誘導しました。Mission control では、実行中および完了したタスクを追跡し、作業内容を確認し、進行中のタスクの範囲を変更したりガイダンスを追加したりできます。

次のことを行いました。

- Mission control と agents page で cloud agent のタスクを監視しました。
- 進行中のセッションに追加機能を依頼しました。

Copilot がアクセシビリティ機能を実装している間に、次は [Copilot が作成したプル リクエストを改善][next-lesson]します。

## リソース

- [Copilot agents page][agents-page]
- [Custom agent について][custom-agents]

---

| [← 前のレッスン: Custom agents][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
