---
title: "演習 1 - Custom instructions (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使う際は、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に伝えておくべき背景情報がある場合は、そのコンテキストを参照できるようにします。コンテキストを共有する方法はいくつかあります。特に重要なのが、コード生成の指針を伝える [instruction file][instruction-files] です。

この演習では、次のことを行います。

- リポジトリの custom instruction とパス単位の instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどう伝わるかを確認します。
- *現在の* instruction を使って、フィルタリングに必要な最初のデータ部分（publishers helper）を作成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。
- 同じ prompt を再実行し、生成されるコードに新しい標準が反映されることを確認します。
- instruction の更新とフィルタリングの基礎を `main` に commit し、次の演習で Copilot が更新済みのガイダンスを使えるようにします。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合があります。Copilot は非決定的です。この演習の目的は、instruction を更新した後の傾向の変化を確認することであり、出力を 1 文字ずつ一致させることではありません。

## Instruction file

### シナリオ

優れた開発チームと同じように、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。たとえば、次のとおりです。

- データ レイヤーには必ず unit test を用意します。
- UI はダーク モードで、モダンな印象にします。
- ドキュメントは TSDoc doc comment としてコードに追加します。
- 各 file の先頭に、file の役割を説明するコメント ブロックを追加します。

Instruction file を使うと、これらのプラクティスに沿ってタスクを進めるために必要な情報を Copilot に渡せます。

### Custom instructions

Custom instruction を使うと、コンテキストや設定を Copilot に伝え、コーディング スタイルや要件を理解させられます。好みのコーディング規約、利用するライブラリ、追加したいコメントの種類を指定すれば、より関連性の高い提案やコード スニペットを得られます。リポジトリ全体に適用する instruction も、特定の file 種別に適用するタスク単位の instruction も作成できます。

Instruction file には次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送信される単一の instruction file です。技術スタック、開発中のものの概要、ベスト プラクティスなど、ほとんどの chat や CLI リクエストに関係するプロジェクト レベルのコンテキストを記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクや file 種別向けに作成できます。TypeScript や Astro などの言語、UI component の作成、unit test の追加などに関するガイドラインを記載できます。

> [!NOTE]
> IDE では、instruction file は Copilot Chat でのコード生成にのみ使われ、コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction file と、`applyTo` front matter を持つ `*.instructions.md` file の両方を使います。
>
> Copilot は [ほかの標準に基づく instruction file][custom-instructions-support]もサポートしており、AGENTS.md や CLAUDE.md も利用できます。

### Instruction file を管理するためのベスト プラクティス

Instruction file の作成方法を詳しく説明することは、このワークショップの範囲外です。ただし、サンプル プロジェクトには代表的な方法が含まれています。基本的には、次の点を意識します。

- `copilot-instructions.md` には、開発中のもの、プロジェクト構造、全体に適用するコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` は、unit test、Astro component、データ レイヤーなどの file 種別や、特定のタスクへの具体的な指示に使います。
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
6. `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの別の instruction file や、プロジェクト内の file へのリンクを確認します。こうした構成にすると、大きな instruction を小さく再利用しやすい単位に分け、コード生成時に参考にする例を Copilot に示せます。（記載されているパスは repo root ではなく、instruction file からの相対パスです。）

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次の手順で、TSDoc doc comment と file comment header のルールを追加します。

## 変更用のブランチを作成する

まず、変更用のブランチを作成します。

1. 前の演習で使った codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## Instruction を更新する*前に* Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習ごとに異なるため、必要な箇所で説明します。

Custom instruction の影響を確認するため、まず現在の instruction file を使って prompt を送信します。その後、instruction を更新して同じ prompt を再送信し、違いを確認します。

1. Copilot が必要なコンテキストだけを使うよう、前の演習で開いたエディター タブを閉じます。
2. Copilot に helper の配置先を示すため、`src/lib/publishers.ts` を開きます。
3. Copilot が file を変更できるよう、Chat ビューの agent picker で **Agent** を選択します。

   ![Chat ビューの agent picker を示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. 次の prompt を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調査し、helper file や test などのコードを更新します。
6. 提案された helper が、最初の引数に `db` client を受け取り、型付き publishers 配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤー規約によるものです。
7. 提案されたコードに TSDoc doc comment と file-level comment header が**含まれていない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加する場合があります。その場合でも問題ありません。重要なのは、instruction を更新した後に動作が一貫して改善することです。

## リポジトリ全体の標準を追加する

`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を伝える file です。コーディング標準を記載して、提案の質を高めます。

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

## Prompt を再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` を選択し、Copilot のコンテキストに含めます。
3. 先ほどと**同じ prompt**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案された file の先頭に、次のようなコメント ブロックが追加されていることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc comment が含まれていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot を新しいプロジェクト標準に従わせ、それを次の演習で使うコードに適用できました。

## Instruction を commit してブランチを push する

Instruction file もほかの資産と同じように、ソース管理で管理します。変更を commit してリポジトリに push します。

1. <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押して、新しいターミナルを開きます。
2. 次のコマンドを実行し、instruction と helper の変更を確認します。

   ```bash
   git status
   ```

3. instruction の更新と、helper の基礎に関連して Copilot が変更した file を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に test などの追加変更が表示された場合は、それらも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## Pull request を作成してマージする

ブランチを push できたので、バックログにあるドキュメント標準の Issue に関連付けてプル リクエストを作成します。GitHub tool がすでにプロジェクトに接続されているため、Copilot に Issue を探し、PR を作成して、マージを依頼できます。

> [!NOTE]
> Copilot が GitHub 上で操作するのは、これが初めてです。プロジェクトのテンプレートには GitHub tool があらかじめ設定されています。Copilot が初めて tool を使う際に VS Code から GitHub へのサインインを求められた場合は、画面の指示に従って許可します。この接続方法（Model Context Protocol）については、後の演習で学びます。

1. codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）を押して Copilot Chat ビューを開き、agent picker で **Agent** が選択されていることを確認します。
3. Instruction file の更新と publishers helper の追加を説明し、Issue を解決する PR を現在のブランチから作るよう依頼します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を探し、PR を作成します。
5. Copilot に GitHub 操作を許可するよう求められたら、コマンドを確認して必要に応じて **Allow** を選択します。
6. PR が作成されたら、次の prompt で PR をマージし、ローカル ブランチを `main` に戻すよう依頼します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot に GitHub 操作や shell command の実行を許可するよう求められたら、コマンドを確認して必要に応じて **Allow** を選択します。

GitHub Copilot の支援でプル リクエストを作成し、マージできました。

## まとめと次のステップ

Copilot が instruction file からコンテキストを取得する方法を確認し、VS Code の Copilot Chat を使って次のことを行いました。

- *既存の* instruction を使ってコード生成 prompt を送り、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加しました。
- 同じ prompt を再実行し、提案されたコードに新しい標準が反映されることを確認しました。
- instruction の更新と helper の基礎を `main` に commit し、次の演習で使えるようにしました。

次は、Copilot がコードベース全体に機能を追加するときに [agent mode][next-lesson]で instruction を活用します。

## リソース

- [GitHub Copilot の custom instruction file][instruction-files]
- [Custom instruction を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot 向けの優れた custom instruction を作成する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用 custom instruction][personal-instructions]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
