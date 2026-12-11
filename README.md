# Nexus Download Manager

A modern, AI-assisted download manager web app concept — an IDM-style
dashboard with features designed to go beyond a traditional download
manager.

**Live demo (GitHub Pages):** https://sherifsalah1809-svg.github.io/nexus-download-manager/

## Features

- **AI Download Assistant** — describe what you want in plain language and it infers the file name, category, size estimate and priority, flagging likely duplicates before queuing.
- **Live download engine** — simulated multi-connection transfers with a concurrency-limited queue, auto-retry on dropped connections, and checksum verification on completion.
- **Smart categorization & duplicate detection** — files auto-sort into Video / Music / Documents / Software / Compressed, with duplicate warnings for similarly named, similarly sized files already in the library.
- **Bandwidth limiter** — a sidebar slider caps total throughput, split across active downloads.
- **Cross-device sync panel** — shows sync status across linked devices.
- **Full queue management** — pause/resume/retry/delete, live progress with speed + ETA, search, and sort by priority/size/date.

## Notes

This is a self-contained, single-file front-end prototype (`index.html`) —
no build step, no backend. It runs entirely in the browser and uses
`localStorage` to persist state between visits. Because it's sandboxed to
the browser, it can't touch the filesystem or intercept real browser
downloads — it's a interactive product demo, not a functioning download
accelerator.

Built for Sherif Salah.
