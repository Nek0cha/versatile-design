# versatile-design

Claude に Web の画面を細部まで作り込ませるためのスキルである。

Claude Opus 5.6 は、スキルがなくても完成度の高い画面を作る。このスキルは作り方を細かく指示せず、次のものだけを渡す。

- 利用者の好みの規則（等幅フォントのラベルを使わない、ブラウザ標準の部品を使わない、状態の変化で周りをずらさない、など）
- 避ける見た目の一覧と、AI が着地しがちな見た目の一覧
- 和文の組版と書体の候補
- 常に全力で細部まで作り込む指示
- lint とスクリーンショットによる検証

Opus 5.6 を基準にしている。ほかのモデルでは、1.5.0 より質が下がる場合がある。

## 使い方

スキルは `design` の1つである。画面を作る、直す、評価する依頼をすれば、自動で読まれる。

- サイトの依頼では、方向の違う案が 2〜3 個出て、選んでから作られる。「おまかせで」と書けば、選ばずに進む。
- ダッシュボードや設定画面などのアプリの画面では、規則の大半を使わない。ブラウザ標準の部品を使わないこと、状態の変化で周りをずらさないこと、重要な情報が埋もれないようにすること、lint と撮影での検証だけを渡し、構成や配色は Claude に任せる。比較評価で、短い指示だけのほうが良い結果になったためである。
- 文章が足りない場所は、架空の具体的な内容で埋められ、差し替える場所が報告される。実績の数字と推薦文は作られない。
- すでにある画面は、「設定画面を見やすくして」「もう少し落ち着かせて」「仕上げて」「どこが悪い？」のように頼む。見た目の系統、文章、機能は引き継がれる。
- プロジェクトのルートに `DESIGN.md` があれば引き継がれる。「DESIGN.md を作って」と頼めば、作った画面の系統を書き出せる。
- 日本語の文言の規則は、[declaudish-jp](https://github.com/Nek0cha/declaudish-jp) の `ui-text` スキルに移した。導入していれば、画面の文言を書くときに使われる。
- frontend-design スキルとは併用しない前提で作っている。

### 1.x からの変更

- `design-core` と `web` を `design` に統合した。スキル名を直接書いている場合は、`versatile-design:design` に変える。
- 部品のコード例、手順書、項目の番号（X17 など）をなくした。
- 調整欄の場所と書式は変わらない。

## 作例

スキルで作ったアプリのデザインシステムを、`DESIGN.md` の形式で `docs/examples/` に置いている。`DESIGN.md` の書き方の見本にもなる。

- [シンカイ](docs/examples/shinkai/DESIGN.md)：中高生向けの学習 PWA。深い紺の地に橙のアクセント、大きな角丸、anime.js のバネの動き。書体は F4

## 導入方法

Claude Code のプラグインとして導入する方法を勧める。コマンド2つで導入でき、更新もコマンド1つで済む。

### プラグインとして導入する（推奨）

Claude Code のセッションの中で、次の2つを実行する。

```
/plugin marketplace add Nek0cha/versatile-design
/plugin install versatile-design@versatile-design
```

- 導入したスキルは `versatile-design:design` という名前になる。
- 更新するときは `/plugin marketplace update versatile-design` を実行する。`/plugin` の「Marketplaces」でこの配布元を選び、自動更新を有効にしてもよい。
- 好みの設定（下の「調整欄の仕組み」）はプラグインの外に置くため、更新しても消えない。

### スキルのディレクトリに直接置く

プラグインを使わない場合は、`skills/design` をスキルのディレクトリにコピーする。

```sh
# すべてのプロジェクトで使う場合
mkdir -p ~/.claude/skills
cp -r skills/design ~/.claude/skills/

# 特定のプロジェクトだけで使う場合
mkdir -p <プロジェクト>/.claude/skills
cp -r skills/design <プロジェクト>/.claude/skills/
```

更新するときは、同じコマンドで上書きでコピーする。

### 必要なもの

- Node.js 22 以上（lint と撮影のスクリプトの実行に使う）
- 新しく作る画面は React、Tailwind CSS v4、React Aria Components、Iconify を前提にする。既存のプロジェクトでは、その構成に合わせる。

## スクリーンショット用の playwright の導入

検証の手順では、`scripts/screenshot.mjs` が Playwright で PC 幅（1440px）とスマートフォン幅（390px）のスクリーンショットを撮る。基本のテーマはページ全体を画面2つ分の高さごとに分けて撮り、もう一方のテーマは最初の画面だけを撮る。Playwright が導入されていない環境では、使えるブラウザのツールで確認する。それもなければ、導入してよいかを利用者に聞く。撮れなかった場合は、その旨が報告に書かれる。

撮影の前に、フォントの読み込みを待ち、ページの下端までスクロールして戻り、繰り返さないアニメーションの完了を待ってから、さらに `--wait <ミリ秒>`（既定は 1500）だけ待つ。対象には URL、ローカルの HTML ファイルのパス、`localhost:5173` のようなホストとポート（`http://` を補う）を渡せる。

`screenshot.mjs` は、まずスクリプト自身の置き場所から上のディレクトリにある `node_modules` から `playwright` を探し、見つからなければコマンドを実行したディレクトリ（作業中のプロジェクト）から探す。スキルをどこに置いた場合でも、作業するプロジェクトに入れる方法を勧める。

```sh
cd <プロジェクト>
npm i -D playwright
npx playwright install chromium
```

プロジェクトに依存を足したくない場合は、スキルのディレクトリに直接置いた `design` の中に入れてもよい。プラグインとして導入した場合は、更新のたびにスキルのディレクトリが入れ替わるため、この方法は使えない。

```sh
cd ~/.claude/skills/design   # プロジェクトの .claude/skills/ に置いた場合はそのディレクトリ
npm i playwright
npx playwright install chromium
```

- `npx playwright install chromium` はブラウザ本体をダウンロードする。Linux でブラウザの起動に必要なライブラリが足りない場合は、`npx playwright install --with-deps chromium` を使う。
- Playwright の Chromium がない場合は、導入済みの Edge、Chrome の順に試す。別のブラウザを使いたい場合は、環境変数 `CHROMIUM_PATH` に実行ファイルのパスを指定する。
- 撮った画像は作業用ディレクトリに保存され、リポジトリには含めない。

## 調整欄の仕組み

好みは調整欄で上書きできる。利用者が好み（好きな色、避けたい色、好きなフォント、避けたいもの、テーマの既定、アニメーションの好みなど）を書くファイルであり、スキルの外に置くため、スキルを更新しても消えない。

優先順位は次のとおりである。

1. プロンプトでの指示
2. ユーザーの調整欄
3. スキルの規則

### 置き場所

| 場所 | 効く範囲 |
|---|---|
| `~/.claude/versatile-design/preferences.md` | すべてのプロジェクト |
| `<プロジェクト>/.claude/versatile-design/preferences.md` | そのプロジェクトだけ |

- 両方ある場合は、項目ごとにプロジェクトのほうが優先される。プロジェクトのほうで空にした項目は、すべてのプロジェクト用のほうが使われる。
- どちらもない場合と、見出しの下が空の項目は「好みなし」として扱われ、スキルの規則が使われる。
- 書式は `skills/design/preferences-template.md` のひな形のとおりである。Claude に「デザインの好みを設定して。アクセントは深い緑にしたい」のように頼めば、ひな形からこのファイルを作って書き込む。自分で作る場合は、ひな形を写して見出しの下に書く。

```sh
mkdir -p ~/.claude/versatile-design
cp skills/design/preferences-template.md ~/.claude/versatile-design/preferences.md
```

## 開発者向けのコマンド

```sh
npm install            # 開発用の依存を入れる
npm test               # lint ルール、スクリーンショット、検査ツールのテスト
npm run check:skills   # SKILL.md の frontmatter、参照先のパス、実例名の匿名化を検査する
claude plugin validate .   # プラグインと配布元の設定ファイル（.claude-plugin/）を検査する
```

- WSL で `npm` を実行すると Windows 側の npm が呼ばれる場合がある。その場合は、WSL 側に Node.js（npm を含む）を入れるか、`pnpm dlx npm@11 <コマンド>` で実行する。テストと検査は `node --test "tests/**/*.test.mjs"`、`node tools/check-skills.mjs` で直接実行してもよい。

- `npm test` のスクリーンショットのテストは、ブラウザを起動できない環境ではスキップされる。手元の Chromium を使う場合は `CHROMIUM_PATH=<パス> npm test` とする。
- `npm run check:skills` で実例名の匿名化を検査するには、禁止語を1行に1つ書いたファイルを環境変数 `REFERENCE_DENYLIST` で渡す（例：`REFERENCE_DENYLIST=<ファイル> npm run check:skills`）。対象は `skills/`、`docs/`、`README.md` である。指定がなければ匿名化の検査は省略され、指定したファイルが存在しないか空の場合は警告を出して省略する。禁止語のファイルはリポジトリに含めない。
- スキルの内容を変えたら、`.claude-plugin/plugin.json` の `version` を上げる。Claude Code は `version` が変わったときだけプラグインを更新するため、上げないと `/plugin marketplace update` をしても利用者に変更が届かない。機能の追加はマイナー（1.1.0 → 1.2.0）、直しはパッチ（1.1.0 → 1.1.1）を上げる。
- 避ける見た目を増やすときは、`skills/design/references/rules.md` に、何のための規則かが伝わる短い文で書き、機械で判定できるものは `skills/design/scripts/lib/lint-rules.mjs` にルールとテストを足す。

## 実例の取り扱い方針

デザインの原則と数値は、実在のサイトやアプリの観察から取り出しているが、実物のコピーは一切含めない。数値や手法などのアイデアと事実は自由に使え、具体的な表現（コード、画像、文章）は保護される、という線引きに基づく。

- 含めるもの：観察した数値、原則の言語化、フォント名とライブラリ名、匿名化した出典のラベルと観察日。
- 含めないもの：サイトの HTML・CSS・JS（一部分も含む）、画像、ロゴ、写真、文章、フォントファイル、スクリーンショット。
- スクリーンショットは分析のときに作業用ディレクトリで一時的に扱うだけで、リポジトリには含めない。提供されたスクリーンショットは、分析結果以外を保存しない。
- スキルには「〇〇のサイトのようにする」という指示を書かず、抽出した原則と数値の幅だけを渡す。1つの実例の数値をまとめて移植せず、複数の実例から傾向として取り出す。
- 実例のサービス名・アプリ名・サイト名は、スキルのファイルと設計書に書かない。「サイト1（個人のポートフォリオ）」「アプリA（チャット）」のような匿名のラベルと種類で表す。実例とラベルの対応表はリポジトリに含めず、スキル作者の手元だけで管理する。
- 公開されている一般的な技術情報（ライブラリ名、フォント名、Web 標準の仕様名）は匿名化の対象外とする。
- 配布の範囲を広げる際は、必要に応じて専門家に確認する。

## ライセンス

`LICENSE` を参照のこと。案の出し方、着地しがちな見た目の一覧、`DESIGN.md` の扱いの一部は、[Impeccable](https://github.com/pbakaus/impeccable)（Apache License 2.0）の内容を翻訳し、改変したものである。フォームとメニューの UX の規則の一部は、[UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)（MIT License）の内容を翻訳し、改変したものである。詳細は `NOTICE` を参照のこと。
