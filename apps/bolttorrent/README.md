# BoltTorrent

BoltTorrent is a fast BitTorrent client for Windows and macOS. Its engine and its window are written in Rust, and the window is drawn on the GPU with GPUI Kit, so lists of thousands of torrents stay quick.

![Downloads and seeds in one list, with the details of a download](preview0.png)

## Features

- **Downloading and seeding**: add torrents by file, magnet or link, pick files by checkbox or mask, set file priorities, queues, ratio and time limits, categories, watch folders, BitTorrent v2 and hybrid torrents, web seeds and protocol encryption.
- **Watch while it downloads**: needed pieces come first, seeking works, and a playlist is provided for external players.
- **qBittorrent parity**: follows qBittorrent feature by feature, imports an existing qBittorrent list in one go, and offers a compatible Web UI and WebAPI so companion tools and phone apps connect as they would to qBittorrent.
- **Two looks**: Tablo, with big figures, a live speed graph and grouped rows, and Classic, with menus, a toolbar, a sidebar and a dense table. Both come in light and dark, with theme presets, accent colours, fonts, text size and density.
- **Search and RSS**: search across Torznab indexers and search plugins in one table, and RSS feeds with auto-download rules.
- **Statistics and awards**: traffic by hour, day or month, records, ratio over time, top torrents and trackers, and 64 achievements counted from what the client really did.
- **Seeding through a VPN**: an optional mode that seeds your own torrents only through your VPN adapter, with a kill switch.

![Statistics: traffic per day, records and ratio over time](preview1.png)

![Search across indexers and plugins](preview2.png)

![Settings with search and an outline of the page](preview3.png)

![Awards with their progress](preview4.png)
