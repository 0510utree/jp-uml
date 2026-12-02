# JP UML Diagrams

**English** | [日本語](README.ja.md)

Draw flowcharts and sequence diagrams in your Obsidian notes with a ```` ```jp_uml ```` code block.
The syntax is based on Mermaid, with extensions that make diagrams easy to write in Japanese.
The plugin has no dependencies: everything runs from a single `main.js`, on desktop and mobile.

## Features

- **Flowcharts and sequence diagrams.** Most Mermaid flowchart syntax works: all v11 node shapes, subgraphs, `classDef` / `style` / `linkStyle`, Markdown strings, icons, images, click links, edge animation, curve styles, themes and the hand-drawn look.
- **One meaning per arrow.** An arrow means the same thing in every diagram type. For example, `-->` is a solid arrow in sequence diagrams too.
- **Clean, right-angled layout.** All lines are right-angled by default. A decision diamond sends one branch straight down and the other out of its side; merging lines join the main line; loops go around the outside.
- **Automatic yes / no labels.** When a decision has two unlabeled branches, they get "はい" (yes) and "いいえ" (no). You can switch the words or turn this off.
- **Subgraph directions always apply**, even when nodes inside are connected to nodes outside. Nested subgraphs keep their own directions (tested up to five levels).
- **Japanese-friendly writing.** Japanese keywords, Japanese color names, short participant aliases, groups written with braces, and line wrapping that respects Japanese punctuation.
- **Follows your theme.** Colors follow the Obsidian light or dark theme.
- **Export.** Each diagram has buttons to save it as an SVG file next to the note, or to copy the SVG to the clipboard.

## Installation

- **From Community plugins:** open *Settings → Community plugins → Browse*, search for "JP UML Diagrams", install it and enable it.
- **Manually:** download `main.js`, `manifest.json` and `styles.css` from [Releases](../../releases), put them in `.obsidian/plugins/jp-uml/` in your vault, and enable the plugin in *Settings → Community plugins*.

## Quick start

````
```jp_uml
flowchart TD
  A[Request] --> B{Approved?}
  B --> C[Done]
  B --> D[Send back]
  D --> A
  red: D
```
````

````
```jp_uml
sequenceDiagram
  U=User A="Web server" D=Database
  U->>A: Log in
  A->>D: Find user
  D-->>A: Result
  A-->>U: Token
```
````

## Syntax

### Diagram type and direction

The first line sets the diagram type. Each English keyword has a Japanese equivalent.

| English (Mermaid) | Japanese | Meaning |
|---|---|---|
| `flowchart TD` (or `TB`, `graph TD`) | `フロー 縦` | Flowchart, top to bottom |
| `flowchart LR` | `フロー 横` | Flowchart, left to right |
| `flowchart BT` | `フロー 下から上` | Flowchart, bottom to top |
| `flowchart RL` | `フロー 右から左` | Flowchart, right to left |
| `sequenceDiagram` | `シーケンス` | Sequence diagram |

### Arrows (the same in every diagram)

| Syntax | Meaning |
|---|---|
| `-->` `->>` | Arrow |
| `---` `->` | Line without a head |
| `-.->` `-->>` | Dotted arrow |
| `-.-` | Dotted line |
| `==>` | Thick arrow |
| `===` | Thick line |
| `--o` | Circle head |
| `--x` `-x` | Cross head |
| `-)` `--)` | Asynchronous (open head; `--)` is dotted) |
| `<-->` `<<->>` | Both directions (also `<-.->`, `<==>`, `o--o`, `x--x`) |
| `~~~` | Invisible link (flowcharts only, for alignment) |

In flowcharts, more dashes make a longer link (`--->` spans two ranks).

### Flowchart nodes

| Syntax | Shape |
|---|---|
| `A[text]` | Rectangle |
| `A(text)` | Rounded rectangle |
| `A([text])` | Stadium |
| `A[[text]]` | Subroutine |
| `A[(text)]` | Cylinder |
| `A((text))` | Circle |
| `A(((text)))` | Double circle |
| `A{text}` | Diamond (decision) |
| `A{{text}}` | Hexagon |
| `A[/text/]` `A[\text\]` | Parallelogram |
| `A[/text\]` `A[\text/]` | Trapezoid |
| `A>text]` | Flag |

Every Mermaid v11 shape is available with `A@{ shape: doc, label: "Report" }`. Icons and images work too: `A@{ icon: "fa:user", form: "circle", label: "User" }`, `A@{ img: "https://…/a.png", w: 60, h: 60 }`.

Labels can use Markdown strings (``A["`**bold** and *italic*`"]``), HTML tags (`<b>`, `<i>`, `<u>`, `<s>`, `<br>`) and icons (`A[fa:fa-car Drive]`). Font Awesome names are drawn with the matching Obsidian (Lucide) icon.

### Edge labels and chaining

```
A -->|label| B
A -- label --> B
A --> B --> C
A & B --> C & D
```

Edge labels always get a highlighter-style background. You can change its color with the `edgeLabelBackground` theme variable.

### Decisions

When a diamond has two outgoing branches, the first forward branch goes straight down and gets "はい" (yes). The other leaves from the side and gets "いいえ" (no). If you label only one branch with はい or いいえ, the other one is filled in.

To use other words, add `autoYesNo: "Yes/No"` under `config:` in the front matter. Use `autoYesNo: false` to turn the labels off.

### Subgraphs (groups)

```
subgraph Office [Office network]
  direction LR
  Web --> API
end
```

The same group, written with braces (jp_uml extension):

```
Office[Office network] LR {
  Web --> API
}
Support LR { Research --> Answer }
```

- Leave a space before `{`. That is how a group is told apart from a diamond like `B{text}`.
- A subgraph's direction always applies, even when its nodes connect to the outside.
- An arrow to a subgraph ID (`A --> Office`, `one --> two`) connects to the edge of the box.

### Colors and styles

Write one line per color, then list the nodes to color (jp_uml extension):

```
red: D
green: C E
dark-blue: DB
light-yellow: Memo
```

Color names: `red` `orange` `yellow` `gold` `lime` `green` `teal` `sky` `blue` `navy` `purple` `pink` `brown` `gray` `black` `white`, plus their Japanese names (`赤`, `青`, …). Prefix a color with `dark-` / `濃い` for a filled node with white text, or with `light-` / `薄い` for a pale node.

Mermaid styling also works: `classDef`, `class`, `A:::name`, `style`, `linkStyle`, and `linkStyle … interpolate basis` for curved lines.

### Sequence diagrams

- **Participants:** `A = Display name` declares a short name for messages and a display name for the diagram. You can put several on one line: `U=User A="Web server"`. Mermaid's `participant A as Name`, `actor A` and `participant D@{ "type": "database" }` also work.
- **Messages:** `A->>B: text`. Use `+` / `-` to activate and deactivate (`A->>+B: …`, `B-->>-A: …`).
- `autonumber`, `title`, `Note right of A: …`, `Note over A,B: …`.
- **Blocks:** `loop`, `alt` / `else`, `opt`, `par` / `and`, `critical` / `option`, `break`, `rect rgb(…)`, `box`. Each one ends with `end`.
- **Colors:** coloring a participant (`red: A`) also colors its lifeline. Use `blue: lifeline` to color every lifeline at once.

### Configuration

Use YAML front matter or `%%{init: …}%%`, as in Mermaid:

```
---
title: Approval flow
config:
  theme: forest        # default (follows Obsidian), neutral, forest, dark, base
  look: handDrawn
  fontSize: 16
  autoYesNo: "Yes/No"
  flowchart:
    nodeSpacing: 50
    rankSpacing: 80
    curve: basis       # make every line curved
---
```

## Saving and copying SVG

Hover over a diagram to show two buttons:

- **SVGで保存 (Save SVG):** saves the diagram in the same folder as the note, as `<note>-図1.svg`, or as `<note>-<title>.svg` when the diagram has a title. A file with the same name is overwritten.
- **SVGをコピー (Copy SVG):** copies the SVG to the clipboard.

Both embed the current theme colors, so the SVG looks the same in other apps.

## Privacy and permissions

- The plugin makes no network requests. Obsidian loads images referenced with `img:` like any other image.
- The plugin writes to the clipboard only when you click **SVGをコピー**, and creates or overwrites a file only when you click **SVGで保存**.
- JavaScript callbacks in `click` statements are never run. Links (URLs and note names) work.

## Errors

When the syntax is wrong, the diagram is replaced by a message saying which line has the problem. Minor issues, such as an undefined class, are shown below the diagram with ⚠.

## Not supported

- Diagram types other than flowcharts and sequence diagrams (use ```` ```mermaid ```` for those)
- The `elk` layout engine
- `destroy` in sequence diagrams

## License

MIT License (see [LICENSE](LICENSE))
