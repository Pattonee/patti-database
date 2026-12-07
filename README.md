# 🗂️ PATTI DataBase

A personal notes archive as an **installable web app**, protected by a PIN, running on **Cloudflare Workers + D1** (free plan). It opens on any phone or PC without an account, and it also exposes an API and an **MCP server** so Claude can save and read notes directly.

## Features

- **PIN lock** asked on every open, auto-lock after 5 minutes in the background, 15-minute lockout after 5 wrong PINs
- **Notes in cards** with colored folder, date, size and author (you or Claude); pinned notes, search, sorting
- **Categories and sub-categories** created by the user, with colors; long-press to rename, recolor or delete
- **Reader** in full screen: Markdown notes take the app style, HTML pages keep their own style
- **PDF export** through Cloudflare Browser Rendering
- **Usage dashboard**: storage, requests, reads, writes and PDF time against the free limits, with a 14-day chart
- **Installable PWA** on Android, iPhone and desktop
- **MCP endpoint** (`/mcp`) to let Claude search, read and save notes

## Stack

Cloudflare Workers · D1 (SQLite) · Browser Rendering · vanilla JavaScript PWA · MCP

## Source code

The source code is private. This page shows what the project does.
Want something like this for your server or project? I build custom ones on commission: [pattideveloping.web.app](https://pattideveloping.web.app)

---

Made by **Stefano Patti** · Commissions open: [pattideveloping.web.app](https://pattideveloping.web.app)
