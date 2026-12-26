# mascot-receipt
# 🦍 Mascot Events Receipt Generator

A mobile-friendly web app for a mascot events business in Ahmedabad.
It creates advance receipts and bills as PDF and keeps the records in Google Sheets.

**Live app (login required):** https://tushal1612.github.io/mascot-receipt/

## ✨ Features
- Password-locked website (AES-GCM encrypted page)
- Advance receipt, bill and full-payment receipt
- PDF download and share
- Automatic receipt numbers (ME-2026-001)
- Saved receipts shared across phones
- Custom logo, terms and signature

## 🛠 Tech Stack
| Part | Technology |
|------|------------|
| Front end | HTML, CSS, JavaScript |
| PDF | Canvas + jsPDF |
| Back end | Google Apps Script |
| Database | Google Sheets |
| Hosting | GitHub Pages |

## ⚙️ How It Works
1. The user logs in and the page is decrypted in the browser.
2. The user fills in the client and event details.
3. Google Apps Script assigns the receipt number and saves the record.
4. The app creates a PDF that can be sent to the client.

## 🔒 Note
The source in this repository is encrypted. Passwords and the Apps Script URL are not stored in plain text.

## 👤 Author
TUSHAL K. PATIL, Computer Engineering student
