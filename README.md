# Invoice Generate System

Monthly internet-service invoicing for **VISION Technologies Limited**.
Manage clients, then generate every client's invoice for a chosen month in one
click — with **5% VAT applied automatically** to VAT clients — and print them all
together or download as PDF.

Built with plain **PHP 8.2 + MariaDB/MySQL** (runs on XAMPP, no framework).

---

## 1. Requirements

- **XAMPP** with PHP 8.2+ and MySQL/MariaDB (already installed).
- A Chromium browser for one-click PDF download — **Microsoft Edge ships with
  Windows 11**, so this works out of the box. (Google Chrome is used if present.)
- Internet only needed once, if you want to re-run `composer install` for the
  optional Excel (`.xlsx`) importer.

## 2. One-time setup

1. Make sure the project folder is at `c:\xampp\htdocs\Invoice`.
2. In the **XAMPP Control Panel**, start **Apache** and **MySQL**.
3. **Create the database** — pick either option:
   - **phpMyAdmin:** open <http://localhost/phpmyadmin>, click *Import*, choose
     `sql/schema.sql`, and run it; **or**
   - **Command line:**
     ```
     c:\xampp\mysql\bin\mysql.exe -u root < c:\xampp\htdocs\Invoice\sql\schema.sql
     ```
   This creates the `invoice` database, all tables, and the two sample
   clients from your invoice samples.
4. *(Optional)* For `.xlsx` import, run `composer install` in the project folder.
   CSV import always works without this.
5. Open **<http://localhost/Invoice/>** and sign in.

> Database login is the XAMPP default (`root`, no password). If yours differs,
> edit `config/db.php`.
>
> If you set up the database *before* the login feature existed, run the auth
> add-on once: `c:\xampp\mysql\bin\mysql.exe -u root invoice < sql\auth_schema.sql`

### 🔑 First login
Default account — **username `admin`, password `admin123`**.
**Change the password immediately** (top-right menu → *Change password*), then add
your own staff under **Users**.

## 3. Logins, users & roles

The app requires sign-in. Access is controlled by **roles**:

| Role | Can do |
|---|---|
| **Administrator** | Everything, incl. managing users & roles |
| **Manager** | Clients, generate bills, history, company settings |
| **Operator** | Clients, generate bills, history |

- **Users** screen (admins): add/edit/deactivate staff and assign a role.
- **Roles** screen (admins): create roles and tick exactly which permissions each
  one has (manage clients, generate bills, view history, settings, users, roles).
- **My profile** (top-right menu): everyone can edit their own name/email and
  change their password.

## 4. How to use it each month

1. **Settings** (first time only) — confirm company name, address, bank account,
   reference number, VAT %, and signatory titles. Upload your logo if you want.
2. **Clients** — add clients, or **Import Excel/CSV** to load many at once.
   Tick **"Add 5% VAT"** for clients that should get the VAT invoice layout.
3. **Generate Bills** — choose the **service month** (defaults to last month),
   the **invoice date**, and which clients (All / VAT only / No-VAT only), then
   **Generate**. Every active client gets an invoice; VAT is added automatically.
4. On the results page: **Print all** (your browser's print dialog → choose your
   printer, or *Save as PDF*) or **Download PDF** for one combined file.
5. **History** — every monthly run is saved; reprint or re-download any month.

### The two invoice layouts (chosen automatically)

| | **VAT client** | **No-VAT client** |
|---|---|---|
| Speed column | hidden | shown (e.g. 40 Mbps) |
| Totals | Sub Total → VAT (5%) → Grand Total | single Total |
| "Enclose: Musak-6.3" line | shown | hidden |
| Signatory | DGM - Operation | AGM - Operation |

## 5. Import file format (CSV or XLSX)

A header row is required. Recognised columns (extra columns are ignored):

| Column | Required | Notes |
|---|---|---|
| `id_no` | ✅ | Customer ID shown on the invoice (must be unique) |
| `ref_no` | | This client's "Ref : No." (e.g. `VTL - 1280 - 2026`) |
| `name` | ✅ | Client / company name |
| `address_line1` | | First address line |
| `address_line2` | | Second address line |
| `speed` | | e.g. `40 Mbps` (No-VAT layout) |
| `rate` | | Monthly amount, e.g. `600` |
| `has_vat` | | `1`/`yes`/`vat` = 5% VAT, else no VAT |
| `status` | | `active` (default) or `inactive` |
| `remarks` | | Optional |

Existing clients (same `id_no`) are **updated**; new ones are **added**.
Download a ready-made template from the **Import** page.

## 6. PDF notes

**Download PDF** works on any host:

- **Local XAMPP** (or any server with `exec` + Chrome/Edge): one-click direct
  `.pdf` download, rendered by headless Chrome/Edge. Set `CHROME_PATH` in
  `config/db.php` to force a specific browser.
- **cPanel / shared hosting** (no Chrome, `exec` disabled): the button opens the
  printable view and your browser's **"Save as PDF"** dialog — identical output,
  nothing to install. The app detects this automatically (`serverPdfAvailable()`).

## 7. Project layout

Page files are grouped into folders; only the entry points stay in the root.

```
index.php  login.php  logout.php       Entry points (root)
config/db.php            Database connection + settings (BASE_URL = "/Invoice")
includes/                helpers, auth, import logic, admin sidebar/topbar
templates/invoice_template.php          The invoice renderer (both layouts)
assets/css/  print.css (A4) + style.css (admin)   |  assets/img/  logo
clients/     clients, client_form, client_delete, import, preview
billing/     generate, batches, batch_print, invoice_pdf
account/     profile (+ change password)
admin/       users, user_form, roles, role_form, settings
sql/schema.sql           Full structure + seed   |  sql/auth_schema.sql  login add-on
uploads/                 Temp files for import / PDF (auto-cleaned)
```

> Pages live in sub-folders but the app still works from any depth thanks to a
> `<base href>` tag + the `url()` helper. If you ever rename the project folder,
> update `BASE_URL` in `config/db.php`.

## 8. Tips for 2000+ clients

- The client list is searchable and paginated, so it stays fast.
- For a big monthly print, use the **All / VAT only / No-VAT only** filter on the
  print page to split the job, or print in your browser in ranges.
