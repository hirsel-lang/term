# term

`hirsel.ai/term@1` formats terminal text with no capability grants. It depends only on `std@1`.
Nothing in it reads the environment or a stream: callers pass in what they read.

## Styles, sanitizing and width (`term`)

- `term.paint(text, style, on)` wraps styled text in an ANSI SGR sequence and a reset. A
  `term.Style` has an optional foreground color and bold, dim and underline flags.
- `term.sanitize(text)` makes C0 and C1 controls and the bidi embedding, override and isolate
  controls visible. It preserves tabs and newlines.
- `term.width(text)` counts display columns and skips escape sequences: CSI, the OSC, DCS, SOS,
  PM and APC strings, `nF` escapes such as `ESC ( B`, and other two-scalar escapes.
  `term.char_width(scalar)` counts one scalar. Combining marks, format characters and controls
  take zero columns. Wide and fullwidth scalars take two. All others take one.
- `term.escape_end(text, at)` gives the byte offset after the escape that `term.width`
  skips at byte offset `at`. It returns `at` unchanged if no escape begins there. This lets
  callers retain the original bytes while cutting or measuring styled text.

## Colour policy (`term.color_policy`)

- `resolve_color(choice, is_tty, no_color_env, clicolor_force, term_env)` decides whether to
  colour. `ColorChoice` is `Auto`, `Always` or `Never`. Under `Auto`, a non-empty `NO_COLOR`
  wins, then a `CLICOLOR_FORCE` other than `0`, then an unset, empty or `dumb` `TERM` turns
  colour off, and otherwise colour follows `is_tty`. Pass each variable's value or `None`.
- `strip_ansi(text)` removes the escape sequences `term.width` skips.
  `visible_width(text)` is `term.width(text)`.

## Wrapping and padding (`term.wrap`)

- `wrap_lines(text, width)` and `wrap_text(text, width)` wrap greedily at spaces to `width`
  columns. A word wider than the line is split, and a line that ends inside an SGR style ends
  with a reset that the next line reopens. `split_lines(text)` does the same without wrapping.
- `truncate_visible(text, width, ellipsis)` cuts to `width` columns and keeps every escape.
- `pad_visible_left`, `pad_visible_right` and `pad_visible_center` pad with spaces on the left
  (right-aligning), on the right, or on both sides.

## Tables, trees and panels

- `term.table`: `new(headers)`, `add_row(mut t, cells)` and `render(t)`. Columns align `Left`,
  `Right` or `Center`. Borders are `Plain`, `Compact`, `Ascii`, `Rounded` or `Markdown`. An
  optional `max_width` caps each column, and wider cells `Wrap` or `Truncate` with `…`. Short
  rows get empty cells.
- `term.tree`: `leaf(label)`, `node(label, children)` and `render(root, guides)` with `Unicode`
  (`├── └── │`) or `Ascii` (`|-- \-- |`) guides. Multi-line labels stay under their guide.
- `term.box`: `render(body, panel)` frames text, with an optional title, padding and fixed
  width, in `Square`, `Rounded`, `Heavy`, `Double` or `Ascii` borders. `callout(title, body,
  frame)` draws a bar beside the text. `key_values(rows)` and `summary(title, rows, frame)` lay
  out aligned key-value pairs.

Rendered blocks end each line with `\n` and never end a line with a space. Text is printed as
given, so pass foreign text through `term.sanitize` first.

```hirsel
let mut t = term.table.new(["Package", "Version"])
t.aligns = [term.table.Left, term.table.Right]
term.table.add_row(mut t, ["term", "1.1.0"])
let out = term.box.render(term.table.render(t), term.box.panel())
```

Width uses the Unicode 18.0 width tables in `width.hirsel`, made from the pinned East Asian Width
data and the categories of `std.char`. Regenerate them from a
directory `DIR` under the repository holding `EastAsianWidth.txt` with
`cd tools/width_table && hirsel run . --frozen -- --write DIR` (`--check` verifies them). Their
Unicode version must match `std.char.UNICODE_VERSION`.
