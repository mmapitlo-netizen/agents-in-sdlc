---
title: "実践的な開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完成したアプリケーション、共有バックログを使って、ソフトウェア開発ライフサイクル全体で GitHub Copilot を活用します。変更の計画、コードの作成、動作のテスト、プル リクエストのレビュー、エージェントを使った作業管理を反復的に進めます。

## シナリオ

架空の企業 Tailspin Toys に新しく加わった開発者として、ボード ゲームのクラウドファンディングを行う同社のアプリケーションに取り組みます。チームのバックログは GitHub Issue として登録済みで、作業を選んで開始できます。機能にはフィルタリングやページネーション、品質改善にはアクセシビリティやコーディング標準が含まれます。

## 作業環境を選ぶ

GitHub Copilot は、普段使っている作業環境で利用できます。開発したい方法に合った環境を選んでください。各ワークショップでは独自のセットアップを行い、共通の Tailspin Toys シナリオを使います。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使います。Plan と Autopilot モード、instruction、skill、custom agent、Playwright MCP、Agent Merge、便利な slash command を扱います。

### [GitHub Copilot app][app]

デスクトップ アプリで複数のエージェント セッションを並行して実行し、セッション モードを切り替え、Canvas で共同作業を行い、GitHub Issue とプル リクエストを管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub Issue を非同期エージェントに割り当て、作業を誘導して進行状況を監視し、作成されたプル リクエストをレビューします。

### [Visual Studio Code][vscode]

エディターを離れずに、Visual Studio Code と GitHub Codespaces で GitHub Copilot を使います。Copilot Chat の agent mode、MCP サーバー、custom agent を扱います。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
