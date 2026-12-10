# term

`hirsel.ai/term@1` formats terminal text with no capability grants. It depends only on `std@1`.

- `term.paint(text, style, on)` wraps styled text in an ANSI SGR sequence and a reset. A
  `term.Style` has an optional foreground color and bold, dim and underline flags.
- `term.sanitize(text)` makes C0 and C1 controls and the bidi embedding, override and isolate
  controls visible. It preserves tabs and newlines.
- `term.width(text)` counts display columns and skips CSI, OSC and two-scalar escape sequences.
  `term.char_width(scalar)` counts one scalar. Combining marks, format characters and controls
  take zero columns. Wide and fullwidth scalars take two. All others take one.

Width uses the pinned Unicode 18.0 East Asian Width table in `width.hirsel`. Regenerate it with
`tools/width_table.py`. The table's Unicode version must match `std.char.UNICODE_VERSION`.
