<!-- pattone:header -->
<p align="center"><img src="images/preview.png" alt="PATTI DataBase" width="100%"/></p>

<p align="center">
  <img src="https://img.shields.io/badge/Cloudflare-Workers_+_D1-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Workers + D1"/>
  <img src="https://img.shields.io/badge/PWA-installable-2b2b2b?style=flat-square&logo=pwa&logoColor=white" alt="PWA installable"/>
  <img src="https://img.shields.io/badge/MCP-server-2b2b2b?style=flat-square" alt="MCP server"/>
  <img src="https://img.shields.io/badge/source-private-3a3e47?style=flat-square" alt="source private"/>
</p>
<!-- /pattone:header -->

# 🗂️ PATTI DataBase

A personal notes archive as an **installable web app**, protected by a PIN, running on **Cloudflare Workers + D1** (free plan). It opens on any phone or PC without an account, and it also exposes an API and an **MCP server** so Claude can save and read notes directly.

<!-- pattone:gallery -->
## 📸 Screenshots

<table><tr><td align="center"><img src="images/notes.png" width="400" alt="Notes in cards, with folders and pins"/><br/><sub>Notes in cards, with folders and pins</sub></td><td align="center"><img src="images/reader.png" width="400" alt="Reader"/><br/><sub>Reader</sub></td></tr></table>

<p align="center"><img src="images/phone-list.png" width="200" alt="On the phone"/> <img src="images/phone-note.png" width="200" alt="Reading a note"/></p>
<!-- /pattone:gallery -->

## ✨ Features

- **PIN lock** asked on every open, auto-lock after 5 minutes in the background, 15-minute lockout after 5 wrong PINs
- **Notes in cards** with colored folder, date, size and author (you or Claude); pinned notes, search, sorting
- **Categories and sub-categories** created by the user, with colors; long-press to rename, recolor or delete
- **Reader** in full screen: Markdown notes take the app style, HTML pages keep their own style
- **PDF export** through Cloudflare Browser Rendering
- **Usage dashboard**: storage, requests, reads, writes and PDF time against the free limits, with a 14-day chart
- **Installable PWA** on Android, iPhone and desktop
- **MCP endpoint** (`/mcp`) to let Claude search, read and save notes

## 🧰 Stack

Cloudflare Workers · D1 (SQLite) · Browser Rendering · vanilla JavaScript PWA · MCP

## 🔒 Source code

> [!NOTE]
> The source code is private: this page shows what the project does.
> Want something like this for your server or project? I build custom ones on commission: [pattideveloping.web.app](https://pattideveloping.web.app)

<!-- pattone:footer -->
---

<p align="center">
  <a href="https://pattideveloping.web.app"><img src="https://img.shields.io/badge/Commissions-open-f26b1d?style=for-the-badge" alt="Commissions open"/></a>
  <a href="https://www.fiverr.com/pattonee"><img src="https://img.shields.io/badge/Fiverr-pattonee-1dbf73?style=for-the-badge&logo=fiverr&logoColor=white" alt="Fiverr"/></a>
  <a href="https://github.com/Pattonee"><img src="https://img.shields.io/badge/More_projects-Pattonee-2b2b2b?style=for-the-badge&logo=github&logoColor=white" alt="More projects"/></a>
  <br/><sub>Made by <b>Pattone</b></sub>
</p>
