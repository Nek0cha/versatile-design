# 抑制コメントの置き場所

抑制コメント `design-lint-disable-next-line <ルール名> -- <理由>` は、lint が報告した行番号の**すぐ上の行**に書く。抑制が効くのは次の1行だけであり、要素や宣言のまとまり全体には効かない。

| ルール | 報告される行（この行のすぐ上に書く） |
|---|---|
| `text-arrow`、`emoji-icon` | 矢印や絵文字の文字そのものがある行。複数行にわたる要素では、開始タグの行ではなく、その文字がある子の行 |
| `gradient-text`、`mono-label`、`rounded-accent-rail`（CSS） | 宣言のまとまりの `{` がある行。セレクタと `{` が同じ行ならセレクタの行、`{` だけを次の行に書いた場合はその `{` の行 |
| `gradient-text`、`purple-blue-gradient`、`mono-label`、`rounded-accent-rail`（クラス） | `className=`（または `class=`）がある行 |
| `purple-blue-gradient`（CSS） | `linear-gradient(` などのグラデーション関数がある行 |
| `default-favicon` | ファビコンの指定がない場合は `<head>` の行、雛形のファビコンを指す場合はその `<link` の行 |
| 上記以外 | 該当するクラス名、宣言、`<select`、`type="number"` がある行 |

- コメントの形式は `//`、`/* */`、`<!-- -->` のどれでもよい。JSX の子要素の中では `{/* design-lint-disable-next-line text-arrow -- 理由 */}` のように波括弧で囲む。
- `no-reduced-motion` はプロジェクト全体を見るルールであり、抑制コメントでは消えない。`references/motion-web.md` の6節に従って対応を書く。
- 理由（`--` の後ろ）のない抑制コメントは無効になり、それ自体が `suppression-without-reason` として報告される。
