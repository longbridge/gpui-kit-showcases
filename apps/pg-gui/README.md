# pg-gui

A small desktop app for editing and executing PostgreSQL scripts.

## Features

- **SQL editor** — tree-sitter highlighting,
  line numbers, find and replace
- **Language support** — completions,
  hover, diagnostics and formatting from the embedded Postgres Language Server
- **Executing scripts** — `cmd-enter` runs
  the selection or the statement at the cursor into a virtualized result table
- **Copying from the results grid** — `cmd-c`
  on a cell, row or column
- **Message log** — per-statement timings and
  the server's own `RAISE NOTICE` output
- **Transactions** — per-tab autocommit,
  Commit / Rollback, Cancel Query
- **Exporting results** — every row as CSV or as a
  runnable `INSERT` script
- **Database object browser** — `cmd-1` for
  schemas, tables, views, routines, sequences and types
- **Go to Definition** — cmd-click a name
  in the editor to open its source
- **Query plan flame graph** — `cmd-e`, or
  `cmd-shift-e` with `EXPLAIN (ANALYZE, BUFFERS)`
- **PL/pgSQL step debugging** — `cmd-shift-d`,
  breakpoints, variables and call stack via pldebugger
- **Connection manager** — named connections,
  inline Test Connection, tabs and output parked per connection
- **Opening and saving scripts** — native dialogs,
  one tab per file, dirty and changed-on-disk prompts
- **Palette** — `cmd-p` finds a file in the
  working folder; `>` switches it to snippets, `:` to commands
- **Snippets** — `New:` templates with tab stops,
  extendable with your own `.sql` files
- **Creating scripts in place** — the "+" on
  the files panel's title row or on a folder
- **Running scripts from the files panel** —
  `cmd-shift-enter` for a batch that stops at the first failure
- **Themes** — Catppuccin Mocha and Latte, or
  follow the system
- **AI completion** (optional) — complete
  the SQL at the cursor with the Claude API

## AI completion

Set an API key to enable Edit ▸ AI Complete: either `ai_api_key` in
`config.json` or the `ANTHROPIC_API_KEY` environment variable:

Place the cursor where you want a completion and press `cmd-i`.

## Keybindings

Every command also lives in the application menu bar. Press `cmd-h` (macOS)
or `F1` (Linux) in the app to see this list in a dialog. On Linux, `cmd` is
`ctrl` throughout.

| Key | Action |
| --- | --- |
| `cmd-enter` / `ctrl-enter` | Run the selection or the statement at the cursor |
| `cmd-shift-enter` / `ctrl-shift-enter` | Run the scripts selected in the files panel |
| `cmd-i` / `ctrl-space` | AI complete at cursor |
| `cmd-e` / `cmd-shift-e` | Explain the statement / explain it with ANALYZE (runs it) |
| `cmd-shift-f` | Format the script |
| `cmd-/` | Comment or uncomment the line / selection |
| `cmd-j` / `cmd-k` | Next / previous problem (errors first, then warnings) |
| `cmd-f` / `ctrl-f` | Find in the script |
| `cmd-r` / `ctrl-r` | Find and replace in the script |
| `cmd-p` | Go to a file; type `>` for snippets, `:` for commands |
| `cmd-shift-p` | Run a command |
| `cmd-t` | New script tab |
| `cmd-w` | Close the tab |
| `ctrl-tab` / `ctrl-shift-tab` | Next / previous tab |
| `cmd-o` | Open a `.sql` file |
| `cmd-s` | Save (Save As on first save) |
| `cmd-1` | Show or hide the database browser |
| `cmd-b` / `cmd-2` | Show or hide the files panel |
| `cmd-3` | Show or hide the results panel |
| `cmd-c` (results grid) | Copy the selected cell, row or column |
| `shift-click` / `cmd-click` (results grid) | Select a range of rows / toggle one row |
| `cmd-a` (results grid) | Select every result row, across all pages |
| `escape` (results grid) | Clear the row selection |
| `cmd-shift-d` | Start debugging a routine |
| `F10` / `F11` | Step over / step into |
| `F5` / `shift-F5` | Continue / stop debugging |
| `cmd-,` | Open `config.json` in the system editor |
| `cmd-plus` / `cmd-minus` | Zoom in / out |
| `cmd-0` | Reset zoom |
| `cmd-h` / `F1` | Show the command help dialog |
| `cmd-q` | Quit |
