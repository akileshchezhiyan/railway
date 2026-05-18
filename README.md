# 🚆 Laser QR Track Fittings – AI Inspection System

[![Live Demo](https://img.shields.io/badge/Live-Demo-orange?style=for-the-badge&logo=github)](https://akileshchezhiyan.github.io/railway/)
[![Firebase](https://img.shields.io/badge/Firebase-Realtime_DB-FFCA28?style=for-the-badge&logo=firebase)](https://firebase.google.com/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

> A real-time AI-powered railway fitting inspection system with QR scanning, vendor tracking, analytics, and cloud data storage — built for Indian Railways-style field operations.

---

## 📌 Project Overview

This web application enables railway field engineers to **scan QR codes on track fittings** using their mobile device camera, instantly fetch vendor details, log inspection records to the cloud, and view real-time analytics — all from a single-page progressive web app.

The system uses an **AI Repair module** that automatically sanitizes damaged or malformed QR codes before storage, ensuring data integrity even in harsh field conditions.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🔐 **Authentication** | Firebase Email/Password login & registration with validation |
| 📷 **QR Code Scanner** | Real-time camera-based scanning using `html5-qrcode` library |
| 🤖 **AI QR Repair** | Auto-sanitizes corrupt/partial QR data before storage |
| 🏭 **Vendor Lookup** | Fetches fitting details: vendor, warranty, zone, junction, maintenance schedule |
| ☁️ **Cloud Storage** | All inspection records stored in Firebase Firestore (real-time sync) |
| 📊 **Analytics Dashboard** | Live bar charts (Chart.js) showing daily scans, AI repairs & unique employees |
| 📥 **Excel Export** | One-click export of all inspection records to `.xlsx` via SheetJS |
| 📱 **Responsive Design** | Optimized for field mobile use (portrait/landscape) |
| 🎞️ **Animated UI** | Railway-themed animated rail overlay + parallax video background |

---

## 🛠️ Tech Stack

- **Frontend**: HTML5, Vanilla CSS, Vanilla JavaScript (ES Modules)
- **Authentication**: Firebase Auth v9
- **Database**: Firebase Firestore (real-time `onSnapshot` listeners)
- **QR Scanning**: [`html5-qrcode`](https://github.com/mebjas/html5-qrcode)
- **Charts**: [Chart.js](https://www.chartjs.org/)
- **Excel Export**: [SheetJS (xlsx)](https://sheetjs.com/)
- **Icons**: Font Awesome 6

---

## 🚀 How to Run

This is a **pure client-side application** — no build step or server needed.

1. **Clone the repo**
   ```bash
   git clone https://github.com/akileshchezhiyan/railway.git
   cd railway
   ```

2. **Open `index.html`** in any modern browser  
   *(or deploy directly to GitHub Pages / Firebase Hosting)*

3. **Register** with an email & password → **Login** → **Scan** a QR code

> ⚠️ Camera access is required for QR scanning. Use HTTPS or `localhost` for browser camera permissions.

---

## 📐 Architecture

```
User (Mobile/Desktop)
       │
       ▼
  index.html  ──── Firebase Auth ──────► Register / Login
       │
       ├── QR Scanner (html5-qrcode)
       │         │
       │         ▼
       │   AI Repair Module ──► Sanitized QR Code
       │         │
       │         ▼
       │   Vendor Details Fetch
       │         │
       │         ▼
       │   Firestore addDoc() ──► Cloud DB
       │
       ├── Real-time onSnapshot() ──► Inspection Records Table
       │
       └── Analytics (Chart.js) ──► Daily Scan Bar Chart
```

---

## 📊 Data Fields Tracked per Inspection

| Field | Example |
|---|---|
| Employee (Email) | `engineer@railways.in` |
| QR Data | `FIT-482` |
| Fitting ID | `FIT-482` |
| Location Zone | `Zone-3` |
| Junction Area | `Junction-7` |
| Vendor | `Rail Supplier Ltd` |
| Installed On | `2025-01-01` |
| Inspection Stage | `Factory` |
| Maintenance Last Done | `2025-06-01` |
| Maintenance To Be Done | `2025-12-01` |
| Replacement Date | `2026-01-15` |
| Timestamp | `18/05/2026, 01:30:45 PM` |

---

## 🔒 Security Notes

- Firebase API keys are **restricted** via Firebase Console (HTTP referrer & API restrictions).
- Firestore security rules should be configured to allow **only authenticated users** to read/write.
- Passwords are managed entirely by Firebase Auth (hashed, never stored locally).

---

## 📸 UI Preview

> **Login Page** → **QR Scanner Dashboard** → **Vendor Details** → **Analytics & Export**

The UI features:
- Navy blue & orange Indian Railways color palette
- Animated moving-rail overlay for visual identity
- Parallax railway video background
- Card-based glassmorphism layout
- Smooth page transitions

---

## 🎯 Use Case / Domain

This project is designed for the **Indian Railways Smart Maintenance** domain:
- Digitize QR-based asset tagging on track fittings
- Replace paper-based inspection logs with cloud-synced records
- Enable supervisors to monitor field engineer activity in real-time
- Export audit-ready Excel reports for compliance

---

## 👤 Author

**Akilesh Chezhiyan**  
B.E. – [Your Branch], [Your College]  
📧 [Your Email] | 🔗 [LinkedIn Profile]

---

## 📄 License

This project is open-source under the [MIT License](LICENSE).
