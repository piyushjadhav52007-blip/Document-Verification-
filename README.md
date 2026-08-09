# 🛡️ VERIFAST - Document Verification & Validation System

An enterprise-grade **Document Verification & Validation Platform** built with **React**, **Vite**, **Tailwind CSS**, **WebCrypto SHA-256 Hashing**, **Firebase Auth**, and **Cloud Firestore**.

![Platform License](https://img.shields.io/badge/License-MIT-emerald)
![React](https://img.shields.io/badge/React-19.0-indigo)
![Vite](https://img.shields.io/badge/Vite-8.2-cyan)
![Firebase](https://img.shields.io/badge/Firebase-12.17-amber)

---

## 🌟 Key Capabilities

1. **Automated Document OCR & Data Extraction**:
   - Upload certificates, identity proofs, invoices, and business licenses.
   - Real-time visual laser beam scanner extracting metadata attributes.

2. **WebCrypto SHA-256 Duplicate Detection**:
   - Calculates cryptographic digest of uploaded files to instantly flag duplicate submissions.

3. **Super Admin Approval & Review Workflow**:
   - Submissions start in **`PENDING`** state.
   - Super Admin (`admin@gmail.com` / `0000`) reviews submissions and clicks **`APPROVE`** or **`REJECT`**.

4. **User Dashboard & Real-Time Status Tracking**:
   - Regular users view status badges: **`PENDING`**, **`APPROVED`**, or **`REJECTED`**.

5. **Firebase Authentication & Cloud Storage**:
   - Email/Password sign-up & sign-in, Google OAuth, and Cloud Firestore record persistence.

6. **Auto-Generated Welcome Email**:
   - Automatically dispatches welcome email notification preview upon first-time client signup.

7. **Side-by-Side Inspection & PDF Certificate Generator**:
   - Downloadable formal **PDF Certificate of Authenticity** generated via `jsPDF`.

8. **Interactive REST API Integration Sandbox**:
   - Test endpoints (`POST /api/v1/verify`, `GET /api/v1/documents`, `POST /api/v1/detect-duplicates`, `GET /api/v1/health`) with copyable SDK snippets in JavaScript, cURL, Python, and Node.js.

---

## 🚀 Quick Start Instructions

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) installed (v18 or higher recommended).

### 1. Install Dependencies
```bash
npm install
```

### 2. Run Local Development Server
```bash
npm run dev
```
Open **[http://localhost:5173](http://localhost:5173)** in your browser.

### 3. Build for Production
```bash
npm run build
```

---

## 👑 Default Credentials

| Role | Email | Password |
|---|---|---|
| **Super Admin** | `admin@gmail.com` | `0000` |
| **Client / User** | Any registered email | Custom password |

---

## 📁 Repository Structure

```
VERIFICATION/
├── src/
│   ├── components/
│   │   ├── Navbar.jsx               # Sticky glassmorphic navigation header
│   │   ├── HeroLanding.jsx          # Animated landing page showcase
│   │   ├── DocumentUploadScanner.jsx# Drag & drop scanner & WebCrypto hashing
│   │   ├── DocumentDashboard.jsx    # User dashboard with status badges & filters
│   │   ├── DocumentDetailModal.jsx  # Side-by-side inspection & PDF generator
│   │   ├── AuditHistory.jsx        # Immutable audit trail timeline
│   │   ├── ApiSandbox.jsx           # Interactive REST API playground
│   │   ├── AdminPanel.jsx           # Super Admin control center & queue
│   │   ├── AuthModal.jsx            # Animated Sign In / Sign Up modal
│   │   ├── WelcomeEmailModal.jsx    # Dispatched welcome email preview
│   │   └── Footer.jsx               # Page footer & system status
│   ├── data/
│   │   ├── mockDocuments.js         # Status & document category types
│   │   └── mockUsers.js             # Registered user accounts dataset
│   ├── firebase/
│   │   └── config.js                # Firebase App, Auth & Firestore setup
│   ├── utils/
│   │   ├── crypto.js                # SHA-256 WebCrypto digest calculator
│   │   └── emailService.js          # Auto-generated welcome email dispatcher
│   ├── App.jsx                      # Main app router & state orchestrator
│   ├── index.css                    # Tailwind CSS v4 & custom animations
│   └── main.jsx                     # React entry point with ErrorBoundary
├── index.html                       # HTML5 template with SEO metadata
├── vite.config.js                   # Vite configuration
└── package.json                     # Project dependencies & scripts
```

---

## 📄 License
Distributed under the MIT License.
