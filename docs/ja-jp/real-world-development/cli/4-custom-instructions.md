---
title: "レッスン 4 - Custom instructions で Copilot を導く"
description: "リポジトリの instruction を確認し、ドキュメント標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使う際は、コンテキストが重要です。タスクを特定の方法で進める必要がある場合は、そのガイダンスを Copilot が参照できるようにします。[Instruction file][instruction-files]には、求めるコードの内容だけでなく、コードの構成方法も記載できます。フィルタリング機能を実装したので、Copilot が参照した instruction を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの instruction とパス単位の instruction file がエージェントにどう伝わるかを確認します。
- コーディング標準に従うよう instruction file を更新します。
- instruction file がコードに与える影響を確認します。

## シナリオ

優れた開発チームと同じように、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。たとえば、次のとおりです。

- コメントでは、コードの内容を繰り返すのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` の export 関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を記載します。`db` 引数を注入できる場合は、その情報も記載します。
- 再利用可能な Astro component では `Props` の契約を説明し、関連するコードを変更したときはコメントも最新の状態にします。
- 既存のフォーマットと lint のガイダンスを維持します。

Instruction file を使うと、これらのプラクティスに沿ってタスクを進めるために必要な情報を Copilot に渡せます。

## Instruction file

Custom instruction を使うと、コンテキストや設定を Copilot に伝え、コーディング スタイルや要件を理解させられます。好みのコーディング規約、利用するライブラリ、追加したいコメントの種類を指定できます。リポジトリ全体に適用する instruction も、特定のファイル種別に適用する instruction も作成できます。

Instruction file には次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送信される単一の instruction file です。ほとんどのリクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスク向けのガイドラインを記載します。

> [!NOTE]
> ほかの instruction 形式やサポート状況は環境によって異なります。特定の形式に依存する前に、[custom instructions のサポート リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトの custom instruction file を確認する

作業を始めやすいよう、スターター プロジェクトにはすでに複数の instruction file が含まれています。変更を加える前に、現在の内容を確認しましょう。

1. Codespace に戻ります。
2. Codespaces のエディターで（ターミナルではなく）`.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡潔な説明とコーディング ガイダンスを確認します。これらの instruction は、このリポジトリで Copilot を使うすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、内容を確認します。Astro file、Drizzle データ レイヤー、test などの instruction が含まれています。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` field を確認します。この glob によって instruction の適用先が決まります。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction file やプロジェクト内の file へのリンクを確認します。大きな instruction を小さく再利用しやすいファイルに分け、コード生成の参考例を Copilot に示せます。

## チームのガイダンスに合わせて instruction file を更新する

既存の file は出発点として役立ちますが、まだ足りないルールがあります。コアの `copilot-instructions.md` を編集し、新しく生成される TypeScript に TSDoc comment が追加されるようにします。

1. `.github/copilot-instructions.md` で **Code formatting guidance** セクションを探します。35 行目付近にあります。
2. 最後の箇条書きとして、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

変更は自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの instruction を読み込みます。instruction を保存した後、会話を終了してフィルタリングの会話を再開すると、機能のコンテキストを保ったまま新しいガイダンスが読み込まれます。

1. フィルタリングの会話がまだ開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチの repository root から、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示された場合はフィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に、更新したガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript file を確認します。追加された TSDoc comment がコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction file からコンテキストを取得する方法を確認し、機能に新しい標準を適用しました。具体的には、次のことを行いました。

- リポジトリの instruction とパス単位の instruction file がエージェントにどう伝わるかを確認しました。
- コーディング標準に従うよう instruction file を更新しました。
- instruction file がコードに与える影響を確認しました。

次は、lint と test を一貫して実行できるよう、再利用可能な [quality-checks skill をカスタマイズして実行][next-lesson]します。

## リソース

- [Copilot CLI の custom instruction を追加する][instruction-files]
- [Custom instructions のサポート][custom-instructions-support]
- [Custom instruction を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
