# Scan Me — Documentation

> QR verification, Chromium-based PDF printing, and digital signing for Frappe / ERPNext.

Full wiki (online): https://github.com/Tusharp21/scan_me/wiki

Two parts below:

- **Part 1 — Functional Guide** (administrators, end users)
- **Part 2 — Technical Reference** (developers, integrators)

---

## Part 1 — Functional Guide

### 🏷️ Overview

Scan Me turns any allowlisted Frappe document into a **signable, printable, publicly-verifiable** artifact. Three pillars:

- **Verified QR** — tamper-evident signature records attached to documents
- **Advanced Print page** — Chromium-powered PDFs with live preview, multi-copy, header/footer control, watermarks, QR overlays, and optional PAdES digital signatures
- **Public Verify page** — open the URL, scan the QR, instantly confirm a document's authenticity

### 🚀 Features

**✅ Document Signing**
- Per-user Verified QR records with UUID, timestamp, content hash, signature image
- Multi-signer support — more than one user can sign the same doc
- Permanent signature lock — audit-grade tamper resistance
- Server-side signature source option — ignores client-supplied images

**✅ Chromium PDF Engine**
- Modern CSS, flex, grid, web fonts — rendered via Playwright Chromium
- Multi-copy (1–5) with custom stamp labels
- Header / footer repeat modes — All / First / Last / First+Last / None
- QR insertion at any corner with tamper-proof payload
- Acrobat-style signature card with tamper-state colors
- Watermark system (document status or custom text)
- Attach PDF to source document on download

**✅ Real Digital Signatures (PAdES)**
- PyHanko-based cryptographic PDF signatures
- Adobe Reader shows the signature panel with integrity verification
- Upgrade path from self-signed to CA-issued certificate, no code change

**✅ Public Verification**
- Camera-based QR scanner at `/verify_document/`
- Three distinct result states — Verified / Invalidated / Not Recognised
- Admin-configurable detail level (Minimal / Standard / Full)
- Rate-limited per IP, mobile-first UI with dark mode

**✅ Easy Integration**
- Tabbed Scan Me Settings — one place for all behavior
- Auto-installed Jinja helpers for print formats
- Bundled starter print formats + Letter Head fixture

### 📦 Installation

```bash
cd $PATH_TO_YOUR_BENCH
bench get-app https://github.com/Tusharp21/scan_me
bench install-app scan_me
```

That's all. The `after_install` hook auto-downloads Playwright's `chromium-headless-shell` (~110 MB) so PDF generation works immediately. The browser is cached at `{bench_path}/playwright-browsers/` — bench-local, not user-global — so the cache survives Playwright pip upgrades and one cache serves the whole bench. `bench migrate` re-runs the same hook and re-validates the cache via Playwright's `INSTALLATION_COMPLETE` marker; stale or partial downloads trigger a fresh install automatically.

**Fallback** — if auto-download fails (restricted network, no write access to the cache, etc.), run this once on the server from your bench directory:

```bash
PLAYWRIGHT_BROWSERS_PATH=$(pwd)/playwright-browsers ./env/bin/python -m playwright install chromium-headless-shell
```

Scan Me logs a clear message pointing to this command if the auto-install couldn't complete.

On existing sites, `bench migrate` also runs patches that backfill default values for new settings fields.

### ⚙️ Scan Me Settings

Open **Scan Me Settings** from the desk. The form has four tabs.

**📑 Tab 1 — Allowed Documents**

Add rows for each DocType you want to sign. Per row:

- **Document Type** — the Frappe DocType (e.g., Sales Invoice)
- **Allow Signing** — must be on for the Verified QR button to appear
- **Require Signature Image** — forces users to draw a signature

**🔐 Tab 2 — Verification & Signing**

| Setting | Effect |
|---|---|
| Allow Multiple Signers Per Document | N-party signing with one Verified QR per signer |
| Detect Tampering with Content Hash | SHA-256 fingerprint captured; edits auto-invalidate signatures |
| Lock Signature Records Permanently | Verified QRs become immutable — no admin override |
| Use Stored User Signature Only | Server reads `user_signature` / `signature` / `signature_image` custom field on User |
| Apply Real Digital Signature to PDFs (PAdES) | Enables Adobe's signature-panel cryptographic signing |
| Signature Type | What "Apply Signature" does — Visual Block / Cryptographic / Both |
| Watermark Mode | Disabled / Document Status / Custom Text |

**🌐 Tab 3 — Public Verification**

- **Detail Level Shown to Guests** — Minimal / Standard (default) / Full

**🖨️ Tab 4 — Print Dialog Features**

Control what appears on the Advanced Print page:

- Show Advanced Print Button on Forms
- Multiple Copies
- Header & Footer Repeat
- QR / Barcode Insertion
- Signature Block
- Live PDF Preview Pane

### ✍️ Sign a Document

1. Open the document (e.g., a Sales Invoice).
2. Click **Generate Verified QR** from the form's menu.
3. Draw a signature if required; confirm otherwise.
4. A Verified QR record is created with the UUID, timestamp, content hash, signer identity, and signature image (if captured or pulled from the user profile).

With multi-signer on, other users can add their own Verified QR for the same document.

### 🖨️ Generate a PDF (Advanced Print)

1. Open any allowlisted document form.
2. Click the **document icon** right next to Frappe's native Print icon.
3. The Advanced Print page opens:
   - Left sidebar — Print Format, Letter Head, Language, Copies, Header/Footer, QR, Signature, Watermark, Attach-to-doc
   - Right pane — live PDF preview
4. Change any option → preview re-renders within ~600 ms.
5. Click **Download PDF** when ready.

Menu (⋮) additionally offers: Print, Open in Full Page, Email with Attachment, Copy PDF Link, Refresh Preview, Back to Document.

**Two PDF pipelines, one app:** Scan Me ships two separate PDF paths on the same print formats.

- **Advanced Print button** (recommended) → `generate_chrome_pdf` → headless Chromium via Playwright. No external binary required on the server — the Chromium browser is auto-installed post-setup (see Installation). Bypasses the print format's `pdf_generator` field entirely.
- **Frappe's standard Print button** on the same print format → uses the format's `pdf_generator` value (`"wkhtmltopdf"` on the bundled formats, Frappe's built-in default). Requires `wkhtmltopdf` to be installed on the bench server.

Recommendation: use the Advanced Print button for anything that should render consistently across setups. The standard button works when `wkhtmltopdf` is installed; otherwise Frappe returns an engine error and the user should switch to the Advanced button.

### 🌐 Verify a Document

Anyone can visit `/verify_document/` on your site — no login required.

1. Scan the QR via camera or paste the code manually.
2. Get one of:
   - **✅ Document Authentic** — QR matches and (if hashing is on) the document is unchanged since signing
   - **⚠ Signature Invalidated** — QR matches but document content has changed
   - **ⓘ Not Recognised** — QR is unknown

Admin-configurable detail level controls how much metadata guests see.

### 🔐 PAdES — Green Badge in Adobe Reader

PAdES makes Adobe Reader display the full signature panel with cryptographic integrity verification.

**Step 1** — Turn on *Apply Real Digital Signature to PDFs (PAdES)* + set *Signature Type* to *Cryptographic* or *Both*.

**Step 2 (automatic)** — On first use, a self-signed certificate is generated at `sites/<site>/private/files/scan_me/signing.pfx`. Adobe shows a **yellow** "signer's identity is unknown" banner.

**Step 3 (optional, for green badge)** — Replace the PFX with a CA-issued certificate from any trusted authority (eMudhra, DigiCert, Sectigo, etc.) and update `scan_me_signing_password` in `site_config.json`:

```bash
cp /path/to/your-ca-cert.pfx sites/<site>/private/files/scan_me/signing.pfx
# Edit site_config.json: update scan_me_signing_password to your PFX password
```

No code change. Adobe now shows **"Signed and all signatures are valid"**.

### 🖋️ Jinja Helpers

Use any of these in print formats, web pages, or email templates.

```jinja
{{ qr("encode any text") }}                     {# base64 QR data URI #}
{{ barcode("12345", "code128") }}               {# base64 barcode #}
{{ qr_link(doc.doctype, doc.name) }}            {# QR with desk URL #}
{{ qr_img("any text") }}                        {# <img class="scan-me-qr"> #}
{{ qr_link_img(doc.doctype, doc.name) }}        {# desk URL QR as <img> #}
{{ verify_qr(doc.doctype, doc.name) }}          {# Verified QR payload (uuid|hash) #}
{{ verify_qr_img(doc.doctype, doc.name) }}      {# Verified QR as <img>; empty if unsigned #}
```

The `class="scan-me-qr"` marker on `qr_img` / `qr_link_img` / `verify_qr_img` lets the Advanced Print page detect existing QRs and avoid double-insertion.

### 📄 Bundled Templates

| Name | Doctype | Use |
|---|---|---|
| Sales Invoice Scan Me | Sales Invoice | Full-featured invoice |
| Basic HTML Template by Scan Me | (Sales Invoice; retargetable) | Minimal starter — duplicate for your own formats |
| Letter Head By Scan Me | — | Reference letter head (fixture, not set as default) |

All are "standard" formats — duplicate via **Print Format → ⋮ → Duplicate**, rename, retarget doctype if needed, and customize.

For best practices, the complete utility-class reference, body-header/footer extraction, and worked examples, see **[PRINT_FORMAT_GUIDE.md](PRINT_FORMAT_GUIDE.md)**.

### 📏 Limits & Rate Limits

- Public verify: 30 requests / 60 seconds / IP
- Copies per PDF: max 5
- Signature image: PNG / JPEG, max 2 MB

### 🧾 Permissions

| Action | Required |
|---|---|
| Generate Verified QR | `read` on target doctype, user is not Administrator |
| Download PDF | `print` on target doctype |
| Attach PDF to document | `write` on target doctype |
| Public verify | none (rate-limited) |
| Edit Scan Me Settings | System Manager |

---

## Part 2 — Technical Reference

### 🧱 Architecture

```
┌──────────────────────────────────────────────────────────┐
│                Frappe Desk (UI)                          │
│  Form toolbar │ Advanced Print page │ /verify_document/  │
└────┬──────────┴────────┬────────────┴────────┬───────────┘
     ▼                   ▼                     ▼
  ┌───────────────────────────────────────────────────┐
  │              Whitelisted API layer                │
  │  generate_chrome_pdf │ generate_verified_qr │ …  │
  └──┬──────────────┬──────────────────┬──────────────┘
     ▼              ▼                  ▼
  Playwright +   Verified QR     verify_document_qr
  Chromium PDF    DocType         (hash compare)
  + PyHanko
```

### 📁 Directory Layout

```
scan_me/
├── __init__.py                      version + PLAYWRIGHT_BROWSERS_PATH bootstrap
├── hooks.py                         app metadata, fixtures, jinja methods
├── install.py                       Chromium auto-install (bench-local cache)
├── pyproject.toml                   Python deps
├── patches.txt                      ordered patch list
├── fixtures/letter_head.json        reference Letter Head (is_default: 0)
├── patches/v0_0_1/                  settings backfill patches
├── public/js/
│   ├── generate_qr.js               form button → Verified QR
│   └── hardcopy_button.js           injects Advanced Print icon
├── www/verify_document/             public verify page
├── api/
│   ├── pdf/                         Chromium PDF pipeline (package)
│   │   ├── __init__.py              re-exports generate_chrome_pdf
│   │   ├── generator.py             whitelisted entry point + orchestration
│   │   ├── assembly.py              multi-copy merge + page-mode rendering
│   │   ├── attach.py                attach-to-doc helper
│   │   ├── css.py                   PRINT_CSS (base + edge-cases + utility classes)
│   │   ├── images.py                base64 embed + path-traversal guard
│   │   ├── letterhead.py            Letter Head + body-header/footer extraction
│   │   ├── options.py               JSON options schema parsing
│   │   ├── pades.py                 PAdES signing dispatch
│   │   ├── qr.py                    in-PDF QR overlay
│   │   ├── signature.py             per-page "Signature valid" stamp
│   │   └── watermark.py             rotated overlay watermark
│   └── verify_document_qr.py        public verify endpoint
├── utils/
│   ├── generate_qr.py               Verified QR creation
│   ├── jinja_functions.py           qr, barcode, qr_link, verify_qr, …
│   ├── pades.py                     PyHanko cert + signing
│   └── verification.py              hash, payload encode/decode, settings
└── scan_me/
    ├── doctype/
    │   ├── scan_me_settings/        Single — tabbed form + row validate()
    │   ├── scan_me_doctype/         child table (allowlist; validate on parent)
    │   └── verified_qr/             signature records (with lock)
    ├── page/scan_me_print/          Advanced Print desk page
    └── print_format/
        ├── sales_invoice_scan_me/
        └── basic_html_template_by_scan_me/
```

### 🗂️ DocTypes

| DocType | Type | Purpose |
|---|---|---|
| **Scan Me Settings** | Single | Tabbed form with all toggles + allowlist |
| **Scan Me Doctype** | Child table | Per-doctype allowlist row — `ref_doctype`, `enable`, `signature_required` |
| **Verified QR** | Standard | One row per signature — `unique_id`, `ref_doctype`, `ref_docname`, `signed_by`, `signed_on`, `signature`, `content_hash`, `created_on`. Lock logic in controller. |

### 🔌 Whitelisted APIs

**Public (allow_guest)**

| Endpoint | Rate limit |
|---|---|
| `scan_me.api.verify_document_qr.verify_document_qr(uuid)` | 30/60s per IP |

**Authenticated**

| Endpoint | Purpose |
|---|---|
| `scan_me.api.pdf.generator.generate_chrome_pdf(doctype, name, print_format, letter_head, options, preview_mode)` | Render Chromium PDF (also resolvable as `scan_me.api.pdf.generate_chrome_pdf` via the package re-export) |
| `scan_me.utils.generate_qr.generate_verified_qr(doctype, docname, signature_data)` | Create Verified QR |
| `scan_me.scan_me.doctype.scan_me_settings.scan_me_settings.get_dialog_settings()` | Dialog toggles + signature_type + watermark_mode |
| `scan_me.scan_me.doctype.scan_me_settings.scan_me_settings.get_form_integration()` | Allowlist + Advanced Print button visibility |
| `scan_me.scan_me.doctype.scan_me_settings.scan_me_settings.get_print_defaults(doctype)` | Default print format + letter head |
| `scan_me.scan_me.doctype.scan_me_settings.scan_me_settings.get_allowed_doctypes()` | List of allowlisted doctypes |
| `scan_me.scan_me.doctype.verified_qr.verified_qr.check_button_required(doctype, docname)` | Should the form show the Generate QR button |
| `scan_me.scan_me.doctype.verified_qr.verified_qr.check_existing_verified_qr(doctype, docname, signed_by)` | Existing signature check |

### 🧰 Jinja helpers

Registered in `hooks.py:jinja.methods`:

- `qr(data, clearity=8, border=4, fill_color, back_color, include_logo)` → base64 data URI
- `barcode(data, barcode_type="code128", …)` → base64 data URI
- `qr_link(doctype, name, …)` → QR encoding the desk URL
- `qr_img(data, …, size="30mm")` → `<img class="scan-me-qr">`
- `qr_link_img(doctype, name, …, size="30mm")` → `<img class="scan-me-qr">`
- `verify_qr(doctype, name, …)` → QR encoding `uuid|hash` (empty if unsigned)
- `verify_qr_img(doctype, name, size="30mm")` → `<img class="scan-me-qr">` for verification

### 🧮 PDF Options Schema

`options` is a JSON string passed to `generate_chrome_pdf`. See `api/pdf.py:DEFAULT_OPTIONS`.

| Key | Type | Values |
|---|---|---|
| `copy_count` | int | 1–5 |
| `copy_labels` | str | comma-separated; empty = no stamp |
| `header_mode` / `footer_mode` | str | All pages / First page only / Last page only / First and last pages / None |
| `include_qr` | 0/1 | |
| `qr_position` | str | Top Right / Top Left / Bottom Right / Bottom Left |
| `qr_source` | str | Verified QR Link / Document URL / Custom Text |
| `qr_custom_text` | str | |
| `qr_force_insert` | 0/1 | ignore `scan-me-qr` marker detection |
| `append_signature` | 0/1 | visual signature card |
| `apply_pades` | 0/1 | cryptographic PDF signing |
| `watermark_text` | str | literal text, or `"__status__"` sentinel |
| `attach_to_doc` | 0/1 | save PDF as attachment on download |

### 🔑 Verified QR Payload

- Without hash: `<uuid>` (36 chars)
- With hash: `<uuid>|<sha256-hex>` (101 chars, pipe-separated)

Encode: `scan_me.utils.verification.build_qr_payload(uuid, content_hash)`
Decode: `parse_qr_payload(raw)` → `(uuid, content_hash_or_None)`

### 🧪 Content Hash Algorithm

`compute_doc_hash(doctype, name)` in `utils/verification.py`:

1. `doc.as_dict(convert_dates_to_str=True)`
2. Strip meta keys (`modified`, `modified_by`, `creation`, `owner`, `_liked_by`, `_comments`, `_user_tags`, `_assign`, `idx`)
3. Recursively strip from child tables
4. `json.dumps(cleaned, sort_keys=True, default=str)`
5. `sha256(serialized).hexdigest()` → 64-char hex

### 🖋️ PAdES Implementation

`utils/pades.py`:

- **Storage** — `sites/<site>/private/files/scan_me/signing.pfx` (PKCS#12, mode 0600)
- **Password** — `site_config.json` → `scan_me_signing_password` (auto-generated, 32-char URL-safe token)
- **Cert** — 5-year self-signed, RSA-3072, SHA-256; Subject CN from Default Company
- **Visible stamp** — 180×60 pt at bottom-right of last page
- **Preview mode** skips PAdES to stay responsive

### 🪝 Hooks

```python
app_include_js = [
    "assets/scan_me/js/qrcode.min.js",
    "/assets/scan_me/js/generate_qr.js",
    "/assets/scan_me/js/hardcopy_button.js",
]
jinja = { "methods": [ … ] }
fixtures = [
    {"doctype": "Letter Head",
     "filters": [["name", "in", ["Letter Head By Scan Me"]]]},
]
```

### 🔧 Patches

Five post-model-sync patches backfill defaults on existing installs (all idempotent):

| Patch | Default set |
|---|---|
| `set_dialog_defaults` | Print Dialog toggles → 1 |
| `set_verify_detail_default` | `public_verify_detail` → Standard |
| `set_signature_type_default` | `signature_type` → Both (if PAdES was on) / Visual Block |
| `set_watermark_mode_default` | `watermark_mode` → Disabled |
| `set_advanced_print_button_default` | `enable_advanced_print_button` → 1 |

### 🧩 Extension Points

- **New signable doctype** — add a row in Scan Me Settings → Allowed Documents. No code.
- **Custom QR content** — pass `qr_source: "Custom Text"` with `qr_custom_text` in the options payload.
- **Custom stored signature** — add `user_signature` (Attach Image) Custom Field to User, then turn on "Use Stored User Signature Only".
- **Custom watermark source** — override `_resolve_watermark_text` in `api/pdf/watermark.py` or preprocess `watermark_text` client-side.
- **CA-issued PAdES cert** — drop your `.pfx` at `sites/<site>/private/files/scan_me/signing.pfx`, update password in `site_config.json`.

### 📚 Dependencies

| Package | Version |
|---|---|
| qrcode | ~=8.2 |
| python-barcode | ~=0.16.1 |
| playwright | ~=1.47 |
| pypdf | ~=6.1.3 |
| pyHanko | ~=0.25 |
| cryptography | >=41 |

### 🆘 Support

- Issues / PRs: https://github.com/Tusharp21/scan_me/issues
- Wiki: https://github.com/Tusharp21/scan_me/wiki
- Email: ptusharwrk139@gmail.com

### 🔐 Privacy & Policies

- Privacy Policy: https://tusharp21.github.io/scan-me/privacy_policy/
- Terms & Conditions: https://tusharp21.github.io/scan-me/terms/
- Support Policy: https://tusharp21.github.io/scan-me/support/

### 📄 License

MIT — see `license.txt`.
