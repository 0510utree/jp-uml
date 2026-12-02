# JP UML Diagrams（jp_uml 作図）

**English** | [日本語](#日本語)

## English

Draw flowcharts and sequence diagrams in your notes with a ```` ```jp_uml ```` code block. The syntax is based on Mermaid, with extensions that make it easy to write in Japanese. No dependencies: the plugin is a single `main.js`.

### Features

- **Flowcharts** (`flowchart TD` / `フロー 縦`) and **sequence diagrams** (`sequenceDiagram` / `シーケンス`). Most Mermaid flowchart syntax works: all v11 node shapes, subgraphs, `classDef` / `style` / `linkStyle`, Markdown strings, icons, click links, edge animation, themes and the hand-drawn look.
- **Unified arrow meanings**: an arrow means the same thing in every diagram type (for example `-->` is a solid arrow in sequence diagrams too).
- **Clean layout**: all lines are right-angled by default. Decision branches leave the diamond straight down and from the side, merging lines join the main line, and loops go around the outside. Decision branches without labels get "はい / いいえ" (yes / no) automatically.
- **Subgraph directions always apply**, even when nodes inside connect to the outside, and nesting works (tested up to five levels).
- **Japanese-friendly writing**: Japanese keywords (`フロー 横`, `シーケンス`, `向き 横`), color names (`赤: A B C`, `濃い青`, `薄い緑`), short participant aliases (`U=利用者`), groups written with braces (`受付 横 { 電話 --> メモ }`), and line wrapping that respects Japanese punctuation.
- **Theme-aware**: follows the Obsidian light / dark theme.
- **Export**: each diagram has buttons to save it as an SVG file next to the note, or to copy the SVG to the clipboard.

### Example

````
```jp_uml
flowchart TD
  A[Request] --> B{Approved?}
  B --> C[Done]
  B --> D[Send back]
  red: D
```
````

### Installation

- **From Community plugins**: open *Settings → Community plugins → Browse*, search for "JP UML Diagrams", install it and enable it.
- **Manually**: download `main.js`, `manifest.json` and `styles.css` from [Releases](../../releases), put them in `.obsidian/plugins/jp-uml/` in your vault, and enable the plugin.

### Privacy and permissions

- The plugin makes no network requests. Images you reference with `img:` in a diagram are loaded by Obsidian like any other image.
- It writes to the clipboard only when you click **SVGをコピー** (Copy SVG), and it creates or overwrites a file only when you click **SVGで保存** (Save SVG). The file is saved in the same folder as the note.
- JavaScript callbacks in `click` statements are never executed.

The full syntax guide below is in Japanese.

---

## 日本語

Obsidian のノートに ```jp_uml ブロックを書くと、その場で図になります。依存パッケージはなく、`main.js` 1ファイルで動きます。

**記法は Mermaid がベースです。** Mermaid の `flowchart` と `sequenceDiagram` の書き方がほぼそのまま使えます。そのうえで、次の点を変えたり足したりしています。

| | Mermaid との違い |
|---|---|
| 矢印の意味の統一 | どの図でも、矢印はフローチャートと同じ意味です。シーケンス図の `-->` は「矢印」、`--x` は「実線＋バツ」になります（Mermaid ではそれぞれ「先端なしの点線」「点線＋バツ」）。フローチャートの矢印（`-.->` `==>` `--o` `<-->` など）もシーケンス図で使えます |
| 色の名前 | 色の名前（`赤` `青` `水色` `濃い赤` `薄い青` など）を classDef なしで使えます。`赤: A B C` のように色ごとにまとめて書けます（`A:::赤`、`class A 青` も可） |
| 日本語 | 長いラベルは自動で折り返します（英単語の途中では切りません。句読点が行頭に来ないようにします）。シーケンス図のメッセージは全角の `：` でも区切れます |
| レイアウト | 条件分岐（ひし形）から出る線は、1本を真下へまっすぐ、残りを横の頂点から直角に出します。分かれた流れが戻るときは本線に横から合流します。戻りのループは外側を直角に回ります。`same A B` で、A と B を同じ段にそろえられます |
| シーケンス図の色 | `classDef` / `class` / `style` が使えます。メッセージやメモは、行末の `:::赤` で色を付けられます |
| 見た目 | 色は Obsidian のテーマに合わせて自動で切り替わります（ダークモード対応）。`theme` を指定すれば Mermaid のテーマ（`neutral` `forest` `dark` `base`）にもできます |
| アイコン | `fa:fa-user` などの Font Awesome 名は、Obsidian に入っている同じ意味のアイコン（Lucide）で描きます。`lucide:` 名もそのまま使えます |
| click | リンク（URL・ノート名）は使えます。安全のため、JavaScript のコールバックは実行しません |

対応している図：**フローチャート**と**シーケンス図**（それ以外の図は ```mermaid で書いてください）

## インストール

- **コミュニティプラグインから**：Obsidian の「設定 → コミュニティプラグイン → 閲覧」で「JP UML Diagrams」を検索してインストールし、有効にします
- **手動で**：[Releases](../../releases) から `main.js` `manifest.json` `styles.css` をダウンロードし、Vault の `.obsidian/plugins/jp-uml/` に置いて、コミュニティプラグインの一覧で有効にします

インストールしたら、ノートに次のように書くと図になります。

````
```jp_uml
フロー 縦
  A[申請] --> B{内容OK?}
  B --> C[承認]
  B --> D[差戻し]
```
````

---

## 矢印（どの図でも共通の意味）

| 書き方 | 意味 |
|---|---|
| `-->` `->>` | 矢印 |
| `---` `->` | 線（先端なし） |
| `-.->` `-->>` | 点線の矢印 |
| `-.-` | 点線 |
| `==>` | 太線の矢印 |
| `===` | 太線 |
| `--o` | 丸 |
| `--x` `-x` | バツ |
| `-)` `--)` | 非同期（開いた矢じり。`--)` は点線） |
| `<-->` `<<->>` | 双方向（`<-.->` `<==>` `<<-->>` `o--o` `x--x` も可） |
| `~~~` | 見えない線（フローチャートで、配置だけをそろえたいとき） |

フローチャートでは `-` や `=` の数を増やすと長くなります（`--->` は2段分、`-..->` も同様）。

---

## フローチャート

````
```jp_uml
フロー 縦
  申請[申請書を出す] --> 確認{内容OK？}
  確認 -->|はい| 承認(承認する)
  確認 -. いいえ .-> 差戻し
  承認 ==> 完了((完了))
  差戻し --x 申請
  完了:::緑
```
````

- 1行目は図の種類と向き。**日本語で書けます**（jp_uml の拡張）

  | 日本語 | Mermaid と同じ書き方 | 意味 |
  |---|---|---|
  | `フロー 縦`（`フロー` だけでも可） | `flowchart TD` | 上から下 |
  | `フロー 横` | `flowchart LR` | 左から右 |
  | `フロー 下から上` | `flowchart BT` | 下から上 |
  | `フロー 右から左` | `flowchart RL` | 右から左 |
  | `シーケンス` | `sequenceDiagram` | シーケンス図 |

  `フロー` の代わりに `フローチャート` `フロー図` `流れ図`、`シーケンス` の代わりに `シーケンス図` も使えます。向きは `下` `右` `上` `左` や `↓` `→` でもかまいません。subgraph の中の向きも `向き 横` のように書けます
- ノードIDは日本語でかまいません
- `%%` から行末まではコメントです。`;` で1行に複数書けます

### ノードの形

| 書き方 | 形 | | 書き方 | 形 |
|---|---|---|---|---|
| `A[ラベル]` | 四角 | | `A{ラベル}` | ひし形 |
| `A(ラベル)` | 角丸 | | `A{{ラベル}}` | 六角形 |
| `A([ラベル])` | スタジアム | | `A[/ラベル/]` `A[\ラベル\]` | 平行四辺形 |
| `A[[ラベル]]` | サブルーチン | | `A[/ラベル\]` `A[\ラベル/]` | 台形 |
| `A[(ラベル)]` | 円柱 | | `A>ラベル]` | 旗形 |
| `A((ラベル))` | 円 | | `A(((ラベル)))` | 二重丸 |

`A@{ shape: diamond, label: "判断" }` の書き方で、Mermaid v11 の形がすべて使えます（別名も可）。

| shape | 形 | | shape | 形 |
|---|---|---|---|---|
| `rect` `rounded` `stadium` `fr-rect` | 四角・角丸・スタジアム・サブルーチン | | `doc` `docs` `lin-doc` `tag-doc` | 書類・複数の書類・線付き・角折れ |
| `cyl` `h-cyl` `lin-cyl` | 円柱・横向き円柱・線付き円柱 | | `st-rect` `div-rect` `lin-rect` `tag-rect` `win-pane` | 重ねた四角・区切り・線付き・角折れ・窓 |
| `circle` `dbl-circ` `sm-circ` `fr-circ` `f-circ` | 円・二重丸・開始点・終了点・接合点 | | `tri` `flip-tri` | 三角・逆三角 |
| `diam` `hex` | ひし形・六角形 | | `fork` | フォーク／ジョイン（太い棒） |
| `lean-r` `lean-l` `trap-b` `trap-t` | 平行四辺形・台形 | | `hourglass` `bolt` `cross-circ` | 砂時計・稲妻・バツ入りの円 |
| `odd` `notch-rect` `notch-pent` `sl-rect` | 旗形・カード・ループ上限・手入力 | | `brace` `brace-r` `braces` | コメント（波かっこ） |
| `delay` `curv-trap` `bow-rect` `flag` | 遅延・表示・保存データ・紙テープ | | `text` | 枠なしの文字 |

- アイコン：`A@{ icon: "fa:user", form: "square", label: "利用者", pos: "t", h: 48 }`（`form` は `square` `circle` `rounded`、なしなら枠なし。`pos: "t"` でラベルを上に）
- 画像：`A@{ img: "https://…/a.png", label: "画像", pos: "b", w: 60, h: 60 }`

ラベルに記号を含めるときは `A["(括弧) も OK"]` のように `"` で囲みます。`<br>` で改行、`#quot;` などの文字参照も使えます。

**文字の書式**：

- Markdown 文字列：``A["`**太字** と *斜体*`"]``（`~~取り消し~~` も可。改行はそのまま改行になります）
- HTML：`<b>` `<strong>` `<i>` `<em>` `<u>` `<s>` `<br>`
- アイコン：`A[fa:fa-car 車で行く]`（ラベルの中に入れられます）

### 矢印のラベル・まとめ書き

```
A -->|ラベル| B
A -- ラベル --> B
A -. ラベル .-> B
A == ラベル ==> B
A --> B --> C          つなげて書ける
A & B --> C & D        まとめて書ける
```

矢印の上の文字（フローチャートのラベル・シーケンス図のメッセージ）には、いつも蛍光ペンのような**黄色のハイライト**が付きます。`linkStyle` などで色を付けた矢印は、その色の薄いハイライトになります。ハイライトの色は front matter の `themeVariables` の `edgeLabelBackground` で変えられます。

### subgraph（グループ）

いちばん簡単なのは、**`{ }` で囲む**書き方です（jp_uml の拡張）。

```
受付 {
  電話 --> メモ
}
受付[受付窓口] 横 {          表示名と向きも同じ行に書ける
  電話 --> メモ --> 登録
}
対応 横 { 調査 --> 回答 }     短いものは1行で
```

- `グループ名 {` で始めて、`}` だけの行で閉じます。`{` の前にはスペースを入れます（`B{確認}` のようなひし形と区別するため）
- 名前の後ろの `[…]` は表示名、その後ろは向き（`縦` `横` `下から上` `右から左`、`LR` なども可）
- 入れ子にできます。閉じ忘れや余分な `}` は、何行目かをエラーで知らせます

Mermaid と同じ書き方も使えます。

```
subgraph 社内 [社内ネットワーク]
  Web --> API
end
```

入れ子にもできます。

- **subgraph への矢印**：`A --> 社内`、`社内 --> B`、`one --> two` のように subgraph の ID へ矢印を引くと、枠の辺から枠の辺へ直角の線でつながります
- **subgraph ごとの向き**：中に `向き 横`（`direction LR`）などを書くと、その中だけ向きが変わります。**小グループの向きがいつも優先されます**（jp_uml の拡張）
  - 中のノードが外のノードと矢印でつながっていても使えます（Mermaid では無視されますが、jp_uml では使います）。外との矢印は、中のノードから枠の辺へ出て、**直角に曲がって**行き先へつながります（途中のノードを避ける位置で曲がります）
  - 入れ子にしても、それぞれの階層で書いた向きになります（縦の中に横、その中に縦…のように5階層まで確かめています）
  - 親の subgraph の中で、子の subgraph にあるノードへ矢印を書いても、そのノードは子の subgraph に入ったままです

### 条件分岐とループの線

ひし形（`{…}`）から2〜3本の線が出るときは、フローチャートらしい直角の線で描きます。

```
確認{入力OK？}
確認 -->|はい| 保存       ← 1本目：下の頂点から真下へ
確認 -->|いいえ| エラー   ← 2本目：横の頂点から真横に出て、直角に曲がる
```

- **「はい」「いいえ」は自動で付きます**（jp_uml の拡張）：ひし形から2本の線が出ていてラベルがないとき、真下へ出す線に「はい」、もう1本に「いいえ」を付けます
  - 片方だけ `-->|いいえ|` と書けば、もう片方に「はい」を補います（逆も同じ）。ほかのラベル（`-->|紙|` など）を書いたときや、3本に分かれるときは補いません
  - 英語にする：front matter の `config:` に `autoYesNo: "Yes/No"`。付けないなら `autoYesNo: false`
- 真下へ出すのは、**書いた順で最初の「先へ進む」線**です（ループで前に戻る線は、先に書いても横へ回します）。真下の行き先は、ひし形のちょうど真下に置きます
- 横へ出す線が1本なら右から、2本（3分岐）なら書いた順に左・右から出します
- 左右向き（`LR`）の図では、「真下」が右、「横」が下になります
- 途中にほかのノードがあるときは、空いているところを通って行き先の上から入ります
- 分かれた流れが同じノード（`終了` など）に戻るときは、**真下側の流れを本線**としてまっすぐ入れ、横側の線は行き先の少し手前で本線に横から合流させます（分岐から直接戻る線も同じです）
- 1本で出て1本で入るだけの一本道の流れは、まっすぐ縦にそろえます
- 前の段へ戻る線（ループ）は、ひし形からでもふつうのノードからでも、外側を直角に回って行き先の横に入ります。向きを変えた subgraph の中のループや、subgraph の奥から外のノードへ戻るループも、間のノードより外側の通り道を直角に回ります
- ひし形以外のノードから2本以上に分かれる線も、直角の線で描きます。出口から少し進んだところで横に分かれ、それぞれの行き先の真上から入ります（フォーク `fork` からは、棒の幅の中なら真下へまっすぐ出します）。`linkStyle … interpolate` や `e1@{ curve: … }` で線の形を指定した矢印は、指定どおりに描きます
- ひし形以外で2本以上の線が1つのノードに集まるときも、直角の線で描きます。行き先にいちばん近い線を本線としてまっすぐ入れ、ほかの線は行き先の少し手前で本線に横から合流させます（左右の両側から合流するときは、矢じりが重ならないよう合流する線の矢じりを省きます）

### 色・スタイル

いちばん簡単なのは、**色ごとに1行**で書く方法です。

```
赤: 差戻し
緑: 承認 完了
青：申請、確認            全角の「：」「、」も使えます
濃い青: DB
薄い黄: メモ
```

- 行の先頭に色の名前、`:` のあとに色を付けたいノードを並べます（スペース・`,`・`、` で区切る）
- ID を付けた矢印（`A e1@--> B`）や subgraph の ID も並べられます
- シーケンス図でも同じように書けます（`赤: 参加者`）
- 色の名前のかわりに、classDef で作ったクラス名も使えます（`危険: 差戻し`）

使える色の名前：

| 色 | 名前 |
|---|---|
| 赤系 | `赤` `橙`（`オレンジ`）`桃`（`ピンク`）`茶` |
| 黄・緑系 | `黄` `金` `黄緑` `緑` `青緑` |
| 青・紫系 | `水色` `青` `紺` `紫` |
| 無彩色 | `灰`（`グレー`）`黒` `白` |

- 名前の前に `濃い` を付けると塗りつぶし（文字は白）、`薄い` を付けると淡い色になります：`濃い赤` `薄い青`
- `赤色` のように「色」を付けても、`red` `dark-blue` `light-green` のような英語でもかまいません
- `style A fill:薄い黄,stroke:濃い黄` のように、色の値としても使えます

細かく指定したいときは、Mermaid と同じ書き方も使えます。

```
classDef 危険 fill:#fde2e2,stroke:#c0392b,color:#c0392b
class 差戻し 危険
完了:::緑
style DB fill:#eef4ff,stroke-dasharray:5 5
linkStyle 2 stroke:#e5484d,stroke-width:2px     2番目（0から数える）の矢印
linkStyle default stroke:#999
A e1@--> B
class e1 赤                                       ID を付けた矢印に色
```

使えるもの：`fill` `stroke` `stroke-width` `stroke-dasharray` `stroke-dashoffset` `color`（文字色）`font-weight` `font-style` `font-size` `font-family` `text-decoration` `opacity` `animation`。色の値には色の名前（`赤` など）も使えます。`classDef default …` は全ノードに効きます。

### リンク・アニメーション・線の形

```
click A "https://example.com" "ツールチップ" _blank
click B href "別のノート" "ノートを開く"
A e1@--> B
e1@{ animate: true }                 線を流れるように動かす（animation: fast / slow も可）
e1@{ curve: linear }                 この線だけ形を変える
linkStyle 0,1 interpolate step       番号で指定して形を変える
```

- `click` の行き先が `http(s)://` なら新しいウィンドウで、それ以外は Obsidian のノート名として開きます
- jp_uml では、線の形を指定しない矢印は**すべて直角の線**で描きます。曲線にしたいときは `basis` を指定します（`linkStyle 0 interpolate basis`、図全体なら front matter の `curve: basis`）
- 線の形：`basis`（曲線）`linear` `step` `stepBefore` `stepAfter` `monotoneX` `monotoneY` `natural` `cardinal` `catmullRom` `bumpX` `bumpY`
- 視差効果を減らす設定（reduced motion）のときは、アニメーションを止めます

### レイアウトの調整

| 書き方 | 効果 |
|---|---|
| `same A B C` | A・B・C を同じ段（同じ高さ。LR の図では同じ列）に並べる（jp_uml の拡張） |
| `A ---> B` | 矢印を長くして、B を1段遠くに置く |
| `A ~~~ B` | 線は描かずに、並びだけをつなげる |
| front matter の `nodeSpacing` / `rankSpacing` | ノードどうしの間隔 / 段と段の間隔 |
| front matter の `wrappingWidth` | ラベルを折り返す幅（px） |
| `padding` / `diagramPadding` | ノードの内側の余白 / 図のまわりの余白 |
| `curve` | 図全体の線の形 |
| `markdownAutoWrap: false` | Markdown 文字列を自動で折り返さない |

```
---
title: 図のタイトル
config:
  theme: forest          default（Obsidian に合わせる）/ neutral / forest / dark / base
  look: handDrawn        手書き風
  fontSize: 16           文字の大きさ（図全体を拡大・縮小）
  themeVariables:
    primaryColor: "#fde2e2"
  flowchart:
    nodeSpacing: 50
    rankSpacing: 80
    curve: linear
---
flowchart TD
```

同じ設定は `%%{init: {"theme": "forest", "flowchart": {"curve": "linear"}}}%%` の書き方でも指定できます。

**読み上げ用の説明**：`accTitle: 図の名前`、`accDescr: 説明`（複数行は `accDescr { … }`）。画面読み上げソフト向けに SVG に埋め込まれます。

---

## シーケンス図

````
```jp_uml
sequenceDiagram
  autonumber
  actor 利用者
  participant API as APIサーバ
  participant DB@{ "type": "database" }
  利用者->>+API: ログイン要求
  API->>DB: ユーザーを検索
  DB-->>API: 結果
  API-->>-利用者: トークン :::緑
  Note right of DB: 読み取り専用
```
````

- 参加者：**`A = 表示名`** と書くと、メッセージでは短い名前 `A` を使い、図には表示名が出ます（jp_uml の拡張）
  - 1行に並べられます：`U=利用者 A=受付サーバ D="在庫 データベース"`（表示名に空白を入れるときは `"…"` で囲む。全角の `＝` も可）
  - 形を変えるときは前にキーワード：`actor U = 利用者`（人の形）、`participant D@{ "type": "database" } = 在庫`（円柱）
  - Mermaid の `participant A as 表示名` もそのまま使えます。宣言しなくても、出てきた順に並びます
- メッセージ：`A->>B: 内容`。`->>+B` で B を活性化、`-->>-B` で送り手を非活性化。`activate A` / `deactivate A` も使えます
- `autonumber` で番号付き、`title タイトル` でタイトル
- メモ：`Note right of A: 内容`、`Note left of A: …`、`Note over A,B: …`
- 囲み：`loop` `alt`/`else` `opt` `par`/`and` `critical`/`option` `break`、色付きの背景は `rect rgb(200,230,255)`。どれも `end` で閉じます。入れ子にできます
- グループ：`box 色 ラベル` … `end`（中で participant を宣言します）
- 色：`赤: A` や `style A stroke:#8e4ec6` で参加者に色を付けると、その参加者の**縦線（生存線）と活性化の帯も同じ色**になります
- 全部の縦線だけの色を変える：`青: 縦線`（参加者や矢印の色はそのまま）。太さや実線にするなら `style 縦線 stroke:濃い紫,stroke-width:2,stroke-dasharray:0`。`縦線` の代わりに `生存線` `lifeline` も使えます。front matter の `themeVariables` の `actorLineColor` でも指定できます

---

## SVG で保存・コピー

図にマウスを乗せると、右上に「SVGで保存」「SVGをコピー」のボタンが出ます。

- **SVGで保存**：ノートと**同じフォルダ**に保存します
  - 名前は「ノート名-図1.svg」（ノートの中で何番目の図か）。front matter に `title:` があれば「ノート名-タイトル.svg」
  - 同じ名前のファイルがあれば上書きします（図を直してからもう一度押せば更新されます）
- **SVGをコピー**：同じ内容をクリップボードにコピーします
- どちらも、いま表示している色（Obsidian のテーマ・ダークモード）と背景色を埋め込むので、ほかのアプリで開いても同じ見た目になります

---

## エラー

書き方の誤りは、何行目の何がおかしいかを図の代わりに表示します。描けるけれど気になる点（定義されていないクラスなど）は、図の下に ⚠ で表示します。

## 未対応（今後の予定）

- `click` の JavaScript コールバック（安全のため、今後も実行しない予定です）
- `elk` レイアウトエンジン（jp_uml 独自のレイアウトで描きます）
- シーケンス図の `destroy`
- クラス図・状態遷移図・ER図など、ほかの種類の図

## ライセンス

MIT License（[LICENSE](LICENSE)）
