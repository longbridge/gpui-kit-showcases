# Verve

Verve is a fast, native desktop client for the Mihomo proxy kernel, built with Rust, GPUI, and Material 3 Expressive components. It manages proxy subscriptions, routing modes, system proxy takeover, TUN capture, and configuration overrides in a calm GPU-accelerated interface, leaving only a lightweight background core and system tray icon running when the window is closed.

![Verve Overview showing live throughput, kernel health, and takeover controls](preview0.png)

## Live overview and traffic control

The Overview screen brings kernel health, live bidirectional throughput, active routing mode (Rule, Global, Direct), and one-click takeover controls together without clutter.

- **System proxy with safety guard**: take over the OS proxy in one click, with periodic drift protection and automatic restoration on exit or crash.
- **Unprivileged TUN mode**: capture system-wide traffic through a minimal privileged helper service so the desktop interface itself always runs as a normal user.
- **Terminal proxy helper**: copy ready-to-use environment variable snippets for your preferred terminal environment directly from the Overview bar.

## Proxy groups and latency testing

Switch nodes across selector, url-test, and fallback groups with instant filtering, sorting, and single-node or group-wide latency tests.

![Verve Proxies screen showing proxy groups, node cards, and floating toolbar](preview1.png)

- **Fast navigation**: jump between proxy groups with pill tabs, locate the currently active node, and inspect protocol and UDP capabilities at a glance.
- **Remembered choices**: manual node selections persist across profile reloads and restarts.
- **Providers drawer**: inspect and refresh external proxy providers without leaving the Proxies view.

## Profiles and built-in overrides editor

Import remote subscriptions, local YAML files, or deep-linked profiles, then customize them safely with per-profile or global YAML Merge overlays and sandboxed JavaScript scripts.

![Verve Profiles screen with the built-in Global Overrides YAML editor side sheet](preview2.png)

- **Native code editor**: edit YAML Merge files, JavaScript transforms, and inspect the compiled active configuration with tree-sitter syntax highlighting, indent guides, word wrap, in-editor search, and live diagnostics.
- **Dry-run workbench**: validate overrides and run test compilations before applying changes to the live kernel.

## Connections, rules, DNS, and backups

- **Live activity monitor**: inspect active connections, search routing rules, view structured kernel logs, and create quick routing rules directly from a live connection.
- **DNS and kernel settings**: configure DNS through either a structured form or raw YAML, update GeoData databases, and tune ports, LAN access, and IPv6.
- **Encrypted backup and sync**: export password-protected local archives or synchronize configuration snapshots over WebDAV.
- **Everyday desktop polish**: light and dark themes with dynamic Material 3 accent colors, system tray menu, global hotkeys, English and Simplified Chinese localization, and optional silent startup.

Source code and documentation are available on [GitHub](https://github.com/wangdiandao/verve).
