# Postman GPUI

A checkout request can succeed even when the invoice is a cent short. Postman GPUI lets you check what the API returned and what the database stored in one end-to-end test.

## From one request to a flow

Postman GPUI is a native HTTP client built with Rust and GPUI Kit for macOS, Windows, and Linux. In the HTTP editor, you can adjust headers, authentication, and request bodies, then inspect redirects, cookies, and formatted JSON. Search covers open tabs, saved requests, and history.

**Add to flow** copies a request into the visual editor and leaves the original draft open. On the canvas, you can check status codes and use JSONPath to extract values for later requests. After a run, you can inspect the timing, checks, and results of each step.

## Follow an order from checkout to invoice

1. An HTTP request places a $49.00 order. The flow checks that the payment succeeded and captures the order ID.
2. A parameterized SQL query looks up the invoice by order ID. The flow checks for exactly one row with a total of 4,900 cents and saves the invoice number.
3. A second HTTP request fetches the invoice by number and verifies that it belongs to the original order.

SQL steps support SQLite, MySQL, and PostgreSQL. You can edit the SQL in the flow's YAML file and run the full test in the desktop app.

## Review and rerun tests

Plain-text HTTP requests and YAML flows can live alongside application code in Git, so a pull request can show an API change and its regression test together.

The single-binary CLI validates flows offline and runs them in CI. Its built-in Model Context Protocol (MCP) server lets coding assistants inspect the flow schema, check drafts, and run tests when execution is enabled.

[Postman GPUI on GitHub](https://github.com/847850277/postman-gpui)
