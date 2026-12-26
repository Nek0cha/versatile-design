# 和文の組版と書体

書体を決めるときに読む。ユーザーの調整欄に好きなフォントがあれば、そちらを優先する。

## 1. 組み方

- `font-family` は欧文、和文、総称の順に書く。和文を先に書くと、英数字も和文フォントで表示される。等幅の指定にも和文フォントを添える。
- `<html lang="ja">` を付ける。
- 使う書体は、和文2、欧文2、等幅1まで。読み込むウェイトは、1書体あたり和文2つ、欧文3つまで。見出しと本文が同じ和文書体の組（S3、F4、W3）で3つになる場合は、1つを隣のウェイトに寄せて2つにする。
- 本文はサイト系 16〜18px、アプリ系 14〜15px、最小は 12px。1行は和文 28〜40字にする。
- 見出しに `font-feature-settings: "palt"` をかけ、本文にはかけない。
- 見出しは `word-break: auto-phrase` とし、対応しないブラウザのために `<wbr>` を入れる。本文は `line-break: strict` にする。
- `font-synthesis: none` を指定する。1つしかウェイトのない書体に太字を指定しない。和文に斜体をかけない。
- 和文の約物は全角、引用は「」『』を使う。半角カナと全角の英数字は使わない。渡された文章は直さない。
- 和欧間は `text-autospace: normal` で空ける。
- 欧文の負の字間は 32px 以上の見出しだけに使う。大文字だけの小さなラベルは 0.06〜0.1em 空ける。
- 英数字だけが大きく、または小さく見える場合は、欧文を自前で配信し、`size-adjust` を 90〜110% の範囲で調整する。

## 2. 読み込み

- **G：Google Fonts**。使うウェイトだけを指定し、`display=swap` を付ける。存在しないウェイトは、エラーにならずに外されることがある。
- **F：Fontshare**。`https://api.fontshare.com/v2/css?f[]=satoshi@400,500&display=swap` の形で読み込む。ファイルを公開リポジトリに含めない。
- **O：OFL の自前配信**。`public/fonts/` にライセンスの文書と一緒に置く。和文は数 MB あるため見出しだけに使い、できれば使う文字だけの woff2 にする。ダウンロードの前に利用者の許可を得る。
  - 源暎こぶり明朝：`https://okoneya.jp/font/genei-koburimin.html`
  - Basteleur：`https://velvetyne.fr/fonts/basteleur/`

## 3. 組み合わせの候補

候補であり、題材に合う別の書体を選んでよい。選ぶ前に「ほかの依頼でも同じ組を選びそうか」を考え、いつもの組なら変える。見出しと本文を別の組から取ってもよい。

「欧文＋和文」の順に書く。数字はウェイト、（）は配信元で、ないものは G である。「—」の組の数字は `tabular-nums` で揃える。

### 静か（S）

和文 字間／行間：見出し 0.04〜0.08／1.5、本文 0.05〜0.06／1.8〜2.0。欧文 行間：見出し 1.1〜1.2、本文 1.55〜1.65。

| 組 | 見出し | 本文 | 数字 |
|---|---|---|---|
| S1 | Instrument Serif 400＋Shippori Mincho 500 | Instrument Sans 400・600＋Zen Kaku Gothic New 400・700 | DM Mono |
| S2 | Literata 600＋BIZ UDPMincho 700 | Literata 400＋BIZ UDPMincho 400 | Fragment Mono |
| S3 | Hanken Grotesk 300＋Murecho 300 | Hanken Grotesk 400・500＋Murecho 400・500 | Spline Sans Mono |
| S4 | Erode 500（F）＋源暎こぶり明朝 400（O） | Switzer 400・500（F）＋Zen Kaku Gothic New 400・700 | — |

### 精密（P）

和文：見出し 0.02／1.4、本文 0.02〜0.03／1.7〜1.75。欧文：見出し 字間 -0.01〜-0.02／1.1〜1.15、本文 1.5〜1.55。

| 組 | 見出し | 本文 | 数字 |
|---|---|---|---|
| P1 | Chivo 600＋BIZ UDPGothic 700 | Chivo 400＋BIZ UDPGothic 400 | Chivo Mono |
| P2 | IBM Plex Sans 600＋IBM Plex Sans JP 600 | IBM Plex Sans 400＋IBM Plex Sans JP 400 | IBM Plex Mono |
| P3 | Host Grotesk 600＋M PLUS 1 600 | Host Grotesk 400＋M PLUS 1 400 | M PLUS 1 Code（和文も等幅） |
| P4 | Satoshi 500（F）＋LINE Seed JP 700 | Satoshi 400（F）＋LINE Seed JP 400 | Fragment Mono |

### 遊びがある（F）

和文：見出し 0〜0.04／1.3〜1.5、本文 0〜0.06／1.75〜1.85。欧文：見出し 1.05〜1.4、本文 1.55〜1.6。

| 組 | 見出し | 本文 | 数字 |
|---|---|---|---|
| F1 | Bricolage Grotesque 800＋Mochiy Pop One 400 | Bricolage Grotesque 400＋M PLUS Rounded 1c 400・700 | — |
| F2 | Kalam 700＋Yusei Magic 400（見出しだけ） | Gabarito 400＋Kiwi Maru 400・500 | — |
| F3 | Silkscreen 400＋DotGothic16 400（16px の倍数、字間 0、`palt` なし。小さな面積だけに使い、画面全体は組まない） | Sometype Mono 400＋BIZ UDGothic 400・700 | Sometype Mono |
| F4 | Chillax 600（F）＋M PLUS Rounded 1c 800（2ウェイトに抑えるなら 700） | General Sans 400・500（F）＋M PLUS Rounded 1c 400・700 | — |

### 力強い（B）

和文：見出し 0〜0.06／1.15〜1.3、本文 0.04〜0.05／1.8〜1.85。欧文：見出し 字間 0〜-0.03／0.95〜1.05、本文 1.5〜1.55。

| 組 | 見出し | 本文 | 数字 |
|---|---|---|---|
| B1 | Unbounded 800＋Dela Gothic One 400 | Archivo 400・600＋Zen Kaku Gothic Antique 400 | Azeret Mono |
| B2 | Big Shoulders Display 800（字間 0）＋M PLUS 1p 900 | Libre Franklin 400・600＋M PLUS 1p 400 | Overpass Mono |
| B3 | Bodoni Moda 700（32px 以上）＋Zen Old Mincho 900 | Albert Sans 400・600＋Zen Kaku Gothic New 400 | — |
| B4 | Clash Display 700（F、24px 以上）＋Dela Gothic One 400 | General Sans 400・500（F）＋Zen Kaku Gothic Antique 400・700 | — |

### やわらかい（W）

和文：見出し 0.06／1.5、本文 0.06／1.9。欧文：見出し 1.15〜1.2、本文 1.65。

| 組 | 見出し | 本文 | 数字 |
|---|---|---|---|
| W1 | Young Serif 400＋Kaisei Opti 700 | Figtree 400・600＋Zen Maru Gothic 400・700 | — |
| W2 | Petrona 600＋Klee One 600 | Petrona 400＋Klee One 400 | — |
| W3 | Gambetta 500（F）＋Zen Maru Gothic 700 | Author 400（F）＋Zen Maru Gothic 400・500 | — |

### 編集的（E）

和文：見出し 0.02〜0.05／1.35〜1.45、本文 0.05〜0.06／1.95〜2.0。欧文：見出し 字間 -0.01〜-0.02／1.05〜1.15、本文 1.65〜1.7。明朝の本文は、アプリ系の小さな文字には使わない。

| 組 | 見出し | 本文 | 数字 |
|---|---|---|---|
| E1 | Newsreader 600＋Shippori Mincho B1 700 | Newsreader 400＋Shippori Mincho B1 400 | — |
| E2 | Gloock 400＋Kaisei Tokumin 800 | Source Serif 4 400・600＋Noto Serif JP 400・600 | — |
| E3 | Familjen Grotesk 700＋Zen Kaku Gothic New 700 | Spectral 400・600＋Zen Old Mincho 400 | Fragment Mono |
| E4 | Basteleur 700（O）＋源暎こぶり明朝 400（O） | Sentient 400（F）＋Zen Old Mincho 400 | — |
