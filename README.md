<div align="center">

<img src="img/remove-bg.png" alt="Rimba Raya" width="180"/>

# Rimba Raya — Inventory System

### Barcode-driven stock control for an ISP, running on Google Sheets as its database — with 2FA login, role-based access, and self-correcting stock.

[![Next.js](https://img.shields.io/badge/Next.js_14-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](#)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](#)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](#)
[![Google Sheets](https://img.shields.io/badge/Google_Sheets_API-0F9D58?style=for-the-badge&logo=googlesheets&logoColor=white)](#)
[![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](#)

[![Auth](https://img.shields.io/badge/Auth-2FA_TOTP-eccb6a?style=for-the-badge&logo=authelia&logoColor=black)](#-security--access-control)
[![Status](https://img.shields.io/badge/Status-Production_·_Internal-36d39a?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/License-Proprietary-f25668?style=for-the-badge)](#-license)

</div>

> **Rimba Raya Inventory** is a private, production tool built for **Rimba Raya ISP** to manage fiber-network field stock — modems, ODP, splitters, cable. Technicians scan a barcode to issue items; admins audit and correct the ledger. No spreadsheet chaos and no database server bill: **Google Sheets *is* the database**, wrapped behind a secured Next.js app.

> ⚠️ **No public demo.** This is a real internal system for a live business, so access is private by design. The walkthrough below is **screenshot-only**.

---

## ⚡ What it is

A barcode **scan-to-issue** inventory system. A USB barcode scanner (ODI X9100, keyboard-emulation mode) types an 8-digit SKU into the app; the app matches the item, decrements stock, and appends an audit row — all synced to Google Sheets in real time. Stock-in, transaction history, label printing, and an admin console for corrections complete the loop.

The design goal: **a non-technical field team can run it from a phone or laptop**, while every mutation stays auditable and reversible.

---

## ✨ Features

- 🔫 **Scan-to-issue (Barang Keluar)** — scanner types `SKU + Enter`; auto-focus input, instant SKU match, confirm-quantity modal, stock decremented.
- 📥 **Stock-in (Barang Masuk)** — add inventory with operator + note; stock incremented.
- 📊 **Live stock board** — current stock per item, low-stock (`≤ 5`) highlighting, search & filter.
- 🧾 **Transaction ledger** — full in/out history with operator and before/after stock.
- 🔐 **2FA login (TOTP)** — username + password + 6-digit authenticator code; per-IP rate limiting.
- 👮 **Role-based access (RBAC)** — `admin` vs `operator`, enforced in **three layers** (Edge middleware, API handlers, UI).
- ↩️ **Self-correcting stock** — admin deletes a wrong transaction and stock **rolls back automatically** (out → returned, in → cancelled). Bulk reset supported.
- 🏷️ **Barcode label printing** — generate **Code128** labels for thermal printers.
- 🕒 **Human-readable WIB timestamps** — stored as `YYYY-MM-DD HH:mm:ss WIB`, correct regardless of server timezone.
- 🔔 **Critical-stock alerts** + recent-activity feed on the dashboard.
- ⚡ **Snappy UX** — App-Router RSC, in-memory TTL cache for Sheets reads, toasts, Framer Motion transitions.

---

## 🖼️ Screenshots

<div align="center">

### Dashboard
<img src="img/dashboard.png" alt="Dashboard" width="820"/>

| Scan Barang — issue | Stok Barang — live board |
|:---:|:---:|
| <img src="img/scan-barang.png" alt="Scan Barang" width="430"/> | <img src="img/stok-barang.png" alt="Stok Barang" width="430"/> |

| Barang Masuk — stock-in | Barang Keluar — history |
|:---:|:---:|
| <img src="img/barang-masuk.png" alt="Barang Masuk" width="430"/> | <img src="img/barang-keluar.png" alt="Barang Keluar" width="430"/> |

### Log Transaksi — admin view (delete & stock rollback)
<img src="img/log-transaksi.png" alt="Log Transaksi" width="820"/>

</div>

---

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | Next.js 14 (App Router · RSC · Route Handlers · Edge Middleware) |
| **Language** | TypeScript 5 |
| **UI** | React 18 · Tailwind CSS 3 · Framer Motion · lucide-react · react-hot-toast |
| **Data store** | Google Sheets API (`googleapis`) via Service Account |
| **Auth** | `jose` (JWT, HS256) · `bcryptjs` · `otplib` (TOTP 2FA) · `qrcode` (enrollment) |
| **Hosting** | Vercel · Vercel Speed Insights |
| **Tooling** | ESLint · PostCSS · Autoprefixer · Node ops scripts |

---

## 🏗️ Architecture

```
   ┌──────────────┐   USB-HID      ┌────────────────────────────┐   Service Acct   ┌──────────────┐
   │  Barcode      │  (keyboard)    │     Next.js 14 · Vercel      │   JWT · IPv4     │ Google Sheets │
   │  Scanner      │ ─────────────▶ │  App Router · RSC            │ ───────────────▶ │  MASTER_STOK  │
   │  ODI X9100    │   SKU + Enter  │  API Routes · Middleware     │   read / write   │  LOG_MASUK    │
   └──────────────┘                │  RBAC · 2FA · TTL cache      │ ◀─────────────── │  LOG_KELUAR   │
                                    └────────────────────────────┘   real-time sync  └──────────────┘
```

**Why Google Sheets as the database?** Zero infra cost, the business already lives in spreadsheets, and the owner can eyeball data directly — while the app guarantees structure, validation, and audit trails on top. The sheet is shared **only** with the service account, so it can't be edited anonymously.

**Design decisions**
- **Operator from session, never the client** — the audit name on every row comes from the verified JWT, so it can't be spoofed.
- **Edge middleware** runs auth + RBAC before any page/API, using a JWT-only module (no Node deps) so it stays Edge-safe.
- **Forced IPv4 + timeouts** on the Google client to dodge IPv6 socket resets on some networks.
- **TTL in-memory cache + request de-dupe** so navigation doesn't hammer the Sheets API; writes invalidate the cache immediately.

---

## 🔐 Security & Access Control

- **2FA everywhere** — password (bcrypt) **and** TOTP required; constant-time dummy-hash compare resists user-enumeration.
- **Sessions** — signed JWT (HS256) in an **HttpOnly · SameSite · Secure** cookie, 12-hour TTL.
- **Rate limiting** — per-IP lockout after repeated failed logins.
- **RBAC in depth** — enforced at the Edge (redirect/403), re-checked inside admin API handlers (403), and reflected in the UI (hidden menus/actions).
- **Secrets** — service-account key & user table live only in environment variables; `AUTH_USERS` is base64-encoded to survive `$` in bcrypt hashes.

| Capability | Admin | Operator |
|---|:---:|:---:|
| Dashboard · Stock board · Transaction log | ✅ | ✅ |
| Scan / Stock-in (mutations) | ❌ | ✅ |
| Delete transaction · Reset log (rollback) | ✅ | ❌ |

---

## 🗂️ Data Model (Google Sheets)

| Sheet | Columns |
|---|---|
| **MASTER_STOK** | SKU · Nama Barang · Satuan · Stok Awal · Stok Saat Ini · Last Updated |
| **LOG_MASUK** | Timestamp · SKU · Nama Barang · Jumlah Masuk · Operator · Keterangan |
| **LOG_KELUAR** | Timestamp · SKU · Nama Barang · Jumlah Keluar · Stok Sebelum · Stok Sesudah · Operator |

Deleting a `LOG_KELUAR` row returns its quantity to stock; deleting a `LOG_MASUK` row cancels it — so the ledger and `MASTER_STOK` stay consistent after any correction.

---

## 📁 Project Structure

```
rimba-raya-inventory/
├── app/                       # Next.js App Router
│   ├── dashboard/  scan/  stok/  barang-masuk/  barang-keluar/
│   ├── log-transaksi/  cetak-label/  pengaturan/  login/
│   ├── api/
│   │   ├── scan/  barang-masuk/  barang-keluar/  stok/  sheets/
│   │   ├── admin/             # hapus-log · reset-log   (admin-only)
│   │   └── auth/              # login · logout · me      (2FA)
│   └── layout.tsx · page.tsx · loading.tsx · not-found.tsx
│
├── components/                # UI grouped by domain
│   ├── layout/   (Sidebar · Topbar · MainLayout · SyncBadge)
│   ├── scan/   stok/   barang-masuk/   barang-keluar/
│   └── dashboard/   cetak-label/   admin/   (ConfirmHapusModal)
│
├── hooks/                     # useStok · useAuth · useScannerStatus · useSheets
├── lib/                       # sheets.ts · auth-server.ts · utils.ts · constants.ts
├── types/                     # barang.ts · transaksi.ts
├── middleware.ts              # Auth + RBAC gate (Edge runtime)
├── scripts/                   # buat-user · format-sheets · test-sheets (ops tooling)
├── styles/                    # globals.css (Tailwind)
└── public/  ·  img/           # assets · screenshots
```

> The tree documents the architecture. **Source code is not published** — see License.

---

## 🧩 Engineering Highlights

- **Reversible operations** — every stock change is an append-only log row; corrections are a delete + computed rollback, so history is auditable and never silently overwritten.
- **Timezone-correct by construction** — timestamps are pinned to `Asia/Jakarta` (WIB) at write time, so Vercel's UTC runtime never leaks into the data.
- **Edge-safe auth split** — JWT verify in middleware (Edge); bcrypt/TOTP verify in Node route handlers — the right crypto in the right runtime.
- **Idempotent ops scripts** — user enrollment (QR + TOTP secrets) and sheet styling/migration can be re-run safely.

---

## 📜 License

**Proprietary — All Rights Reserved.**

This repository is a **portfolio / case study**. It presents the product, architecture, and engineering decisions through documentation and screenshots only. **The source code is not included and is not licensed for use, copying, or redistribution.**

For a private walkthrough or collaboration, please reach out.

---

<div align="center">
<sub>Designed & built by <b>Ksatria Bintang Samudra</b> · for <b>Rimba Raya ISP</b></sub>
</div>
