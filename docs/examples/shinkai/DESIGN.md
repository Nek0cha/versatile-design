---
name: シンカイ
description: 答えるたびに深く潜っていく、終わりのある学習フィード。中高生向けの学習 PWA の作例
colors:
  surface-0: "oklch(0.17 0.03 258)"
  surface-1: "oklch(0.21 0.034 258)"
  surface-2: "oklch(0.25 0.036 258)"
  surface-3: "oklch(0.3 0.038 258)"
  line: "oklch(0.34 0.034 258)"
  line-strong: "oklch(0.44 0.03 258)"
  text-faint: "oklch(0.57 0.03 258)"
  text-muted: "oklch(0.73 0.026 258)"
  text: "oklch(0.9 0.016 258)"
  text-strong: "oklch(0.97 0.01 258)"
  accent: "oklch(0.8 0.15 55)"
  accent-ink: "oklch(0.2 0.04 258)"
  danger: "oklch(0.72 0.16 18)"
  abyss: "oklch(0.1 0.035 262)"
  content-1: "oklch(0.83 0.1 262)"
  content-2: "oklch(0.85 0.11 155)"
  content-3: "oklch(0.85 0.1 205)"
  content-4: "oklch(0.88 0.12 105)"
  content-5: "oklch(0.83 0.1 350)"
  content-6: "oklch(0.82 0.1 305)"
  content-ink: "oklch(0.22 0.04 258)"
typography:
  display:
    fontFamily: "Chillax, M PLUS Rounded 1c, sans-serif"
    fontSize: "8rem"
    fontWeight: 600
    lineHeight: 0.95
  headline:
    fontFamily: "Chillax, M PLUS Rounded 1c, sans-serif"
    fontSize: "1.875rem"
    fontWeight: 700
    lineHeight: 1.3
  title:
    fontFamily: "Chillax, M PLUS Rounded 1c, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 700
    lineHeight: 1.3
  body:
    fontFamily: "General Sans, M PLUS Rounded 1c, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.8
  label:
    fontFamily: "Chillax, M PLUS Rounded 1c, sans-serif"
    fontSize: "12px"
    fontWeight: 600
    lineHeight: 1.3
rounded:
  sm: "10px"
  md: "16px"
  island: "24px"
  lg: "28px"
  full: "9999px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "40px"
components:
  button-primary:
    backgroundColor: "{colors.text-strong}"
    textColor: "{colors.surface-0}"
    rounded: "{rounded.full}"
    height: "48px"
    padding: "0 20px"
  button-primary-large:
    backgroundColor: "{colors.text-strong}"
    textColor: "{colors.surface-0}"
    rounded: "{rounded.full}"
    height: "64px"
    padding: "0 32px"
  button-secondary:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.text-strong}"
    rounded: "{rounded.full}"
    height: "48px"
    padding: "0 20px"
  button-secondary-hover:
    backgroundColor: "{colors.surface-3}"
    textColor: "{colors.text-strong}"
  button-danger:
    textColor: "{colors.danger}"
    rounded: "{rounded.full}"
    height: "48px"
    padding: "0 20px"
  dock:
    backgroundColor: "{colors.surface-2}"
    rounded: "{rounded.full}"
    padding: "6px"
  dock-item:
    textColor: "{colors.text-muted}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    height: "56px"
    width: "72px"
  dock-item-selected:
    backgroundColor: "{colors.surface-3}"
    textColor: "{colors.text-strong}"
  choice:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.text-strong}"
    rounded: "{rounded.island}"
    height: "56px"
    padding: "10px 12px"
  choice-correct:
    backgroundColor: "{colors.surface-3}"
    textColor: "{colors.text-strong}"
  choice-other:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.text-faint}"
  bubble:
    backgroundColor: "{colors.content-1}"
    textColor: "{colors.content-ink}"
    rounded: "{rounded.full}"
    size: "84px"
  chip:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.text}"
    rounded: "{rounded.full}"
    height: "40px"
    padding: "0 16px"
---

# シンカイ

![水面（ホーム）と潜水の画面。どちらもダークテーマ、幅 390px](shinkai.webp)

versatile-design で作ったアプリ系の作例である。中高生向けの学習 PWA で、利用者から「見やすく分かりやすいが、可愛らしい Z 世代向けの UI に。よくある UI とレイアウトは避ける。動きは anime.js のバネで」という指定を受けて、スキルの初期値の一部（角丸、グレーの彩度）を上書きしている。上書きした所は各節に書いた。

## Overview

**深海の泡**。画面は夜の海で、利用者は答えるたびに沈んでいく。部品はどれも、指で押すとへこんで弾み返す泡のように扱う。

- 誰に：SNS の無限スクロールに慣れた中高生が、同じ親指の動きで英単語や公式を覚える
- どんな印象を：ひんやり深い、ぷにっと可愛い、少しいたずら
- 何で記憶に残すか：答えるたびに 10m 沈み、右端の水深計を目のある泡のマスコットが降りていく。フィードの最後には必ず「海底」がある

密度は低めにする。1画面に1つの問いと、大きな押しやすい部品だけを置く。決め手（水深計とマスコット）は潜水の画面に1つだけ置き、ほかの画面は泡の色と丸い形で世界を共有する。

- 深い紺の地に、温かい橙を1色だけ差す
- 部品は丸いピル型と大きな角丸で、押すとバネで弾む
- 種類（教科）はパステルの泡の色で見分ける
- ナビは画面の下に浮いた丸いドック

## Colors

**一灯の規則**：アクセントの橙は、海に浮かぶブイのように1色だけ、ごく少なく使う。場所は「選択中」と「肯定的な状態（正解、完了、ON のスイッチ）」に限る。

**反転が主役の規則**：その画面で最も押してほしいボタンは、色を足さず、最も明るい面に暗い文字で示す。反転した面は1つの領域に1つまでにする。

- **Neutral（深海の紺）**：グレーの段階に色相 258 の色味を持たせる。スキルの初期値（彩度 0.003〜0.012）より強い 0.03 前後にし、無彩色のグレーではなく夜の海に見せる。奥の背景 `oklch(0.17 0.03 258)` から最も強い文字 `oklch(0.97 0.01 258)` まで 10段階。
- **Primary（ブイの橙）**：ダーク `oklch(0.8 0.15 55)`、ライト `oklch(0.55 0.16 45)`。上に載せる文字は accent-ink。
- **深さの色（abyss）**：`oklch(0.1 0.035 262)`。潜水の画面の背景を、深さに応じて奥の背景からこの色へ近づける。同じ色相の明度差だけで作り、紫や青の別の色を混ぜない。
- **中身の色（泡）**：教科を見分けるパステル6色。明度 0.82〜0.88、彩度 0.10〜0.12 でそろえ、色相だけを変える（262、155、205、105、350、305）。アクセントの色相（55）から ±20度を避けている。上の文字は両テーマ共通の濃い紺 `oklch(0.22 0.04 258)`。操作の部品には使わない。
- **Danger**：`oklch(0.72 0.16 18)`。間違えた選択肢の枠と、戻せない削除のボタンの文字と枠だけ。

ライトテーマ（浅瀬）は、冷たい水色寄りの白（`oklch(0.985 0.012 220)`）を奥の背景にし、同じ役割名で明度を逆向きに割り当てる。

## Typography

組み合わせは `typography-ja.md` の F4。見出しの Chillax は字面が丸く柔らかく、M PLUS Rounded 1c の丸ゴシックと同じ手触りでつながる。

**和文2ウェイトの規則**：M PLUS Rounded 1c は 400 と 700 だけを読み込む。見出しの和文は 800 ではなく 700 にする。

- **display**：Chillax 600、画面幅に合わせて 88〜128px、行間 0.95、字間 -0.03em。深さ（「200m」）のような主役の数値だけに使う。単位は 0.4em に小さく添え、字間を戻す。
- **headline**：30px、700、行間 1.3。画面の題名（記録、デッキ、設定）。
- **title**：18px、700。セクションの見出し。
- **body**：General Sans 400 ＋ M PLUS Rounded 1c 400、15px、行間 1.8、字間 0.05em。
- **label**：Chillax 600、12〜13px。ドックの項目名、教科の札。

数字は等幅の書体を使わず、`tabular-nums` で桁をそろえる。

## Layout

- 余白の単位は 4px。まとまりの中は 4〜8px、まとまり同士は 24〜40px と、2倍以上離す。
- スマートフォン幅を基本にし、本文の列は最大 576px で中央に置く。ホームだけは PC 幅で 2列（左に深さと「潜る」、右に泡の野原）にする。
- 下に浮いたドックの分だけ、ページの下に 144px の余白を取る。
- 潜水の画面は、1枚のカードが画面の高さいっぱいの区画で、縦のスクロールで1枚ずつ止まる。右端の 80px を水深計のために空ける。

## Elevation & Depth

**浮くものだけに影の規則**：影は、ほかの面の上に浮いているもの（ドック、ダイアログ、トースト）だけに1種類だけ付ける。浮いているものには 1px の線と1段明るい面（surface-2）も付ける。

それ以外の奥行きは明度の差で作る。潜水の画面では、深く潜るほど背景が abyss に近づき、物理的な「深さ」を明度で表す。

## Shapes

**ぷに角の規則**：角丸はアプリ系の初期値より大きくする（10・16・24・28px）。押せる部品のうち、ボタン、切り替え、ドック、札は丸いピル型にする。

- 選択肢のような複数行になりうる部品は、ピルではなく 24px の角丸にする。
- 泡（教科の選択、デッキの印）は正円。泡の大きさで量（今日のカードの枚数）を表す。
- マスコットは、太い輪郭の円に目を2つ置いただけの形。ファビコンと PWA のアイコンも同じ形にする。

## Components

- **主要のボタン**：反転した面（text-strong の面に surface-0 の文字）のピル型。高さ 48px、ホームの「潜る」だけ 64px。
- **副次のボタン**：surface-2 の面に、text-faint の色で内側の 1px の線。枠だけのボタンより塊に見え、押したくなる。ホバーで surface-3。
- **危険のボタン**：danger の文字と内側の線だけ。面を塗るのは確認のダイアログの中だけ。
- **ドック**：画面の下の中央に浮いたピル。項目はアイコン＋名前の縦並び（56×72px）。選択中は surface-3 の面と塗りのアイコン。アクセントは使わない。
- **泡**：中身の色で塗った正円。押すと潜る対象から外れ、塗りが消えて輪郭だけになる（「おやすみ」）。
- **選択肢**：番号の小さな円＋本文。正解は accent の 2px の輪と確認のアイコン、選んだ誤答は danger の 2px の輪と×のアイコン、それ以外は text-faint に沈める。色だけでなくアイコンでも示す。
- **水深計**：太さ 8px の丸い線。通り過ぎた区間を text-strong で塗り、いまの深さにマスコットを置く。50m ごとに数字を添える。
- **札（チップ）**：surface-1 のピル。教科名や「さっき間違えた問題」、次の復習の予定に使う。
- **フォーカス**：どの部品も、キーボード操作のときだけ accent の 2px の線を 2px 離して描く。

## Do's and Don'ts

- Do：押した瞬間に縮め（scale 0.9 前後）、anime.js の弾むバネ（`spring({ bounce: 0.55, duration: 420 })`）で戻す。処理を待たずに反応させる。
- Do：移動は行き過ぎの小さいバネ（`spring({ bounce: 0.2, duration: 360 })`）にする。並ぶものの登場は 40ms ずつずらす。
- Do：正解のときは選択肢から小さな輪の泡を浮かび上がらせ、間違えたときは左右に小さく震わせる（380ms 前後）。
- Do：`prefers-reduced-motion: reduce` のときは、縮み、弾み、移動、泡をやめ、不透明度の変化（120ms）だけにする。
- Do：答えたあとに出る説明とボタンの場所は、最初から高さを確保しておく。
- Don't：中身の色（泡のパステル）をボタンや選択中の表示に使わない。
- Don't：アクセントの橙を見出し、アイコンの飾り、背景の面に使わない。
- Don't：左のサイドバーと、画面の下に張り付いたタブバーを使わない。ナビは浮いたドックにする。
- Don't：無限に続くフィードにしない。潜水には必ず終わり（海底）を置く。
