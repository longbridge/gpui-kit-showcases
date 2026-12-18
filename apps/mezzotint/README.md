# Mezzotint

Mezzotint is an open-source gallery app for Linux and macOS, built with Rust and GPUI Kit. It browses, views,
organises and downloads image galleries in a native GPU-drawn window: no web view, no server, no account.

![Mezzotint's Galleries screen](preview0.png)

## A library that stays yours

Galleries are plain folders on your own disk, with a few small files beside them. A library can be encrypted at
rest: pictures, names, the index and Mezzotint's own files, opened with a passphrase. Quick-hide covers the window
with one key, hidden galleries stay out of sight until revealed, and the library can lock itself when you step away.

## View them fast

Grids stay smooth at 50,000 pictures, in squares, each picture's own shape or justified rows. A keyboard-driven
viewer with zoom, animated pictures, two-page spreads, a vertical strip for long pages and slideshows with Ken Burns
motion. A command palette reaches every action, every key can be rebound, and Home picks up where you left off.

![A picture in Mezzotint's viewer](preview1.png)

## Organise and find

Stars, ratings, colour labels, tags, notes, collections and smart folders, a search with fields and a filter bar
that writes them, and everything can be undone. Find pictures by colour, plain words or likeness, and clear out
near-duplicates side by side. Library overview shows where the library came from, site by site. Make collages turns
a gallery's pictures into new pictures: a grid, a mosaic, a scatter or a ring.

## Private on your own computer

Search by look, face blur and upscaling run on your computer, with their models downloaded only when you ask. Face
blur hides faces in a gallery's thumbnails, viewer and slideshows; the pictures themselves never change.

## Download at full size, politely

Paste an address, or find the galleries in a favourites folder, and Mezzotint downloads whole galleries at full size:
one page at a time per site, with robots.txt and the site's own pace. It can watch a gallery or a folder for what is
new. Sites are small TOML definitions, and plugins add more in a WebAssembly sandbox.
