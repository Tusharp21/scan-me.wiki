# QR Code Scan Me - Frappe Application

**Version:** 1.0  
**Compatible with:** Frappe v15+ / ERPNext v15+

---

## 1. Overview

**QR Code Scan Me** is a Frappe/ERPNext application that enables seamless QR code and barcode scanning for documents, products, and items within your Frappe system. The app allows users to:

- Generate QR codes and barcodes for any document.
- Verify QR codes and barcodes via a web interface or mobile camera.
- Maintain a master record of verified QR codes for audit and tracking.
- Integrate QR code scanning in custom workflows (e.g., attendance, product verification, delivery confirmation).

This application is designed to be lightweight, secure, and easy to use for businesses of any size.

---

## 2. Features

### 2.1 QR Code and Barcode Generation
- Generate QR codes and barcodes for any selected document.
- Support multiple barcode formats: Code128, QR Code, etc.
- Automatically store generated codes in the document or a central master.

### 2.2 QR Code Verification
- Scan QR codes using a mobile or desktop camera.
- Verify QR codes in real-time.
- Track verification status (Valid / Invalid / Not Found).
- Maintain a **Verified QR Master** to prevent duplicate or fraudulent entries.

### 2.3 Web and Desktop Integration
- Web interface to scan and verify codes.
- Works with laptop webcams or mobile devices.
- Optional integration with ERPNext workflows (e.g., sales orders, stock entries).

### 2.4 Reporting
- List of all verified QR codes.
- Export verification logs in CSV or PDF format.
- Quick search by document, QR code hash, or verification status.

### 2.5 Security & Audit
- Each verification event is logged with timestamp, user, and device.
- Optional restrictions on QR code generation by role.
- Prevents duplicate QR codes and tampering.

---

## 3. Installation

1. **Clone the repository:**
```bash
cd frappe-bench/apps
git clone <your-repo-url> qr_code_scan_me
```

2. **Install the app in your site:**
```bash
cd ../
bench --site <your-site-name> install-app qr_code_scan_me
```

3. **Build assets (if needed):**
```bash
bench build
bench clear-cache
```

4. **Restart Frappe/ERPNext:**
```bash
bench restart
```

---

## 4. Configuration

### 4.1 DocType Integration
- The app provides a **Generate QR/Barcode** button in supported doctypes.
- You can configure which doctypes show this button in the app settings.

### 4.2 Verified QR Master
- Stores all generated and verified QR codes with:
  - **Document Type**
  - **Document Name**
  - **UUID / Hash**
  - **Verification Status**
  - **Timestamp & User**

### 4.3 Web Page Setup
- A dedicated web page allows scanning QR codes using the camera.
- The page can be accessed via URL and embedded in custom dashboards.

---

## 5. Usage

### 5.1 Generating QR Codes
1. Open the document in a supported doctype.
2. Click the **Generate QR/Barcode** button.
3. The QR code is generated and saved in the **Verified QR Master**.
4. Optionally, download or print the QR code.

### 5.2 Scanning QR Codes
1. Navigate to the QR Scan web page.
2. Allow camera access.
3. Scan the QR code.
4. The app will automatically verify the QR code and show the status.

---

## 6. Developer Notes

### 6.1 Jinja Functions for Developers
This app provides built-in **Jinja methods** that developers can use inside custom print formats.

Add the following to your `hooks.py` (already included in this app):
```
jinja = {
    "methods": [
        "scan_me.utils.jinja_functions.qr",
        "scan_me.utils.jinja_functions.barcode",
        "scan_me.utils.jinja_functions.qr_link",
    ],
}
```

---
## Jinja Usage Examples
Developers can use the following examples inside print formats:

### **QR for Data**
```
<h4>QR for Data</h4>
<img src="{{ qr(doc.name, clearity=10, fill_color='black', include_logo=True) }}" width="120">
```

### **QR for Document Link**
```
<h4>QR for Document</h4>
<img src="{{ qr_link('Sales Invoice', doc.name, clearity=10, fill_color='blue') }}" width="120">
```

### **Item Barcode**
```
<h4>Item Barcode</h4>
<img src="{{ barcode(doc.name, barcode_type='code128', module_height=25) }}" width="200">
```

### **Generate All Barcode Types**
```
{% set barcode_types = ["code128", "code39", "ean13", "ean8", "upc", "isbn10", "isbn13", "pzn", "jan", "issn", "gs1"] %}

<h4>All Barcode Types</h4>
{% set types = ["code128", "ean13", "upc", "code39", "isbn13", "issn", "jan"] %}
{% for t in types %}
  <p><b>{{ t }}</b><br>
  {% set img = barcode('123456789012', barcode_type=t) %}
  {% if img %}
      <img src="{{ img }}" width="200">
  {% else %}
      <small style="color:gray;">(Not generated)</small>
  {% endif %}
  </p>
{% endfor %}
```

---
## Jinja Function Arguments
### **1. qr(data, clearity=5, fill_color='black', include_logo=False)**
| Argument | Type | Description |
|---------|------|-------------|
| **data** | string | Value/Text to convert into QR code |
| **clearity** | int | QR resolution level (default 5) |
| **fill_color** | string | QR color (CSS color formats supported) |
| **include_logo** | boolean | Add app logo inside QR |

---
### **2. qr_link(doctype, docname, clearity=5, fill_color='black')**
| Argument | Type | Description |
|---------|------|-------------|
| **doctype** | string | Frappe DocType name |
| **docname** | string | Document name (ID) |
| **clearity** | int | QR resolution |
| **fill_color** | string | Color of QR |

This function generates a QR that opens the document’s URL directly.

---
### **3. barcode(data, barcode_type='code128', module_height=20)**
| Argument | Type | Description |
|---------|------|-------------|
| **data** | string | Value/Text to convert into Barcode |
| **barcode_type** | string | Barcode format (code128, code39, ean13, isbn13, etc.) |
| **module_height** | int | Height of the bars |

---
This app provides built-in **Jinja methods** that developers can use inside custom print formats.

Add the following to your `hooks.py` (already included in this app):

```
jinja = {
    "methods": [
        "scan_me.utils.jinja_functions.qr",
        "scan_me.utils.jinja_functions.barcode",
        "scan_me.utils.jinja_functions.qr_link",
    ],
}
```

#### Usage in Print Formats:
You can now directly use:
- `qr(value)` – Generate QR Code
- `barcode(value)` – Generate Barcode
- `qr_link(value)` – Generate URL + QR

Example inside **Jinja Print Format**:
```
{{ qr(doc.name) }}
{{ barcode(doc.item_code) }}
{{ qr_link(doc.uuid) }}
```

---

### 6.2 Global JS Function for Adding QR in Form Fields
Developers can add QR code previews inside any Form field using the global JavaScript function:

```
add_qr_to_description(frm, fieldname, value);
```

#### Auto-Inject QR Codes Based on Description Keyword
If any field contains `'qr'` inside its description, QR will be automatically rendered:

```
frappe.ui.form.on("Verified QR", {
    refresh(frm) {
        if (!frm.doc) return;

        frm.fields.forEach(f => {
            const fieldname = f.df.fieldname;
            const desc = (f.df.description || "").toLowerCase();

            // Check if description mentions 'qr'
            if (desc.includes("qr")) {
                const value = frm.doc[fieldname];
                add_qr_to_description(frm, fieldname, value);
            }
        });
    },
});
```

---


- Uses **Html5Qrcode** library for camera scanning.
- Python server-side scripts handle QR code generation and verification.
- Compatible with Frappe REST API for integration with other apps.
- Logs every QR code verification event in the backend for auditing.

---

## 7. FAQs

**Q1: Can I restrict QR code generation to certain roles?**  
No, the app not allows role-based access to generate QR codes.

**Q2: What barcode types are supported?**  
Supports **Code128** and **QR Code** formats by default. Additional formats can be added.

**Q3: Can this app be used offline?**  
QR code generation works offline. Verification requires the Frappe server for checking against the master list.

---

## 8. Changelog

**v1.0.0**
- Initial release with QR code/barcode generation, verification, and web scanning.

---

## 9. Support

For any issues, feature requests, or marketplace support, contact:

- **Email:** ptusharwrk139@gmail.com  
- **GitHub:** https://github.com/Tusharp21/scan-me.git

