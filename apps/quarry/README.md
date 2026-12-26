# Quarry

Quarry is an open-source database client built with Rust and GPUI Kit. It connects to PostgreSQL, MySQL, MariaDB, Microsoft SQL Server, SQLite, CockroachDB, YugabyteDB, TiDB, Redis and MongoDB, with no account or license key.

![Quarry showing the orders table in its data grid, with the selected row's fields in the right pane](preview0.png)

## Browse and edit data

Tables open in a grid with sorting, paging and filters. The pane on the right shows every field of the selected row. Edits, new rows and deletions are staged and colored until you commit or discard them, and you can preview their SQL first. Columns, indexes and foreign keys have their own Structure view.

## Write SQL

The editor has syntax highlighting and autocomplete for keywords, tables and columns. Run the statement under the cursor or the whole script, and read each result in its own tab. Queries can be formatted, saved and found again in the history.

![A SQL query and its results in Quarry's light theme](preview1.png)

## MongoDB and Redis as JSON

MongoDB documents and Redis values open as colored JSON, and switch to a table when rows and columns are easier to read. Types such as ObjectId and ISODate are kept when a document is edited.

![MongoDB documents shown as JSON in Quarry](preview2.png)

## An assistant that asks first

The built-in AI assistant reads the schema and query plans to answer questions, write SQL and suggest indexes. By default, it shows the exact statement and waits for approval before changing anything. The included MCP server offers the same tools to other AI agents.

## Safe by default

Every connection starts in Read only mode, and switching to Full access is one click in the title bar. Connections can carry an environment tag such as development or production, and production connections ask before they allow changes. Passwords stay in the operating system's keychain, and connections can go through SSH.

Quarry runs on macOS, Windows and Linux and is released under the MIT License.

[Source code](https://github.com/Dipendra-creator/quarry)
