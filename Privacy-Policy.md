# Privacy Policy – Scan Me
**Last Updated:** 16/11/2025

---

## 1. Introduction
This Privacy Policy explains how **Scan Me** (“Application”, “App”, “We”, “Our”) handles data when you install or use the application in your Frappe/ERPNext instance.

Scan Me is a **self-hosted** QR generation and document verification tool.  
We do **not** collect, store, or transmit any personal data to external servers.

By using the App, you agree to the terms described in this Privacy Policy.

---

## 2. Data We Do NOT Collect
Scan Me does **NOT**:

- Collect personal information  
- Store document data outside your system  
- Track usage analytics  
- Send data to any external server  
- Store logs on the developer’s side  
- Use cookies or tracking scripts  

All information remains entirely inside **your own Frappe/ERPNext server**.

---

## 3. Data Processed Inside Your Server
Scan Me may process the following **within your own system only**:

- QR code data you generate  
- Document identifiers (doctype + document name)  
- Verification results  
- Scan timestamps (if your system logs them)  
- API request logs (your server controls this)

**None of this data leaves your server.**  
All processing happens locally using Frappe APIs.

---

## 4. QR Code Data
The App generates QR codes that may contain:

- Document links  
- Document names/IDs  
- Custom parameters (if added by you)

You control:

- What data goes into the QR  
- Where the QR is displayed  
- Who can access the scanned link

We do not control, store, or receive any QR data.

---

## 5. Camera Access
If you use the built-in scanner:

- The device camera is accessed **only for scanning QR codes**  
- Camera access is temporary and handled by the browser  
- The video stream is **not recorded or stored** by the App  
- No camera data leaves your device or server

The App uses **HTML5-Qrcode**, which guarantees privacy-safe camera usage.

---

## 6. API Usage
When you use Scan Me APIs:

- Your server handles all API requests  
- Response data is local to your Frappe instance  
- We do not receive any API logs

You are responsible for configuring:

- Access permissions  
- API security  
- Authentication rules  
- Rate limiting (already supported by Scan Me)

---

## 7. Data Sharing
Scan Me does **not** share any data with:

- Developers  
- Third-party companies  
- External servers  
- Analytics platforms  
- Advertisers

Your data stays entirely within **your infrastructure**.

---

## 8. Security of Your Data
We implement secure, industry-standard methods for:

- API validation  
- QR verification  
- Rate-limit protection  

However:

- You are responsible for overall server security  
- You must manage user access permissions in your ERPNext instance  
- You must protect your own database and hosting environment  

The App cannot secure systems improperly configured by users.

---

## 9. Third-Party Libraries
Scan Me uses privacy-safe, open-source libraries such as:

- **HTML5-Qrcode** (camera scanning)  
- **Python QR libraries** (QR generation)  
- **Frappe APIs**  

Each has its own privacy and license terms.  
Scan Me does not modify or extend their data collection behavior.

---

## 10. Children’s Privacy
Scan Me does not target or provide services directly to children.  
Any usage in educational environments must be supervised by the organization.

---

## 11. Changes to This Policy
We may update this Privacy Policy to improve privacy, security, or compliance.

If you continue using the App after an update, you accept the revised policy.

---

## 12. Contact
For privacy questions, support, or issue reporting:

- **GitHub Issues:** Add your repo issues link  
- **Email:** Optional  

We do not guarantee response time but aim to provide helpful guidance.

---

## 13. Summary (For Quick Reference)
- No data is collected  
- No data leaves your server  
- No logs or analytics are sent to the developer  
- Camera is used only for scanning  
- You control all data inside your ERPNext instance

---
