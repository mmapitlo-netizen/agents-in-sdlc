---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善と機能追加に関するいくつかのタスクで GitHub Copilot を使いました。コードへのドキュメント追加、デザイン チームが反復改善できる関連ゲーム機能の作成、高コントラストとライト モードの toggle を含むアクセシビリティ機能の実装を依頼しました。ここではコードの変更を確認し、必要に応じて Copilot にフィードバックを伝えて改善します。

### シナリオ

これまでに何度も確認したように、生成 AI を利用してもソフトウェア設計と DevOps の基本は変わりません。生成コードをレビューし、通常の DevOps プロセスに従います。チーム全体にレビューを依頼する前に、Copilot が作成したドキュメント、関連ゲーム機能、アクセシビリティ機能を確認しましょう。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は非同期かつ監視なしで作業するため、安全性を保つための制約があります。

- Copilot に許可されるのは、リポジトリへの読み取りアクセスと、コードを作成するために使うブランチ**のみ**への書き込みアクセスです。
- Cloud agent は GitHub Actions 内で実行され、作業用の独立した一時環境を作成します。
- GitHub Actions workflow を実行するには、人間の承認が必要です。
- MCP サーバーを含む[外部リソースへのアクセスは、既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

まず、Copilot cloud agent が作成した最初の PR（コードへのドキュメント追加）を確認します。github.com の標準 PR インターフェイスを使います。

> [!NOTE]
> PR を確認する際に、GitHub Copilot が firewall によってブロックされたという警告が表示される場合があります。これは**想定どおり**です。Copilot は、外部 MCP サーバーへの接続を含む外部リソースへのアクセスが既定で制限されています。必要に応じて、[Copilot cloud agent の firewall を設定または無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して PR の一覧を開きます。
3. **Add missing documentation** などのタイトルの PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。Copilot が作業を完了するまで待ちます。数分かかる場合があるため、休憩したり、これまでに学んだことを振り返ったりしてください。

4. PR の準備ができたら **Files changed** タブを選択して、変更をレビューします。

   ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しい TSDoc doc comment やその他のドキュメントを含む、更新されたコードを確認します。変更内容は状況によって異なります。Exercise 2 の最初に確認した custom instruction file による TSDoc doc comment、TypeScript 規約、コメント header に注目します。
6. 更新をレビューして問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. 承認待ちの workflow があることを示す表示を確認します。
8. workflow が承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR のチェック セクションで workflow が開始されたことを確認します。問題がなければ、単一 Astro app の project check が成功します。完了には数分かかる場合があります。

## GitHub Copilot に変更を依頼する

PR で Copilot と作業する際、やり取りは一方通行ではありません。チーム メンバーに依頼するのと同じように、PR やコードのインライン コメントで Copilot をタグ付けできます。Copilot はコメントを確認し、対応する新しいセッションを開始します。結果は非決定的なため、必ず使うべき文言はありません。次のような変更を依頼できます。

- 各コード file の先頭に、file の目的を簡潔に説明するコメント header を追加する。
- TypeScript と Astro file に TSDoc doc comment を追加する。
- Astro app の構造を説明する README を作成する。

1. **@copilot** を通常のユーザーと同じようにタグ付けし、生成されたドキュメントの変更をコメントで依頼します。上記の例や、コードベースに追加したいドキュメントの提案を使います。
2. **View Session** を選択し、Copilot が作業する様子を確認します。更新のために新しいセッションが始まります。
3. **Back to pull request** を選択すると PR に戻れます。

   ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、PR に新しい commit が追加されます。
5. **Files changed** タブを選択し、変更をレビューします。

納得できるまで反復できます。問題がなければ、draft PR をレビュー可能な状態に変更して `main` ブランチにマージします。

![PR をレビュー可能な状態に変更する画面](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue に対し、Copilot が作成した PR を確認します。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルの PR を選択します。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 更新を確認して問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. 承認待ちの workflow があることを示す表示を確認します。
7. workflow が承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. PR のチェック セクションで workflow が開始されたことを確認します。問題がなければ、単一 Astro app の project check が成功します。完了には数分かかる場合があります。
9. **省略可能:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動でテストできます。Codespace に移動してターミナルを開き、次のコマンドを実行します（`<branch-name>` は Copilot が作成したブランチ名に置き換えます。例: **copilot/fix-8**）。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot が関連ゲーム機能を実装しました。これまでと同じように、Copilot cloud agent に追加の変更を依頼できます。たとえば、表示する関連ゲームの数を調整したり、コメント header と TSDoc doc comment が追加されるよう依頼したりできます（この Issue は custom instruction を更新する**前**に割り当てたことを思い出してください）。ほかの PR と同様に **Conversation** タブでコメントすると、Copilot が確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ custom agent が実装した機能をレビューします。この PR には、Exercise 3 で依頼した高コントラスト モードと、Exercise 4 の mission control で追加依頼したライト モードが含まれるはずです。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルの PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。Copilot が完了するまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 次の点に注意して、実装を確認します。
   - モード切り替え用の UI toggle component。
   - ユーザー設定の保持に local storage を使っていること。
   - 高コントラストとライト モードの CSS またはスタイルの変更。
   - アクセシビリティ属性（ARIA label、キーボード操作など）。
   - モード切り替えを管理する JavaScript/TypeScript code。
6. 更新を確認して問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. 承認待ちの workflow があることを示す表示を確認します。
8. workflow が承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR のチェック セクションで workflow が開始されたことを確認します。問題がなければ、単一 Astro app の project check が成功します。完了には数分かかる場合があります。
10. **省略可能:** Codespace でこのブランチに切り替えて、アクセシビリティ機能を手動でテストできます。Codespace に移動してターミナルを開き、次のコマンドを実行します（`<branch-name>` は Copilot が作成したブランチ名に置き換えます）。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   その後、アプリケーションを起動してブラウザーで高コントラストとライト モードの toggle を試し、ページを再読み込みしても設定が保持されることを確認します。

アクセシビリティ custom agent は、アクセシビリティのベスト プラクティスに従って機能を実装するよう Copilot を導きました。問題や改善点があれば、前の PR と同じように `@copilot` をコメントに追加して変更を依頼できます。

## 省略可能な演習 — 委任を続ける

Cloud agent は、実際のバックログ作業を任せて別の作業に取り組めるときに役立ちます。習慣にするため、リポジトリに Issue をいくつか追加して Copilot に割り当ててみてください。たとえば、次のような内容があります。

- ゲーム詳細ページに支援に関心のある人向けのフォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス helper に入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。このレッスンでは、次のことを行いました。

- **このリポジトリに含まれる custom instruction file を確認しました。** Cloud agent の出力にどのように影響するか、後で確認できるようにしました。
- **Issue を Copilot cloud agent に割り当てました。** 環境を準備し、計画を立て、非同期に作業する様子を確認しました。
- **アクセシビリティ用の custom agent を作成して使いました。** 高コントラストとライト モードの toggle を追加しました。
- **Copilot agents page を mission control として使いました。** アクセシビリティ セッションを途中で監視し、追加の指示を出しました。
- **Cloud agent のプル リクエストをレビューして反復しました。** `@copilot` をタグ付けして変更を依頼し、workflow を承認しました。

## 振り返りと次のステップ

Cloud agent ハーネスを完了しました。学んだことをさらに活用する場合は、ほかのハーネスで異なる環境から関連シナリオに取り組めます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE を離れずに Copilot Chat の agent mode と MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot モード、agent skill、QA custom agent、Playwright MCP、Agent Merge、cloud agent への `/delegate` を使い、ターミナルからレビュー済みの変更を 2 つ届けます。

自分のリポジトリでは、次の作業も試せます。

- リファクタリングや test coverage の Issue を cloud agent に割り当てる。
- 別の分野に特化した custom agent を作成する。
- 異なる技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent setup workflow のベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent の firewall を設定する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
