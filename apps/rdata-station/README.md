# RdataStation v2

RdataStation v2 is a local-first desktop workstation for database work, built with Rust and GPUI Kit. It is aimed at the gap that opens right after a query finishes: the result is there, but the analysis that follows — profiling, lineage, test data, a place to keep the query that worked — usually happens somewhere else, in exported CSV files, notebooks and ad-hoc scripts.

RdataStation keeps that second half inside the same window.

## What it does

**Connect and browse.** A single data source tree covers MySQL, PostgreSQL, SQLite and DuckDB. Databases, tables, columns, views, routines, sequences and triggers are all navigable in place, with a properties panel for the selected object and connection state shown per connection.

**Write SQL with the editor, not around it.** The SQL editor keeps multiple modes for different jobs, including plain editing, SQL execution and an analysis mode built on unit sequences. Execution channel, dialect and connection are visible in the toolbar and status bar while you work, and the editor carries the usual editing affordances: bookmarks, code folding, search and replace, and formatting.

**See where the columns came from.** Column lineage traces a selection back through CTEs and joins to its source tables, drawn as a graph of nodes and links. When a query returns a column you did not expect, the lineage view answers "which table is this actually from" without leaving the editor.

**Profile the result.** The insight view profiles a result set or table: row and column counts, missing cells, duplicate rows, per-column distributions, and a rule engine that reports which checks passed and which did not. Quality scores are broken down per column so a bad column is visible immediately.

**Generate test data from a schema.** Mock data generation reads a table's structure and generates rows against it. Columns are configured individually, a scenario template supplies a starting shape, a preview shows the generated rows before anything is written, and the generation history keeps the previous runs.

**Keep the queries that mattered.** The asset archive stores SQL assets with versions, a content fingerprint and a preview, so a query that produced a number can be found again later. The scratchpad holds project-scoped scratch files, with cross-file content search and global replace for when a draft turns into something worth keeping.

## Workflow

A typical session starts by connecting a data source and browsing to a table. From there the table can be queried directly, profiled in the insight view, or used as the shape for generated test data. Queries that turn out to be useful are archived with their version history; queries that are still in flux stay in the scratchpad. Column lineage ties the result back to its sources when a number needs defending.

## Notes

RdataStation v2 is in beta and under active development. The interface, module set and storage layout still change between releases; each release notes what moved. A detailed changelog and architecture documents live in the source repository: https://github.com/ling-love-xin/RdataStation-v2

![Insight view](preview0.png)

![Asset archive](preview1.png)

![SQL editor with lineage](preview2.png)
