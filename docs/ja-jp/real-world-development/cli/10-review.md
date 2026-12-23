---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプル リクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連のワークフローで GitHub Copilot CLI を使いました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認して、登録済みのフィルタリング Issue を見つけました。
- 星評価を追加し、転送したブラウザーで結果を確認して、最初のプル リクエスト（PR）を手動でマージしました。
- フィルタリング Issue から作業を始め、Plan モードで進め方を決め、Autopilot モードで実装し、Interactive モードでレビューしました。
- Custom instruction でエージェントを導き、既存の `quality-checks` skill をカスタマイズして、unit test、lint、type check を実行しました。
- Playwright Model Context Protocol（MCP）サーバーを追加し、実際のブラウザーからフィルタリングを確認しました。
- quality assurance（QA）custom agent を作成して選択し、要件、coverage、skill の結果、ブラウザー上の根拠を評価しました。
- フィルタリングの変更全体をレビューし、フィルタリング PR に Agent Merge を使うことを許可しました。
- コンテキスト、モデル、共有、任意の cloud への委任に使う slash command を確認しました。

## リリースした内容

このワークショップには、それぞれ更新済みの `main` から作成する独立したブランチ上で、2 つの PR を作成する段階があります。

1. **星評価:** ゲーム カードに既存の `starRating` と、評価がない場合の状態を明示して表示します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、instruction を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して関連する test を含めます。

フィルタリングの計画から PR の作成までは、同じ会話とブランチを使いました。ワークショップを簡略化するため、これらの変更を 1 つの PR にまとめました。

## さまざまな検証方法

自動 test、自分で行うブラウザー確認、MCP 経由で Copilot が行うブラウザー操作でコードを確認しました。`quality-checks` skill は unit test、lint、type check を実行し、追加した書式で結果を報告しました。QA はこれらの結果に要件と test coverage のレビューを加えました。

追加する test は、実際に不足している coverage を補う必要があります。QA の実行で新しい test が不要という結果になる場合もあります。マージを許可する前に、コードと根拠を確認してください。変更後は、影響を受ける検証結果を更新します。

## ベスト プラクティス

Copilot に与えるコンテキストと tool が、作業に影響します。このワークショップでは、instruction を更新し、skill をカスタマイズし、QA プロファイルを作成し、MCP サーバーを構成しました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整できます。Instruction は標準を設定し、skill は繰り返し実行するタスクを説明し、custom agent は専門的な役割を定義し、MCP サーバーは外部 tool に接続します。エージェントの要約だけでなく、実際の変更と tool の結果をレビューしてください。

タスクに合った**モードとモデル**を選びます。実装前に進め方を考えるには **Plan**、小さな変更を対話しながら進めるには **Interactive**、範囲の明確なタスクを任せるには **Autopilot** を使います。日常的な編集には高速なモデルを、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同じように、コンテキストも重要です。何を作りたいか、その理由、どのように作るかを明確に説明すると、結果が大きく変わります。

## さらに試す

中心的なワークフローを終えました。Copilot CLI には、ほかにも確認する価値のある機能があります。

- `/review` で code review agent に変更の分析を依頼します。
- `/rubber-duck` で問題を説明し、別の視点から考えます。
- `/fleet` で独立したサブタスクを並行して調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを送信します。

## 次のステップ

どの tool も、使い続けることで上達します。実際のコード、趣味のコード、何年も作りたいと思っていた小さなアプリなどで活用してみてください。学んだことをチームで共有し、互いの経験から学びましょう。必要に応じてドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張する場合は、省略可能な [Foundry Backer Concierge シリーズ][foundry]に進みます。別の作業環境で学ぶには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI のコマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプル リクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
