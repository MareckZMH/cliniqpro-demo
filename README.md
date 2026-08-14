# 🏥 CliniqPro — Medical Record Management System

> **Live demo:** https://mareckzmh.github.io/cliniqpro-demo/

CliniqPro is a **local-first medical records management system** specialized in **obstetrics**, built with **React 19 + Vite** and packaged as a native **Electron desktop application** for Windows. Patient data stays entirely on the doctor's machine — no cloud dependency, maximum confidentiality.

This repository hosts the **web demo** of the application (compiled build served via GitHub Pages). The full desktop application (with native features) is distributed as a standalone `.exe` installer.

---

## ✨ Features

### Patient Management
- Complete patient identity management with an intuitive searchable interface
- Central patient dashboard for quick access to medical histories

### Obstetric Records (CPN / Partographie)
- **CPN (Prenatal Consultations):** full visit tracking, clinical notes, and follow-up schedules
- **Partographie:** live graphical tracking of labor progression (dilation, fetal heart rate, contractions)
- **Accouchement (Delivery):** structured birth records
- **Surveillance:** post-delivery monitoring and patient follow-up
- **Dossier Obstétrical:** consolidated obstetric file per patient

### Analytics & Reporting
- Real-time **dashboard** (activity center) with live statistics
- Advanced statistics module: activity analysis, success rates, blood-group distribution
- **Weight tracking** charts and visualization

### Reliability & Security
- **Local-First storage:** all data stored in the browser's IndexedDB (Dexie.js) — works offline
- **Triple protection:** local data + encrypted cloud backup + physical USB export
- **AES-256 encryption** (CryptoJS) for all exported data
- Auto-backup with a silent background sync manager

### Licensing (Feature Gating)
- **BASIC:** full patient + obstetric record management
- **PRO:** advanced statistics, encrypted local export (USB), data import
- **ELITE:** Google Drive cloud sync (App Data Folder) + automatic 30-min background backups

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| Frontend | React 19, Vite 7, React Router, Lucide icons |
| Storage | IndexedDB via Dexie.js |
| Security | AES-256 (CryptoJS), Electron `safeStorage` |
| Desktop | Electron 36 (contextIsolation enabled) |
| Charts | Recharts |
| Packaging | electron-builder (NSIS installer) |

---

## 🚀 Run the Web Demo Locally

```bash
# 1. Install dependencies
npm install

# 2. Start the Vite dev server
npm run dev        # → http://localhost:5173

# 3. Or serve the production build
npm run build
npm run preview    # → http://localhost:5173
```

## 💻 Run as Desktop App

```bash
npm run electron:dev      # dev mode with Electron window
npm run electron:build    # build the Windows .exe installer
```

---

## ⚠️ Web Demo vs Desktop App

The browser demo runs the same interface with full functionality (all data stays in the browser's local database). The following **native desktop features** are only available in the packaged Electron application:

- Google Drive cloud synchronization
- OS-level encrypted storage (`safeStorage`)
- Automatic background backups to the system cache
- Opening PDF/DOCX clinical guides directly

---

## 🔗 Links

- **Live demo:** https://mareckzmh.github.io/cliniqpro-demo/
- **Source repo (private):** ask the author for access
