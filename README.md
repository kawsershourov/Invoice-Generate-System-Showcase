# Invoice Generate System

A complete **PHP/MySQL monthly invoicing web application** built for ISPs and corporate-service providers. Manages thousands of clients and generates every client's monthly internet-service invoice in one click — with **5% VAT (Musak) applied automatically** to VAT clients, the correct layout chosen per client, and one-click batch print, PDF, and Excel summary exports.

Runs on XAMPP locally, deploys to any cPanel host.

> **Source code is private.** This repository contains the public README only. For a code review, demo, or commercial licensing, please contact me — details below.

---

## Highlights

### Modules
- **Clients** — master list with add / edit / delete, real-time AJAX search and pagination built for **2000+ clients**
- **Multiple IDs per client** — one client can hold several connection IDs (e.g. `879/880/881`)
- **Monthly bill generation** — pick a service month + invoice date, filter by All / VAT-only / No-VAT, and generate every client's invoice in one run
- **Two auto-switched layouts** — a **5% VAT (Musak)** invoice and a **No-VAT** invoice, selected automatically by each client's VAT flag (Speed column, VAT rows, Musak line and signatory all adjust)
- **Dynamic sequential reference numbers** — set a starting number; each invoice auto-increments (`VTL - 1281 - 2026`)
- **Amount in words** — automatic BDT-in-words on every invoice
- **Company settings** — editable logo, letterhead, bank/account details, VAT %, signatories, and print-page margins
- **Users & roles** — user management with a per-permission access grid
- **Auto backup** — scheduled pure-PHP database snapshots (cPanel cron friendly)

### Reports & exports
- **Batch print** — every invoice rendered one-per-A4-page with the company letterhead, print all together from the browser
- **Selective print** — tick specific clients or pick a range, with live search, then print or PDF just those
- **PDF download** — single client or whole batch (browser "Save as PDF" — no server binaries needed on shared hosting)
- **Top Sheet** — a VAT (Musak) bill-summary cover sheet → screen + **Excel** + **PDF** + print, with grand totals

### Bulk CSV / Excel import
- Upload a `.csv` or `.xlsx`, preview every row, then commit inside a transaction
- Header auto-mapping (flexible column names), in-file duplicate detection, upsert by ID
- Tolerant number parsing — accepts rates written as `1,200` or `৳1200`
- Per-row error report before anything is saved

### Security & UX
- **CSRF protection** on every state-changing request, token tied to the session
- **Brute-force lockout** — failed-login throttling per IP
- **bcrypt** password hashing with automatic rehash
- Hardened sessions (HttpOnly, SameSite, Secure) + security headers (X-Frame-Options, X-Content-Type-Options, Referrer-Policy)
- **Role-based access control** — six permission keys gate every page and action
- AJAX live search on list pages (no page reload), toast notifications, and a custom themed confirm modal
- Automatic base-path detection — runs at a site root or a subfolder with no config change
- Fully **responsive** for mobile, tablet, laptop and desktop

---

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.2 with PDO (no framework — clean, deployable anywhere) |
| Database | MySQL / MariaDB with InnoDB and performance indexes |
| Frontend | Hand-built responsive CSS (no CDN, works fully offline) |
| PDF | Headless Chrome/Edge locally; browser "Save as PDF" on shared hosting |
| Excel | PhpSpreadsheet with automatic CSV fallback |
| Server | Apache (XAMPP locally / cPanel hosting) with `.htaccess` hardening |

---

## Use cases

Built for and used by **VISION Technologies Ltd**, Pabna, Bangladesh.
Adaptable for any business that needs to:
- Bill a large, growing client base on a fixed monthly cycle
- Apply VAT automatically to some customers and not others, with the correct invoice format for each
- Print or PDF hundreds of invoices in one batch, plus a VAT summary cover sheet
- Bulk-import legacy client data from CSV / Excel
- Operate under per-user permission controls with audit-safe, snapshotted invoice history

---

## Licensing

This is **commercial software**. The source code is licensed per deployment.

If you would like to:
- See a **live demo** of the system
- **Buy a license** for your ISP / service company
- Discuss a **customized version**
- Review the **source code** privately

please contact:

**Kawser Islam Shourov**
Email: kawsershourov7733@gmail.com
GitHub: [@kawsershourov](https://github.com/kawsershourov)

---

## License

Copyright © 2026 Kawser Islam Shourov. All Rights Reserved.

See [LICENSE](LICENSE) for the full proprietary license terms.
