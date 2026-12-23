---
title: "演習 1 - Custom instructions (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使う際は、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に伝えておくべき背景情報がある場合は、そのコンテキストを参照できるようにします。[Instruction file][instruction-files]を使うと、Copilot に「何を」するかだけでなく、「どのように」進めるかも伝えられます。

この演習では、次のことを行います。

- リポジトリの custom instruction とパス単位の instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどのように伝わるかを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここではプロンプトの実行前後を比較しません。Copilot cloud agent は GitHub Issue を使って非同期に動作するため、影響をリアルタイムで並べて示すのが難しいためです。このハーネスの後半で cloud agent が作成したプル リクエストをレビューするときに、instruction file の効果を確認できます。

## Instruction file

### シナリオ

優れた開発チームと同じように、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。たとえば、次のとおりです。

- データ レイヤーには必ず unit test を用意します。
- UI はダーク モードで、モダンな印象にします。
- ドキュメントは TSDoc の doc comment としてコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

Instruction file を使うと、これらのプラクティスに沿ってタスクを進めるために必要な情報を Copilot に渡せます。

### Custom instructions

Custom instruction を使うと、コンテキストや設定を Copilot に伝え、コーディング スタイルや要件を理解させられます。好みのコーディング規約、利用するライブラリ、追加したいコメントの種類を指定すれば、より関連性の高い提案やコード スニペットを得られます。リポジトリ全体に適用する instruction も、特定のファイル種別に適用するタスク単位の instruction も作成できます。

Instruction file には次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送信される単一の instruction file です。使用する技術スタック、開発中のものの概要、ベスト プラクティスなど、ほとんどの chat や CLI リクエストに関係するプロジェクト レベルのコンテキストを記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けに作成できます。TypeScript や Astro などの言語、UI component の作成、unit test の追加などに関するガイドラインを記載できます。

> [!NOTE]
> IDE では、instruction file は Copilot Chat でのコード生成にのみ使われ、コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction file と、`applyTo` front matter を持つ `*.instructions.md` file の両方を使います。
>
> Copilot は [ほかの標準に基づく instruction file][custom-instructions-support]もサポートしており、AGENTS.md や CLAUDE.md も利用できます。

### Instruction file を管理するためのベスト プラクティス

Instruction file の作成方法を詳しく説明することは、このワークショップの範囲外です。ただし、サンプル プロジェクトには代表的な方法が含まれています。基本的には、次の点を意識します。

- `copilot-instructions.md` には、開発中のもの、プロジェクト構造、全体に適用するコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` は、unit test、Astro component、データ レイヤーなどのファイル種別や、特定のタスクへの具体的な指示に使います。
- 自然な言葉で明確に書きます。コードの望ましい例と避けるべき例を示します。

Instruction file に唯一の正解はありません。AI の使い方にも決まった方法はないため、実験を重ねてプロジェクトに合った形を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、充実した instruction file を用意しましょう。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けの file があります。
>
> Copilot に instruction file の作成を手伝ってもらうこともできます。各 surface での手順は異なります（たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`）。詳しくは、該当する surface のレッスンで説明します。
>
> テンプレートや出発点を探している場合は、instruction file、custom agent、その他のリソースを集めた [awesome-copilot][awesome-copilot]を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの custom instruction file を確認する

このリポジトリにある instruction file を確認します。中核となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` file があります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** のガイダンスにも注目してください。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開きます。Astro file、Drizzle データ レイヤー、test などの instruction が含まれていることを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` field を確認します。この glob（repo root からの相対パス）で instruction の適用先が決まります。この例では、`**/*.test.ts` に一致する TypeScript の test file が対象です。
5. このプロジェクトで unit test を作成するための instruction を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの別の instruction file や、プロジェクト内の file へのリンクを確認します。こうした構成にすると、大きな instruction を小さく再利用しやすい単位に分け、コード生成時に参考にする例を Copilot に示せます。（記載されているパスは repo root ではなく、instruction file からの相対パスです。）

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次の手順で、TSDoc doc comment と file comment header のルールを追加します。

## リポジトリ全体の標準を追加する

次に、コード内のドキュメントを TSDoc doc comment と file-level comment header で記載するよう、プロジェクト全体に適用するルールを追加します。後続の演習で Issue を割り当てると、cloud agent はこのルールを使います。

まず、作業用のブランチを作成します。cloud agent は Issue が対象とするブランチから instruction を読み取りますが、変更を整理して commit しておきます。

1. codespace のターミナルで新しいブランチを作成し、切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を渡す file です。コーディング標準を記載して、提案の質を高めます。

1. `.github/copilot-instructions.md` を開き直します。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。既存の標準は記載されていますが、コード内ドキュメントのルールがありません。
3. 既存の標準の直後に、次の Markdown 行を追加し、file comment header と TSDoc doc comment を指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、instruction file は全体的なガイダンスを記載するリポジトリ レベル（`.github/copilot-instructions.md`）にも、特定の言語、file 種別、タスク向けの `*.instructions.md` にも作成できます。今回追加した doc comment のようなプロジェクト全体の標準には、リポジトリ レベルの file が適しています。

## Instruction の変更を commit、push、マージする

Cloud agent は、Issue が対象とするブランチの instruction file を読み取ります。次の演習で Copilot に Issue を割り当てると、`main` からブランチが作成されます。そのため、cloud agent に instruction を使わせるには、変更を `main` にマージする必要があります。

1. 変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプル リクエストを作成してマージします。次の演習で Issue に割り当てた cloud agent は、この instruction を読み取ります。

> [!TIP]
> このワークショップで `main` に直接作業したい場合は、ブランチ作成を省略して `main` に直接 commit できます。ここでは実際のプロジェクトでの手順に近づけるため、ブランチを使っています。

## まとめと次のステップ

Copilot が instruction file からコンテキストを取得する方法を確認し、リポジトリ全体に適用する標準を追加しました。cloud agent がこのハーネスの後半で作成するプル リクエストをレビューすると、この標準が適用されていることを確認できます。

次は、[Copilot cloud agent に最初の Issue を割り当て][next-lesson]ます。

## リソース

- [GitHub Copilot の custom instruction file][instruction-files]
- [Custom instruction を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot 向けの優れた custom instruction を作成する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
