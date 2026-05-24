# NOTECal

> Calendar-integrated notes, to-dos, and tables — AES-256 encrypted, offline PWA.

---

## Overview

NOTECal ties rich notes, checklists, and structured tables to specific calendar dates. Everything stored client-side and encrypted with AES-256 before hitting `localStorage` — the key never leaves your device.

---

## Features

### Notes
- Rich text editor — bold, italic, font and color control
- Pin notes · image attachments · labeled tags
- Search and filter across all notes
- Sort by date, label, or custom order

### To-Dos
- Per-day checklists with checkbox completion tracking
- Inline editing · reorder items

### Tables
- Create structured data tables attached to any date
- Custom columns · inline cell editing

### Calendar
- Month and week views
- Day-level navigation with agenda-style daily view
- Visual indicators on dates with content

### Security
- AES-256 encryption on all stored data via **Web Crypto API**
- Password-locked on open; skip option available for no-lock use
- No data ever leaves the device

### General
- Import / Export full data backup
- Native share via Web Share API
- Light and dark theme
- Offline-first via service worker
- Installable PWA (Android + iOS)

---

## Tech

| Layer | Detail |
|---|---|
| Stack | Single-file HTML · Vanilla CSS · Vanilla JS |
| Storage | `localStorage` (encrypted payload) |
| Crypto | Web Crypto API · AES-256-GCM |
| Offline | Service Worker · Cache-first |
| Install | Web App Manifest · PWA |
| Categories | `productivity`, `utilities` |

---

## Security Model

All note, to-do, and table data encrypted before write. Decrypted only after correct password entry on load. Encryption key derived from password via PBKDF2 — never stored. If you lose the password, data cannot be recovered.

To skip encryption: use the "Skip encryption for now" option at the password prompt.

---

## Getting Started

```bash
git clone https://github.com/yourusername/NOTECal-PWA.git
cd NOTECal-PWA
npx serve .
```

Serve over **HTTPS** or `localhost` — Web Crypto API and service worker both require a secure context.

---

## File Structure

```
NOTECal-PWA/
├── index.html        # Entire app
├── manifest.json     # PWA manifest
├── sw.js             # Service worker
└── icons/            # PWA icons (32px – 512px + apple-touch-icon + SVG)
```
