# JP UML Diagrams

A guide in Japanese is available in [README.ja.md](README.ja.md).

Draw flowcharts, sequence diagrams, class diagrams, state diagrams, ER diagrams, file trees, mind maps, Gantt charts, pie charts and timelines in your Obsidian notes with a ```` ```jp_uml ```` code block.
The syntax is based on Mermaid, with extensions that make diagrams easy to write in Japanese.
The plugin has no dependencies: everything runs from a single `main.js`, on desktop and mobile.

## Features

- **More diagram types.** State diagrams (`stateDiagram`), ER diagrams (`erDiagram`) with crow's foot notation, mind maps (`mindmap`) with colored branches on both sides, and Gantt charts (`gantt`) with weekends, milestones and a today line. The syntax follows Mermaid.
- **Templates and Mermaid conversion.** Insert a starter diagram with a command, or convert ```` ```mermaid ```` blocks in a note to ```` ```jp_uml ```` (the sequence diagram arrows whose meaning differs are rewritten).
- **File trees.** Draw a folder and file structure from an indented list, or paste the output of the `tree` command as is. Folders and files get icons, comments line up in a column, and you can color items by name, by extension or by kind.
- **Class diagrams.** Classes with attributes and methods, all UML relationship types, cardinality, annotations, generics, namespaces and notes, drawn with the same clean right-angled layout.
- **Flowcharts and sequence diagrams.** Most Mermaid flowchart syntax works: all v11 node shapes, subgraphs, `classDef` / `style` / `linkStyle`, Markdown strings, icons, images, click links, edge animation, curve styles, themes and the hand-drawn look.
- **One meaning per arrow.** An arrow means the same thing in every diagram type. For example, `-->` is a solid arrow in sequence diagrams too.
- **Clean, right-angled layout.** All lines are right-angled by default. A decision diamond sends one branch straight down and the other out of its side; merging lines join the main line; loops go around the outside.
- **Automatic yes / no labels.** When a decision has two unlabeled branches, they are labeled yes and no in Japanese. You can change the words or turn this off.
- **Subgraph directions always apply**, even when nodes inside are connected to nodes outside. Nested subgraphs keep their own directions (tested up to five levels).
- **Japanese-friendly writing.** Japanese keywords, Japanese color names, short participant aliases, groups written with braces, and line wrapping that respects Japanese punctuation.
- **Follows your theme.** Colors follow the Obsidian light or dark theme.
- **Trees to folders and back.** A file tree can create its folders and empty files in your vault, and a folder can be turned into a file tree.
- **Completion.** Typing inside a ```` ```jp_uml ```` block suggests diagram types, keywords, color names and the names in the diagram.
- **Export.** Each diagram has buttons to save it as an SVG file next to the note, or to copy the SVG to the clipboard.

To have an AI assistant write diagrams for you, give it [AI_CHEATSHEET.md](AI_CHEATSHEET.md) (a compact syntax sheet for AI, in Japanese).

## Installation

- **From Community plugins:** open *Settings > Community plugins > Browse*, search for "JP UML Diagrams", install it and enable it.
- **Manually:** download `main.js`, `manifest.json` and `styles.css` from [Releases](../../releases), put them in `.obsidian/plugins/jp-uml/` in your vault, and enable the plugin in *Settings > Community plugins*.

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

The first line sets the diagram type.

| Syntax | Meaning |
|---|---|
| `flowchart TD` (or `TB`, `graph TD`) | Flowchart, top to bottom |
| `flowchart LR` | Flowchart, left to right |
| `flowchart BT` | Flowchart, bottom to top |
| `flowchart RL` | Flowchart, right to left |
| `sequenceDiagram` | Sequence diagram |
| `classDiagram` (add `direction LR` for left to right) | Class diagram |
| `tree` | File tree (folder structure) |
| `stateDiagram` / `stateDiagram-v2` | State diagram |
| `erDiagram` | ER diagram |
| `mindmap` | Mind map |
| `gantt` | Gantt chart |
| `pie` | Pie chart |
| `timeline` | Timeline |

Each keyword also has a Japanese equivalent; see [README.ja.md](README.ja.md).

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

Every Mermaid v11 shape is available with `A@{ shape: doc, label: "Report" }`. Icons and images work too: `A@{ icon: "fa:user", form: "circle", label: "User" }`, `A@{ img: "https://example.com/a.png", w: 60, h: 60 }`.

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

When a diamond has two outgoing branches, the first forward branch goes straight down and is labeled "yes" in Japanese. The other leaves from the side and is labeled "no". If you label only one branch with the Japanese yes or no, the other one is filled in.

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

Color names: `red` `orange` `yellow` `gold` `lime` `green` `teal` `sky` `blue` `navy` `purple` `pink` `brown` `gray` `black` `white`, plus their Japanese names. Prefix a color with `dark-` for a filled node with white text, or with `light-` for a pale node.

Mermaid styling also works: `classDef`, `class`, `A:::name`, `style`, `linkStyle`, and `linkStyle 0 interpolate basis` for curved lines.

### Sequence diagrams

- **Participants:** `A = Display name` declares a short name for messages and a display name for the diagram. You can put several on one line: `U=User A="Web server"`. Mermaid's `participant A as Name`, `actor A` and `participant D@{ "type": "database" }` also work.
- **Messages:** `A->>B: text`. Use `+` / `-` to activate and deactivate (`A->>+B: text`, `B-->>-A: text`).
- `autonumber`, `title`, `Note right of A: text`, `Note over A,B: text`.
- **Blocks:** `loop`, `alt` / `else`, `opt`, `par` / `and`, `critical` / `option`, `break`, `rect rgb(200, 230, 255)`, `box`. Each one ends with `end`.
- **Colors:** coloring a participant (`red: A`) also colors its lifeline. Use `blue: lifeline` to color every lifeline at once.
- **Block frame colors:** add a color to the end of a block line (`alt Success :::green`), color every block of one kind with `alt: red` (or `red: alt`), or color every block frame with `block: red` (or `red: block`). A color written on the block line wins over a color for its kind, which wins over a color for all blocks.
- **Note headings:** start a line of a note with `#`, `##`, `###` (as in Markdown) to make it a heading. Use `<br>` for line breaks: `Note over A,B: # Important<br>Check this first`. Color notes by heading level with lines like `red: #` and `blue: ##` (or `#: red`).

### Class diagrams

````
```jp_uml
classDiagram
  Animal <|-- Duck
  Animal <|-- Fish
  Animal : +int age
  Animal : +isMammal() bool
  class Duck {
    +String beakColor
    +swim()
  }
  Customer "1" --> "*" Ticket : buys
```
````

- **Classes:** `class Name`, `class Name { members }`, or `Name : member`. Generics use tildes: `class Square~Shape~`, `List~int~`. A display label: `class A["Label"]`.
- **Members:** a member with `(` is a method; anything else is an attribute. Visibility `+` `-` `#` `~` is shown as written. A trailing `$` means static (underlined), `*` means abstract (italic). A return type goes after the parentheses: `getPoints() List~int~`.
- **Annotations:** `<<interface>>` inside the class block, or `<<interface>> Name` on its own line. `<<abstract>>` also shows the class name in italics.
- **Relationships:**

| Syntax | Meaning |
|---|---|
| `A <\|-- B` | Inheritance (B extends A) |
| `A *-- B` | Composition |
| `A o-- B` | Aggregation |
| `A <-- B` | Association |
| `A -- B` | Link (solid) |
| `A <.. B` | Dependency |
| `A <\|.. B` | Realization |
| `A .. B` | Link (dashed) |
| `A ()-- B` | Lollipop interface |

  The markers can also be on the right (`B --|> A`), and both ends can have one. When a triangle or a diamond is only on the right, the diagram is flipped so the parent or the whole is drawn on top.
- **Labels and cardinality:** `A "1" --> "*" B : label`.
- **Namespaces:** `namespace Name { class A ... }`.
- **Notes:** `note for A "text"` or `note "text"`. Use `\n` for a line break.
- **Styles:** color lines (`red: A`), `classDef`, `style`, `cssClass "A,B" name`, `class A:::name`. Links: `link A "url"` or `click A href "url"`.

### File trees

````
```jp_uml
tree
my-app/
  src/            # source code
    main.ts       # entry point
    utils.ts
  public/
    index.html
  package.json
  README.md
```
````

- **Nesting:** indentation sets the parent. Any indent width works, and tabs count as four spaces. The output of the `tree` command (with its box-drawing lines) and Markdown lists (`- name`) can be pasted as they are.
- **Folders:** a name ending with `/` is a folder, and so is any item that has children. `...` draws a muted "more items" row.
- **Comments:** text after ` # `, ` // ` or ` <- ` is shown as a comment, aligned in a column on the right.
- **Colors:** put `:::red` at the end of an item line, or write color lines below the tree: `red: src main.ts` (or `src: red`). Color every folder or file with `folder: blue` and `file: gray`, every file with an extension with `.md: purple`, the branch lines with `line: gray`, and the comments with `comment: green`. A target can also be a path such as `src/main.ts`.
- **Priority:** `style` > `:::color` on the line > color by name > color by extension > color by kind.
- **Create the folders and files:** the "Create folders and files" button on a file tree creates the folders and empty files under the note's folder. You see the list before anything is created. Existing items are left as they are, nothing is overwritten, and `...` rows are skipped.
- **Make a tree from a folder:** right-click a folder in the file explorer and choose "Copy as tree diagram" (the menu item is in Japanese), or run the command to insert the tree of a folder at the cursor. `.git`, `.obsidian`, `.trash` and `node_modules` are skipped. Items past 500, or deeper than 12 levels, become `...`.
- Quote names that contain symbols: `"a # b.md"`.

### Configuration

Use YAML front matter or `%%{init: {...}}%%`, as in Mermaid:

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

## Saving and copying SVG / PNG

Hover over a diagram to show three buttons:

- **Save SVG:** saves the diagram in the same folder as the note. The file is named after the note and the position of the diagram in the note, or after the diagram title when it has one. A file with the same name is overwritten.
- **Save PNG:** saves a PNG image at twice the size, next to the note.
- **Copy SVG:** copies the SVG to the clipboard.

(The button labels are currently shown in Japanese.)

Both embed the current theme colors as plain SVG attributes (no CSS), so the SVG looks the same in other apps, including Excel, Word and PowerPoint.

## Privacy and permissions

- The plugin makes no network requests. Obsidian loads images referenced with `img:` like any other image.
- The plugin writes to the clipboard only when you click **Copy SVG**, and creates or overwrites a file only when you click **Save SVG**.
- JavaScript callbacks in `click` statements are never run. Links (URLs and note names) work.

## Errors

When the syntax is wrong, the diagram is replaced by a message saying which line has the problem. Minor issues, such as an undefined class, are shown as warnings below the diagram.

## Not supported

- Diagram types other than flowcharts, sequence diagrams and class diagrams (use ```` ```mermaid ```` for those)
- The `elk` layout engine
- `destroy` in sequence diagrams

## License

MIT License (see [LICENSE](LICENSE))
