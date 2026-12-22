# tablex

tablex is a fast, native, cross-platform database client written in Rust with GPUI and GPUI Kit. It is one app for macOS, Windows and Linux that brings browsing, querying, editing, charting and comparing data into a single workspace. Results travel as Apache Arrow from the database driver to a virtualized grid that only draws the rows in view, so large tables stay responsive.

The macOS build is the primary one; the Windows and Linux builds are previews.

![tablex with a SQL editor, query results and the connection tree](preview0.png)

## Databases

- **Relational:** PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, IBM Db2 and Firebird.
- **Analytics and embedded:** ClickHouse, DuckDB, Trino and SQLite.
- **Document, wide-column, search and key-value:** MongoDB, Cassandra, ScyllaDB, Elasticsearch, OpenSearch, Redis and Valkey.

Databases that speak one of these protocols work too, such as CockroachDB, TiDB, Supabase and Amazon Redshift. Each driver is a plugin that the app downloads, verifies and loads at run time from its Driver Manager, so you install only the ones you need.

## Work with your data

- A connection tree with folders, bookmarks, search, SSH tunnels, import from other clients, and production safeguards such as read-only connections and confirmations.
- A data grid with in-place editing, staged changes that you review and apply or discard, filters, cell and row detail panes, copy and export.
- SQL and MongoDB editors with syntax highlighting, completion, saved scripts and a query history across every connection.
- CSV, JSON and Parquet files opened as tables.
- Tabs, split panes with drag and drop, and a command palette.
- Dark and light themes, and an interface in English, Vietnamese and Simplified Chinese (beta).

## MongoDB documents

Collections open in the same grid, or as a list of documents with each document shown as formatted JSON in the shell or canonical form. Filter and sort with MongoDB queries or a visual query builder, and browse the files stored in GridFS.

![A MongoDB collection shown as a document list with the selected document in JSON](preview1.png)

## Dashboards

Build dashboards from your own read queries, shown as numbers, line, bar, area and pie charts, or tables. Widgets share filters and refresh on a timer, and a dashboard can be exported as an image or saved as a file in a project folder.

A separate Server Dashboard shows sessions, throughput, locks, top queries and replication for the databases that report them.

## Diagrams

Open a diagram of a schema or database to see tables, columns and the relationships between them. Zoom, search for a table or column, choose which columns to show, and export the result.

![A database diagram of ten tables and their relationships](preview2.png)

## Compare data and schemas

For SQL databases, Compare Data matches the rows of two tables, on the same or on different connections, and lists the rows that are different, only in the source and only in the target. Schema Compare does the same for tables, views, indexes and keys. Both give the statements that make the target match the source, to review, copy, save or run.

Schema changes run in one transaction where the database can roll them back, such as PostgreSQL, SQL Server, SQLite and DuckDB. On others, such as MySQL, MariaDB, ClickHouse and Oracle, the statements run one at a time and the ones that ran before a failure stay applied.

## Assistant and MCP server

An optional assistant reads the schema and runs queries with the access you give each connection; every statement that changes data asks first. It works with Anthropic, OpenAI, OpenAI-compatible servers and Ollama. A standalone MCP server exposes your saved connections to other tools, with the same per-connection access levels.

## More

Data transfer between connections, import and export, backup and restore, and tasks that run on a schedule while the app is open.

The project is open source under Apache-2.0. Learn more on the [website](https://tablex-org.github.io) or in the [source repository](https://github.com/tablex-org/tablex).
