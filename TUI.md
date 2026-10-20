`TUI` provides low-level control over terminal input and output, cursor movement, screen buffers, and ANSI styling. It does not provide widgets, layout, focus management, or automatic rendering: your application draws and updates its own interface.

```TS
import { TUI } from '@urobbyu/tui'

const tui = new TUI({ exitOnCtrlC: false, exitOnCtrlD: false })
tui.on('data', key => {
  if (key.toString() === 'q') tui.exit()
})
tui.init().stylize({ bold: true, color: 'bright-cyan' }, 'Hello, terminal!\n')
```

## Class: `TUI`

`TUI` inherits event registration and emission methods from [`ExtendedEventEmitter`](ExtendedEventEmitter#class-extendedeventemitter).

### Event: `'data'`

- `data` [`<Buffer>`]

Emitted when input arrives.

<details><summary>Example:</summary>

```TS
tui.on('data', data => console.log(data.toString()))
```

</details>

### Event: `'resize'`

- `width` [`<number>`]
- `height` [`<number>`]

Emitted when the output terminal resizes.

<details><summary>Example:</summary>

```TS
tui.on('resize', (width, height) => {
  tui.moveTo(1, 1).writeLine(`Terminal: ${width} x ${height}`)
})
```

</details>

### Event: `'close'`

- `hadError` [`<boolean>`]

Emitted when the input stream closes.

<details><summary>Example:</summary>

```TS
tui.on('close', hadError => console.log({ hadError }))
```

</details>

### Event: `'end'`

Emitted when input ends or an enabled <kbd>Ctrl</kbd>+<kbd>C</kbd>/<kbd>Ctrl</kbd>+<kbd>D</kbd> key is received. The constructor's default listener calls [`process.exit()`], which exits the process by default.

<details><summary>Example:</summary>

```TS
tui.once('end', () => console.log('Input ended'))
```

</details>

### `new TUI([stdin[, stdout[, options]]])`

- `stdin` [`<InputStream>`](#inputstream) Input stream for keyboard data.
- `stdout` [`<OutputStream>`](#outputstream) Output stream for terminal content and dimensions.
- `options` [`<TUIOptions>`](#tuioptions) Available options are:
  - `exitOnCtrlC` [`<boolean>`] <kbd>Ctrl</kbd>+<kbd>C</kbd>. **Default:** `true`.
  - `exitOnCtrlD` [`<boolean>`] <kbd>Ctrl</kbd>+<kbd>D</kbd>. **Default:** `true`.

### `new TUI([options])`

- `options` [`<TUIStreamOptions>`](#tuistreamoptions) Available options are:
  - `stdin` [`<InputStream>`](#inputstream) Input stream for keyboard data.
  - `stdout` [`<OutputStream>`](#outputstream) Output stream for terminal content and dimensions.
  - `exitOnCtrlC` [`<boolean>`] <kbd>Ctrl</kbd>+<kbd>C</kbd>. **Default:** `true`.
  - `exitOnCtrlD` [`<boolean>`] <kbd>Ctrl</kbd>+<kbd>D</kbd>. **Default:** `true`.

Creates a TUI bound to the given streams. If omitted, the streams default to [`process.stdin`] and [`process.stdout`]. The combined options overload accepts the streams and behavior settings in one object.

<details><summary>Example:</summary>

```TS
const tui = new TUI({
  stdin: process.stdin,
  stdout: process.stdout,
  exitOnCtrlC: false,
  exitOnCtrlD: false
})
```

</details>

### `tui.sin`

- [`<InputStream>`](#inputstream) The input stream used by this instance.

<details><summary>Example:</summary>

```TS
const input = tui.sin
```

</details>

### `tui.sout`

- [`<OutputStream>`](#outputstream) The output stream used by this instance.

<details><summary>Example:</summary>

```TS
const output = tui.sout
```

</details>

### `tui.active`

- [`<boolean>`]

Whether the TUI session is initialized. Setting it to `true` calls [`tui.init()`](#tuiinitalt-raw); setting it to `false` calls [`process.exit()`] with its default argument, which exits the process if the session is active.

<details><summary>Example:</summary>

```TS
if (!tui.active) tui.active = true
```

</details>

### `tui.width`

- [`<number>`] | [`<undefined>`]

Output terminal width in columns.

<details><summary>Example:</summary>

```TS
console.log(`Columns: ${tui.width ?? 'unknown'}`)
```

</details>

### `tui.height`

- [`<number>`] | [`<undefined>`]

Output terminal height in rows.

<details><summary>Example:</summary>

```TS
console.log(`Rows: ${tui.height ?? 'unknown'}`)
```

</details>

### `tui.init([alt[, raw]])`

- `alt` [`<boolean>`] Enable the alternate screen buffer. **Default:** `true`.
- `raw` [`<boolean>`] Enable raw input mode. **Default:** `true`.
- Returns [`<this>`]

Initializes the TUI session. By default, enables the alternate screen buffer and raw input mode. When `alt` is true, moves the cursor home.

<details><summary>Example:</summary>

```TS
tui.init()
```

</details>

### `tui.exit([stop])`

- `stop` [`<boolean>`] Terminate the process after cleanup. Pass `false` to clean up without exiting. **Default:** `true`.
- Returns [`<this>`]

Restores terminal state. By default, also calls [`process.exit()`].

<details><summary>Example:</summary>

```TS
tui.exit(false)
process.stdin.pause()
```

</details>

### `tui.rawMode([is])`

- `is` [`<boolean>`] Whether raw mode should be enabled.
- Returns [`<this>`]

Enables or disables raw input mode if the stream supports it.

<details><summary>Example:</summary>

```TS
tui.rawMode(false)
```

</details>

### `tui.write(message)`

- `message` [`<any>`] Value to write.
- Returns [`<this>`]

Writes a message to [`this.sout`](#tuisout). Non-`Buffer` values are converted to strings.

<details><summary>Example:</summary>

```TS
tui.write('Working...')
```

</details>

### `tui.endl()`

- Returns [`<this>`]

Writes a newline to [`this.sout`](#tuisout).

<details><summary>Example:</summary>

```TS
tui.write('First line').endl()
```

</details>

### `tui.writeLine(message)`

- `message` [`<any>`] Value to write.
- Returns [`<this>`]

Writes a message followed by a newline to [`this.sout`](#tuisout).

<details><summary>Example:</summary>

```TS
tui.writeLine('Ready')
```

</details>

### `tui.stylize(...entries)`

- `entries` ([`<Style>`](#style) | [`<number>`] | [`<string>`] | [`<null>`])[] Style and text fragments, in output order.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.stylize()`](#tuistylizeentries-static)</sup>\
Writes text and inline styles to [`this.sout`](#tuisout).

Each entry may be a `Style`, an [SGR] code, a `string`, or `null`.

<details><summary>Example:</summary>

```TS
tui.stylize({ bold: true, color: 'green' }, 'Success', { reset: true }, '\n')
```

</details>

### `tui.progressBar(text, progress, bg, fg)`

- `text` [`<string>`] Characters that form the bar.
- `progress` [`<number>`] Completion fraction.
- `bg` [`<RGBRange>`](#rgbrange) Background gradient.
- `fg` [`<RGBRange>`](#rgbrange) Foreground gradient.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.progressBar()`](#tuiprogressbartext-progress-bg-fg-static)</sup>\
Writes a gradient-colored progress bar to [`this.sout`](#tuisout).

<details><summary>Example:</summary>

```TS
const bg: RGBRange = [[20, 20, 30], [30, 100, 120]]
const fg: RGBRange = [[80, 80, 90], [255, 255, 255]]
tui.progressBar('====================', 0.6, bg, fg)
```

</details>

### `tui.writeCode(...code)`

- `code` [`<any>`]\[] Sequence fragments.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.ESC()`](#tuiesccode-static)</sup>\
Writes an ESC sequence to [`this.sout`](#tuisout).

<details><summary>Example:</summary>

```TS
tui.writeCode('7') // Save cursor position
```

</details>

### `tui.writeCSI(...code)`

- `code` [`<any>`]\[] Sequence fragments.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.CSI()`](#tuicsicode-static)</sup>\
Writes a CSI sequence to [`this.sout`](#tuisout).

<details><summary>Example:</summary>

```TS
tui.writeCSI('2J') // Erase display
```

</details>

### `tui.setCSIBool(code, val)`

- `code` [`<string>`] CSI mode identifier.
- `val` [`<boolean>`] Enable or disable the mode.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.CSIBool()`](#tuicsiboolcode-val-static)</sup>\
Writes a CSI mode sequence. The sequence ends in `h` when enabled or `l` when disabled.

<details><summary>Example:</summary>

```TS
tui.setCSIBool('?25', false) // Hide cursor
```

</details>

### `tui.eraseBelow()`

- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.eraseBelow`](#tuierasebelow-static)</sup>\
Erases display contents below the cursor.

<details><summary>Example:</summary>

```TS
tui.eraseBelow()
```

</details>

### `tui.eraseAbove()`

- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.eraseAbove`](#tuieraseabove-static)</sup>\
Erases display contents above the cursor.

<details><summary>Example:</summary>

```TS
tui.eraseAbove()
```

</details>

### `tui.erase()`

- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.erase`](#tuierase-static)</sup>\
Erases the visible display.

<details><summary>Example:</summary>

```TS
tui.erase()
```

</details>

### `tui.eraseSaved()`

- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.eraseSaved`](#tuierasesaved-static)</sup>\
Erases saved terminal lines.

<details><summary>Example:</summary>

```TS
tui.eraseSaved()
```

</details>

### `tui.eraseRight()`

- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.eraseRight`](#tuieraseright-static)</sup>\
Erases from the cursor to the end of the current line.

<details><summary>Example:</summary>

```TS
tui.eraseRight()
```

</details>

### `tui.eraseLeft()`

- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.eraseLeft`](#tuieraseleft-static)</sup>\
Erases from the start of the current line through the cursor.

<details><summary>Example:</summary>

```TS
tui.eraseLeft()
```

</details>

### `tui.eraseLine()`

- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.eraseLine`](#tuieraseline-static)</sup>\
Erases the entire current line.

<details><summary>Example:</summary>

```TS
tui.moveTo(1, 3).eraseLine()
```

</details>

### `tui.eraseChars([amount])`

- `amount` [`<number>`] Number of characters to erase. **Default:** `1`.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.eraseChars()`](#tuierasecharsamount-static)</sup>\
Erases characters to the right of the cursor.

<details><summary>Example:</summary>

```TS
tui.eraseChars(4)
```

</details>

### `tui.eraseRect(row, col, width, height)`

- `row` [`<number>`] 1-based top row.
- `col` [`<number>`] 1-based left column.
- `width` [`<number>`] Rectangle width.
- `height` [`<number>`] Rectangle height.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.eraseRect()`](#tuieraserectrow-col-width-height-static)</sup>\
Erases a rectangular terminal area.

<details><summary>Example:</summary>

```TS
tui.eraseRect(2, 4, 10, 3)
```

</details>

### `tui.saveCursor()`

- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.saveCursor`](#tuisavecursor-static)</sup>\
Saves the current cursor position.

<details><summary>Example:</summary>

```TS
tui.saveCursor()
```

</details>

### `tui.restoreCursor()`

- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.restoreCursor`](#tuirestorecursor-static)</sup>\
Restores the saved cursor position.

<details><summary>Example:</summary>

```TS
tui.restoreCursor()
```

</details>

### `tui.cursorUp([times])`

- `times` [`<number>`] Number of rows. **Default:** `1`.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.cursorUp()`](#tuicursoruptimes-static)</sup>\
Moves the cursor up.

<details><summary>Example:</summary>

```TS
tui.cursorUp(2)
```

</details>

### `tui.cursorDown([times])`

- `times` [`<number>`] Number of rows. **Default:** `1`.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.cursorDown()`](#tuicursordowntimes-static)</sup>\
Moves the cursor down.

<details><summary>Example:</summary>

```TS
tui.cursorDown()
```

</details>

### `tui.cursorRight([times])`

- `times` [`<number>`] Number of columns. **Default:** `1`.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.cursorRight()`](#tuicursorrighttimes-static)</sup>\
Moves the cursor right.

<details><summary>Example:</summary>

```TS
tui.cursorRight(3)
```

</details>

### `tui.cursorLeft([times])`

- `times` [`<number>`] Number of columns. **Default:** `1`.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.cursorLeft()`](#tuicursorlefttimes-static)</sup>\
Moves the cursor left.

<details><summary>Example:</summary>

```TS
tui.cursorLeft()
```

</details>

### `tui.cursorNextLine([times])`

- `times` [`<number>`] Number of lines to move. **Default:** `1`.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.cursorNextLine()`](#tuicursornextlinetimes-static)</sup>\
Moves the cursor to the beginning of a subsequent line.

<details><summary>Example:</summary>

```TS
tui.cursorNextLine()
```

</details>

### `tui.cursorPrecedingLine([times])`

- `times` [`<number>`] Number of lines to move. **Default:** `1`.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.cursorPrecedingLine()`](#tuicursorprecedinglinetimes-static)</sup>\
Moves the cursor to the beginning of a preceding line.

<details><summary>Example:</summary>

```TS
tui.cursorPrecedingLine(2)
```

</details>

### `tui.cursorPosition([row[, col]])`

- `row` [`<number>`] 1-based row. **Default:** `1`.
- `col` [`<number>`] 1-based column. **Default:** `1`.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.cursorPosition()`](#tuicursorpositionrow-col-static)</sup>\
Moves the cursor to an absolute position.

<details><summary>Example:</summary>

```TS
tui.cursorPosition(4, 10)
```

</details>

### `tui.move(col, row)`

- `col` [`<number>`] Horizontal offset.
- `row` [`<number>`] Vertical offset.
- Returns [`<this>`]

Moves the cursor relative to the current position.

Negative offsets move left or up; both values must be integers.

<details><summary>Example:</summary>

```TS
tui.move(-2, 1) // Left 2 columns and down 1 row
```

</details>

### `tui.moveTo([col[, row]])`

- `col` [`<number>`] Absolute column or a horizontal fraction in `[0, 1)`. **Default:** `1`.
- `row` [`<number>`] Absolute row or a vertical fraction in `[0, 1)`. **Default:** `1`.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`tui.cursorPosition()`](#tuicursorpositionrow-col)</sup>\
Moves to an absolute terminal position. By default, moves to `(1, 1)` which is the top left corner of the screen.

Coordinates in `[0, 1)` are normalized relative to terminal width or height. Requires output dimensions.

<details><summary>Example:</summary>

```TS
tui.moveTo(0.5, 0.25) // Approximately center horizontally, one-quarter down
```

</details>

### `tui.getCursorPosition([force])`

- `force` [`<boolean>`] Temporarily enable raw mode, then restore its previous state. **Default:** `false`.
- Returns [`<Promise>`] Fulfills with the [`<Position>`](#position) array.

<sup><kbd>see ➤</kbd> [`TUI.cursorPositionReport`](#tuicursorpositionreport-static)</sup>\
Queries the terminal for the current cursor position.

Input must be in raw mode unless `force` is `true`; the promise rejects if the terminal does not respond within one second.

<details><summary>Example:</summary>

```TS
const [row, column] = await tui.getCursorPosition()
console.log(`Cursor: ${row}, ${column}`)
```

</details>

### `tui.style([null])`

- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.style()`](#tuistylenull-static)</sup>\
Resets text styling.

<details><summary>Example:</summary>

```TS
tui.style()
```

</details>

### `tui.style(options)`

- `options` [`<Style>`](#style) Style options.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.style()`](#tuistyleoptions-static)</sup>\
Applies a [Style](#style) object.

<details><summary>Example:</summary>

```TS
tui.style({ color: 'bright-yellow', bold: true })
```

</details>

### `tui.style(...codes)`

- `codes` [`<number>`]\[] [SGR] attribute codes.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.style()`](#tuistylecodes-static)</sup>\
Applies numeric [SGR] codes.

<details><summary>Example:</summary>

```TS
tui.style(1, 4) // Bold and underline
```

</details>

### `tui.cursorStyle([code])`

- `code` [`<number>`] Integer from `0` through `6`. **Default:** `0`.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.cursorStyle()`](#tuicursorstylecode-static)</sup>\
Sets the cursor style by numeric code:

| Code |        Style       |
|:----:|--------------------|
| `0`  | normal             |
| `1`  | blinking block     |
| `2`  | steady block       |
| `3`  | blinking underline |
| `4`  | steady underline   |
| `5`  | blinking bar       |
| `6`  | steady bar         |

<details><summary>Example:</summary>

```TS
tui.cursorStyle(2)
```

</details>

### `tui.cursorStyle(name)`

- `name` `'default' | 'b_block' | 'block' | 'b_underline' | 'underline' | 'b_bar' | 'bar'` Cursor style name.
- Returns [`<this>`]

<!-- TODO: Replace when #42 is complete -->
<sup><kbd>see ➤</kbd> [`TUI.cursorStyle()`](#tuicursorstylecode-static)</sup>\
Sets the cursor style by name. Names are `'default'`, `'b_block'`, `'block'`, `'b_underline'`, `'underline'`, `'b_bar'` and `'bar'`;
the `b_` forms blink.

<details><summary>Example:</summary>

```TS
tui.cursorStyle('underline')
```

</details>

### `tui.cursorVisible([is])`

- `is` [`<boolean>`] Show the cursor when true. **Default:** `true`.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.cursorVisible()`](#tuicursorvisibleis-static)</sup>\
Shows or hides the cursor.

<details><summary>Example:</summary>

```TS
tui.cursorVisible(false)
```

</details>

### `tui.altBuffer([is])`

- `is` [`<boolean>`] Use alternate buffer when true. **Default:** `true`.
- Returns [`<this>`]

<sup><kbd>see ➤</kbd> [`TUI.altBuffer()`](#tuialtbufferis-static)</sup>\
Enables or disables the alternate screen buffer.

<details><summary>Example:</summary>

```TS
tui.altBuffer(true)
```

</details>

### `TUI.fitString(str, width[, firstWidth[, wordWrap[, tabSize[, defStyle]]]])` *(static)*

- `str` [`<string>`] Text to wrap.
- `width` [`<number>`] Maximum width for subsequent lines.
- `firstWidth` [`<number>`] Maximum width for the first line. **Default:** `width`.
- `wordWrap` [`<boolean>`] Prefer word boundaries. **Default:** `true`.
- `tabSize` [`<number>`] Spaces per tab. **Default:** `4`.
- `defStyle` [`<string>`] Default [SGR] style. **Optional.**
- Returns [`<string>`]\[]

Wraps text into lines of the requested width, expanding tabs and preserving [SGR] styles.

<details><summary>Example:</summary>

```TS
const lines = TUI.fitString('A longer line of text', 10)
```

</details>

### `TUI.parseHexColor(clr)` *(static)*

- `clr` [`<HexColor>`](#hexcolor) Hexadecimal color, such as `'#f80'` or `'#ff8800'`.
- Returns [`<RGBColor>`](#rgbcolor)

Parses a short or full hexadecimal color into an [RGBColor](#rgbcolor) tuple.

<details><summary>Example:</summary>

```TS
const [red, green, blue] = TUI.parseHexColor('#f80')
```

</details>

### `TUI.progressBar(text, progress, bg, fg)` *(static)*

- `text` [`<string>`] Characters that form the bar.
- `progress` [`<number>`] Completion percent `[0, 1]`.
- `bg` [`<RGBRange>`](#rgbrange) Background RGB gradient.
- `fg` [`<RGBRange>`](#rgbrange) Foreground RGB gradient.
- Returns [`<string>`]

Creates a fixed-width progress bar from `text`, using `progress` as the completed fraction from `0` to `1`. Each character in `text` is one cell. `bg` and `fg` are RGB ranges whose first colors style empty cells and whose second colors style completed cells. A partially completed cell interpolates the background color between the `bg` endpoints and uses the nearer `fg` endpoint. The returned string includes ANSI styling and can be written repeatedly with a carriage return to update one terminal line.

<details><summary>Example:</summary>

```TS
const text = '='.repeat(20)
const bg: RGBRange = [
  TUI.parseHexColor('#14141e'),
  TUI.parseHexColor('#1e6478')
]
const fg: RGBRange = [
  TUI.parseHexColor('#50505a'),
  TUI.parseHexColor('#ffffff')
]

for (let step = 0; step <= 20; step++) {
  const progress = step / 20
  process.stdout.write(
    `\r${TUI.progressBar(text, progress, bg, fg)} ${Math.round(progress * 100)}%`
  )
}
process.stdout.write('\n')
```

</details>

### `TUI.stylize(...entries)` *(static)*

- `entries` \([`<Style>`](#style) | [`<number>`] | [`<string>`] | [`<null>`])\[] Ordered style and text fragments.
- Returns [`<string>`]

Builds a terminal-ready string by concatenating the fragments in order. [Style](#style) emits an [SGR sequence][SGR], a string is included as-is, consecutive numbers are combined as [SGR codes][SGR], and `null` emits a reset. Use strings for the text between style changes.

> [!IMPORTANT]
> This function doesn't automatically reset styles at the end, so later output continues with the style left active by the last fragment.
>
> To reset the style, pass `null`, `0` or `{ reset: true }` as last argument.

> [!IMPORTANT]
> Parts of style responsible for different visual settings may remain after applying another style.
>
> For example, if you use run\
> `stylize({ color: 'red', bold: true }, 'Err: ', { color: 'yellow' }, 'Not Found')`\
> both parts of the output will be bold:\
> ${\textbf{\color{red}{Err: }\color{yellow}{Not Found}}}$

> $\color{#ff0000}\textsf{Err: }\color{#ffff00}\textsf{Not Found}$

> $$\color{#ff0000}\textsf{Err: }\color{#ffff00}\textsf{Not Found}$$

$\color{#ff0000}\textsf{Err: }\color{#ffff00}\textsf{Not Found}$

$$\color{#ff0000}\textsf{Err: }\color{#ffff00}\textsf{Not Found}$$

<details><summary>Example:</summary>

```TS
const message = TUI.stylize(
  { color: 'green', bold: true },
  'OK',
  null,
  ' Everything is ready.'
)
console.log(`${message}`)
```

</details>

### `TUI.ESC(...code)` *(static)*

- `code` [`<any>`]\[] [ESC]-sequence fragments.
- Returns [`<string>`] <code>\`\x1B\${codes}\`</code>

<sup><kbd>\x1B</kbd> [[Escape character (ESC)]][ESC]</sup>\
Builds a [ESC] string by prefixing joined fragments with `\x1B`.

<details><summary>Example:</summary>

```TS
const save = TUI.ESC('7')
```

</details>

### `TUI.CSI(...code)` *(static)*

- `code` [`<any>`]\[] [CSI] sequence fragments.
- Returns [`<string>`] <code>\`\x1B[\${codes}\`</code>

<sup><kbd>ESC [</kbd> [[Control Sequence Introducer (CSI)]][CSI]</sup>\
Builds a [CSI] string by prefixing joined fragments with `ESC [`.

<details><summary>Example:</summary>

```TS
const clearDisplay = TUI.CSI('2J')
```

</details>

### `TUI.CSIBool(code, val)` *(static)*

- `code` [`<string>`] [CSI] mode identifier.
- `val` [`<boolean>`] Whether to enable the mode.
- Returns [`<string>`] <code>\`\x1B[\${code}\${val ? 'h' : 'l'}\`</code>

Builds a [CSI] mode string ending in `h` when true or `l` when false.

<details><summary>Example:</summary>

```TS
const hideCursor = TUI.CSIBool('?25', false) // CSI ? 25 l
```

</details>

### `TUI.eraseBelow` *(static)*

- [`<string>`] `'\x1B[0J'`

<sup><kbd>CSI 0 J</kbd> [[Erase in Display [Below] (ED), VT100]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Ps-J:Ps-=-0.1DDC)</sup>\
Escape sequence that erases display below the cursor.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.eraseBelow)
```

</details>

### `TUI.eraseAbove` *(static)*

- [`<string>`] `'\x1B[1J'`

<sup><kbd>CSI 1 J</kbd> [[Erase in Display [Above] (ED), VT100]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Ps-J:Ps-=-1.1DDD)</sup>\
Escape sequence that erases display above the cursor.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.eraseAbove)
```

</details>

### `TUI.erase` *(static)*

- [`<string>`] `'\x1B[2J'`

<sup><kbd>CSI 2 J</kbd> [[Erase in Display [All] (ED), VT100]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Ps-J:Ps-=-2.1DDE)</sup>\
Escape sequence that erases the visible display.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.erase)
```

</details>

### `TUI.eraseSaved` *(static)*

- [`<string>`] `'\x1B[3J'`

<sup><kbd>CSI 3 J</kbd> [[Erase in Display [Saved Lines] (ED), VT100]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Ps-J:Ps-=-3.1DDF)</sup>\
Escape sequence that erases saved terminal lines.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.eraseSaved)
```

</details>

### `TUI.eraseRight` *(static)*

- [`<string>`] `'\x1B[0K'`

<sup><kbd>CSI 0 K</kbd> [[Erase in Line [Right] (EL), VT100]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Ps-K:Ps-=-0.1DDD)</sup>\
Escape sequence that erases from the cursor to the end of the line.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.eraseRight)
```

</details>

### `TUI.eraseLeft` *(static)*

- [`<string>`] `'\x1B[1K'`

<sup><kbd>CSI 1 K</kbd> [[Erase in Line [Left] (EL), VT100]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Ps-K:Ps-=-1.1DDE)</sup>\
Escape sequence that erases from the start of the line through the cursor.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.eraseLeft)
```

</details>

### `TUI.eraseLine` *(static)*

- [`<string>`] `'\x1B[2K'`

<sup><kbd>CSI 2 K</kbd> [[Erase in Line [All] (EL), VT100]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Ps-K:Ps-=-2.1DDF)</sup>\
Escape sequence that erases the current line.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.eraseLine)
```

</details>

### `TUI.eraseChars([amount])` *(static)*

- `amount` [`<number>`] Number of characters. **Default:** `1`.
- Returns [`<string>`] <code>\`\x1B[\${amount}X\`</code>

<sup><kbd>CSI Ps X</kbd> [[Erase Ps Character(s) (ECH)]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Ps-X.1C98)</sup>\
Builds an escape sequence to erase characters to the right of the cursor.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.eraseChars(5))
```

</details>

### `TUI.eraseRect(row, col, width, height)` *(static)*

- `row` [`<number>`] 1-based top row.
- `col` [`<number>`] 1-based left column.
- `width` [`<number>`] Rectangle width.
- `height` [`<number>`] Rectangle height.
- Returns [`<string>`] <code>\`\x1B[\${row};\${col};\${bottom};\${right}&z\`</code>

<sup><kbd>CSI Pt ; Pl ; Pb ; Pr $ z</kbd> [[Erase Rectangular Area (DECERA), VT400+]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Pt;Pl;Pb;Pr-$-z.1FED)</sup>\
Builds an escape sequence to erase a rectangle.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.eraseRect(2, 3, 12, 4))
```

</details>

### `TUI.saveCursor` *(static)*

- [`<string>`] `'ESC 7'`

<sup><kbd>ESC 7</kbd> [[Save Cursor (DECSC), VT100]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Controls-beginning-with-ESC:ESC-7.C65)</sup>\
Escape sequence that saves the cursor position.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.saveCursor)
```

</details>

### `TUI.restoreCursor` *(static)*

- [`<string>`] `'ESC 8'`

<sup><kbd>ESC 8</kbd> [[Restore Cursor (DECRC), VT100]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Controls-beginning-with-ESC:ESC-8.C66)</sup>\
Escape sequence that restores the saved cursor position.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.restoreCursor)
```

</details>

### `TUI.cursorUp([times])` *(static)*

- `times` [`<number>`] Number of rows. **Default:** `1`.
- Returns [`<string>`] <code>\`\x1B[\${times}A\`</code>

<sup><kbd>CSI Ps A</kbd> [[Cursor Up (CUU)]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Ps-A.1C81)</sup>\
Builds a sequence to move the cursor up.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.cursorUp(2))
```

</details>

### `TUI.cursorDown([times])` *(static)*

- `times` [`<number>`] Number of rows. **Default:** `1`.
- Returns [`<string>`] <code>\`\x1B[\${times}B\`</code>

<sup><kbd>CSI Ps B</kbd> [[Cursor Down (CUD)]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Ps-B.1C82)</sup>\
Builds a sequence to move the cursor down.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.cursorDown())
```

</details>

### `TUI.cursorRight([times])` *(static)*

- `times` [`<number>`] Number of columns. **Default:** `1`.
- Returns [`<string>`] <code>\`\x1B[\${times}C\`</code>

<sup><kbd>CSI Ps C</kbd> [[Cursor Forward (CUF)]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Ps-C.1C83)</sup>\
Builds a sequence to move the cursor right.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.cursorRight(3))
```

</details>

### `TUI.cursorLeft([times])` *(static)*

- `times` [`<number>`] Number of columns. **Default:** `1`.
- Returns [`<string>`] <code>\`\x1B[\${times}D\`</code>

<sup><kbd>CSI Ps D</kbd> [[Cursor Backward (CUB)]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Ps-D.1C84)</sup>\
Builds a sequence to move the cursor left.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.cursorLeft())
```

</details>

### `TUI.cursorNextLine([times])` *(static)*

- `times` [`<number>`] Number of lines. **Default:** `1`.
- Returns [`<string>`] <code>\`\x1B[\${times}E\`</code>

<sup><kbd>CSI Ps E</kbd> [[Cursor Next Line (CNL)]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Ps-E.1C85)</sup>\
Builds a sequence to move the cursor to the beginning of a subsequent line.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.cursorNextLine())
```

</details>

### `TUI.cursorPrecedingLine([times])` *(static)*

- `times` [`<number>`] Number of lines. **Default:** `1`.
- Returns [`<string>`] <code>\`\x1B[\${times}F\`</code>

<sup><kbd>CSI Ps F</kbd> [[Cursor Preceding Line (CPL)]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Ps-F.1C86)</sup>\
Builds a sequence to move the cursor to the beginning of a preceding line.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.cursorPrecedingLine(2))
```

</details>

### `TUI.cursorPosition([row[, col]])` *(static)*

- `row` [`<number>`] Row. **Default:** `1`.
- `col` [`<number>`] Column. **Default:** `1`.
- Returns [`<string>`] <code>\`\x1B[\${row};\${col}H\`</code>

<sup><kbd>CSI Ps ; Ps H</kbd> [[Cursor Position [row;column] (CUP)]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Ps;Ps-H.1D86)</sup>\
Builds a sequence to move the cursor to an absolute 1-based position.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.cursorPosition(4, 10))
```

</details>

### `TUI.deviceStatusReport` *(static)*

- [`<string>`] `'\x1B[5n'`

<sup><kbd>CSI 5 n</kbd> [[Device Status Report (DSR), VT100]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Ps-n:Ps-=-5.1E05)</sup>\
Escape sequence that requests terminal device status.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.deviceStatusReport)
```

</details>

### `TUI.cursorPositionReport` *(static)*

- [`<string>`] `'\x1B[6n'`

<sup><kbd>CSI 6 n</kbd> [[Cursor Position Report (CPR), VT100]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Ps-n:Ps-=-6.1E06)</sup>\
Escape sequence that requests the current cursor position.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.cursorPositionReport)
```

</details>

### `TUI.style([null])` *(static)*

- Returns [`<string>`] `'\x1B[m'`

<sup><kbd>CSI m</kbd> [[Character Attributes (SGR)]][SGR]</sup>\
Builds an [SGR] reset sequence.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.style())
```

</details>

### `TUI.style(options)` *(static)*

- `options` [`<Style>`](#style) Style options.
- Returns [`<string>`] <code>\`\x1B[\${codes}m\`</code>

<sup><kbd>CSI Pm m</kbd> [[Character Attributes (SGR)]][SGR]</sup>\
Builds an [SGR] sequence for a [Style](#style) object.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.style({ color: '#ff8800', italic: true }))
```

</details>

### `TUI.style(...codes)` *(static)*

- `codes` [`<number>`]\[] [SGR] attribute codes.
- Returns [`<string>`] <code>\`\x1B[\${codes}m\`</code>

<sup><kbd>CSI Pm m</kbd> [[Character Attributes (SGR)]][SGR]</sup>\
Builds an [SGR] sequence from numeric codes.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.style(1, 4))
```

</details>

### `TUI.cursorStyle([code])` *(static)*

- `code` [`<number>`] Cursor style code. **Default:** `0`.
- Returns [`<string>`] <code>\`\x1B[\${code} q\`</code>

<sup><kbd>CSI Ps SP q</kbd> [[Set cursor style (DECSCUSR), VT520]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Ps-SP-q.1D81)</sup>\
Builds a sequence to set the cursor style by numeric code:

| Code |        Style       |
|:----:|--------------------|
| `0`  | normal             |
| `1`  | blinking block     |
| `2`  | steady block       |
| `3`  | blinking underline |
| `4`  | steady underline   |
| `5`  | blinking bar       |
| `6`  | steady bar         |

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.cursorStyle(2))
```

</details>

### `TUI.cursorVisible([is])` *(static)*

- `is` [`<boolean>`] Show cursor when true. **Default:** `true`.
- Returns [`<string>`] `'\x1B[?25h' | '\x1B[?25l'`

<sup><kbd>CSI ? 25 h</kbd> [[Show cursor (DECTCEM), VT220]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-?-Pm-h:Ps-=-2-5.1EC4)</sup>\
<sup><kbd>CSI ? 25 l</kbd> [[Hide cursor (DECTCEM), VT220]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-?-Pm-l:Ps-=-2-5.1EC8)</sup>\
Builds a sequence to show or hide the cursor.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.cursorVisible(false))
```

</details>

### `TUI.altBuffer([is])` *(static)*

- `is` [`<boolean>`] Use alternate buffer when true. **Default:** `true`.
- Returns [`<string>`] `'\x1B[?1049h' | '\x1B[?1049l'`

<sup><kbd>CSI ? 1049 h</kbd> [[Use Alternate Screen Buffer, xterm]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-?-Pm-h:Ps-=-1-0-4-9.1F85)</sup>\
<sup><kbd>CSI ? 1049 l</kbd> [[Use Normal Screen Buffer, xterm]](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-?-Pm-l:Ps-=-1-0-4-9.1F89)</sup>\
Builds a sequence to switch to the alternate buffer or normal buffer.

<details><summary>Example:</summary>

```TS
process.stdout.write(TUI.altBuffer(true))
```

</details>

### `TUI.ETX` *(static)*

- [`<Buffer>`] `*[0x03]`

<sup><kbd>alias ➤</kbd> `TUI.CTRL_C`</sup>\
Buffer containing End-of-Text (`0x03`, <kbd>Ctrl</kbd>+<kbd>C</kbd>).

<details><summary>Example:</summary>

```TS
if (key.equals(TUI.ETX)) console.log('Ctrl+C')
```

</details>

### `TUI.EOT` *(static)*

- [`<Buffer>`] `*[0x04]`

<sup><kbd>alias ➤</kbd> `TUI.CTRL_D`</sup>\
Buffer containing End-of-Transmission (`0x04`, <kbd>Ctrl</kbd>+<kbd>D</kbd>).

<details><summary>Example:</summary>

```TS
if (key.equals(TUI.EOT)) console.log('Ctrl+D')
```

</details>

### `TUI.winfix` *(static)*

Windows console mode helpers.

> [!WARNING]
> On non-Windows platforms, calling either method throws.

#### `TUI.winfix.getConsoleMode()` *(static)*

- Returns [`<number>`] Current Windows console mode.

<details><summary>Example:</summary>

```TS
const mode = TUI.winfix.getConsoleMode()
```

</details>

#### `TUI.winfix.setConsoleMode(mode)` *(static)*

- `mode` [`<number>`] Console mode value.

Sets the Windows console mode.

<details><summary>Example:</summary>

```TS
TUI.winfix.setConsoleMode(mode)
```

</details>

## Types

Types below describe values accepted or returned by the public API.

### `Style`

Object accepted by [`style()`](#tuistyleoptions-static) and [`stylize()`](#tuistylizeentries-static).

```TS
interface Style {
  color?: Color
  bgColor?: Color
  reset?: true
  /** 2 means faint */
  bold?: boolean | 2
  italic?: boolean
  /** 2 means double-underline */
  underline?: boolean | 2
  blink?: boolean
  inverse?: boolean
  invisible?: boolean
  strikethrough?: boolean
}
```

### `Color`

Color accepted by [`Style`](#style): one of the standard names, a bright-color name, a palette index from `0` to `255`, a hexadecimal string, or `'default'`.

```TS
type Color = ColorList | BrightColorList | ColorIndex | HexColor | 'default'
```

### `ColorList`

The standard color names: `'black'` | `'red'` | `'green'` | `'yellow'` | `'blue'` | `'magenta'` | `'cyan'` | `'white'`.

```TS
type ColorList = 'black' | 'red' | 'green' | 'yellow' | 'blue' | 'magenta' | 'cyan' | 'white'
```

### `BrightColorList`

String type used for bright color names, such as `'bright-cyan'`.

```TS
type BrightColorList = `bright-${ColorList}`
```

### `ColorIndex`

Numeric color value. [`style()`](#tuistyleoptions-static) accepts integer palette indexes from `0` through `255`.

```TS
type ColorIndex = number
```

### `HexColor`

Hexadecimal color string, such as `'#f80'` or `'#ff8800'`.

```TS
type HexColor = `#${string}`
```

### `Position`

Number tuple `[row, column]`. Coordinates are 1-based.

```TS
type Position = [row: number, column: number]
```

### `RGBColor`

Number tuple `[red, green, blue]` used by color parsing and progress gradients.

```TS
type RGBColor = [red: number, green: number, blue: number]
```

### `RGBRange`

Pair `[from, to]` of [`RGBColor`](#rgbcolor) values.

```TS
type RGBRange = [from: RGBColor, to: RGBColor]
```

### `InputStream`

Node.js [`Readable`](https://nodejs.org/api/stream.html#class-streamreadable) stream augmented with optional raw-mode properties.

```TS
interface InputStream extends Stream.Readable {
  isRaw?: boolean
  setRawMode?(is?: boolean): void
}
```

### `OutputStream`

Node.js [`Writable`](https://nodejs.org/api/stream.html#class-streamwritable) stream augmented with optional terminal dimensions.

```TS
interface OutputStream extends Stream.Writable {
  columns?: number
  rows?: number
}
```

### `TUIOptions`

Constructor behavior settings.

```TS
interface TUIOptions {
  exitOnCtrlC?: boolean
  exitOnCtrlD?: boolean
}
```

### `TUIStreamOptions`

Combined stream and behavior options accepted by the constructor.

```TS
interface TUIStreamOptions extends TUIOptions {
  stdin?: InputStream
  stdout?: OutputStream
}
```

[`<this>`]: #class-tui

[`<number>`]: https://developer.mozilla.org/docs/Web/JavaScript/Data_structures#number_type
[`<boolean>`]: https://developer.mozilla.org/docs/Web/JavaScript/Data_structures#boolean_type
[`<string>`]: https://developer.mozilla.org/docs/Web/JavaScript/Data_structures#string_type
[`<null>`]: https://developer.mozilla.org/docs/Web/JavaScript/Data_structures#null_type
[`<undefined>`]: https://developer.mozilla.org/docs/Web/JavaScript/Data_structures#undefined_type
[`<any>`]: https://developer.mozilla.org/docs/Web/JavaScript/Data_structures#Data_types

[`<Buffer>`]: https://nodejs.org/api/buffer.html#class-buffer
[`<Promise>`]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise
[`process.stdin`]: https://nodejs.org/api/process.html#processstdin
[`process.stdout`]: https://nodejs.org/api/process.html#processstdout
[`process.exit()`]: https://nodejs.org/api/process.html#processexitcode

[ESC]: https://gist.github.com/fnky/458719343aabd01cfb17a3a4f7296797
[CSI]: https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-C1-lparen-8-Bit-rparen-Control-Characters:ESC-%5B.116B
[SGR]: https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h4-Functions-using-CSI-_-ordered-by-the-final-character-lparen-s-rparen:CSI-Pm-m.1CA7
