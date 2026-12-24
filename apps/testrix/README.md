# Testrix

Testrix is a native desktop API client and YAML-backed request workbench built with Rust and GPUI Kit.

![Testrix](preview0.png)

## Purpose

Testrix stores every project, folder, HTTP request, package workflow, and environment profile as human-readable YAML files on disk, making API collections easy to version, review, and share alongside application code.

## Key Features

- **Tabbed Request & Response Workbench**: Edit GET, POST, PUT, DELETE, PATCH, HEAD, and OPTIONS requests with toggleable query and path parameters, headers, and body modes (JSON, Raw, Form URL-Encoded, Multipart, Binary). Drag and drop tabs to reorder, inspect syntax-highlighted responses with large-payload truncation and full-load support, save responses as files with click-to-reveal notifications, or close responses to free memory.
- **Explorer Organization & Quick Search**: Browse projects, folders, and requests hierarchically with live search, drag-and-drop reordering and moving for requests and folders, inline renaming, and an optional Explorer-Tab sync toggle that keeps the active tab highlighted in the sidebar.
- **Environments & Variable Interpolation**: Switch between Development, Staging, Production, and a Global environment profile. Manage placeholder variables, masked secrets, and cross-profile variable merging.
- **Cascading Auth Inheritance**: Configure Bearer Token, Basic Auth, API Key, or inheritance at Project, Folder, or Request level with live inheritance inspection.
- **Packages & DAG Workflows**: Group requests into reusable packages and orchestrate multi-step API flows on an interactive DAG canvas with dependency edges, slide-over per-node overrides, upstream thread variables, and a collapsible execution console.

![Testrix DAG Workflow](preview1.png)

- **MITM HTTP/HTTPS Proxy Interceptor**: Inspect live HTTP and HTTPS traffic in a built-in proxy interceptor tab with SNI pre-check passthrough, non-TLS CONNECT auto-tunneling, SNI-based dynamic certificate signing, automatic bypass for pinned TLS hosts, binary and image response previews with Save As, and automatic system proxy restoration on exit or crash.
- **Built-In Git History & Bidirectional Sync**: Automatically track workspace changes as Git commits, restore requests to earlier revisions, and perform incremental 3-way merge sync with a self-hosted sharing server.
- **Import & Code Generation**: Import OpenAPI 3.0 specs, Postman collections, and Apifox exports from the top bar, or generate ready-to-run snippets for cURL, Wget, and PowerShell.
- **QuickJS Post-Scripts & Response Meta Info**: Run JavaScript post-scripts after responses to extract tokens into environment variables, save named response examples, and inspect extracted JSON or XML response field schemas.
- **API Documentation Sharing**: Publish read-only API documentation over Local Network, a self-hosted Node/Express server, or Cloudflare Pages + R2 with direct request links.
- **13-Language UI**: Full localization across English, French, German, Spanish, Italian, Portuguese, Russian, Arabic, Turkish, Japanese, Korean, Simplified Chinese, and Traditional Chinese.

Learn more on [GitHub](https://github.com/antipro/Testrix).
