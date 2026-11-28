<div align="center">

# 🛡️ ProxiX

**Zero-Trust Biometric & Dynamic Ephemeral QR Attendance Verification System**

A dual-portal (Faculty Web + Student PWA/Mobile) attendance security platform designed to eliminate academic proxy attendance through rotating dynamic QR tokens, strict hardware UUID binding, local biometric verification, and real-time ledger synchronization.

---

[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-Realtime%20%26%20Auth-3ECF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com/)
[![WebAuthn](https://img.shields.io/badge/Biometrics-Face%2FFingerprint-EA4335?style=flat-square)](https://webauthn.io/)
[![License](https://img.shields.io/badge/License-MIT-gray?style=flat-square)](LICENSE)

</div>

<br />

## 🌟 The Proxy Attendance Problem

Traditional paper registers and static QR codes fail because students can easily photograph and forward static codes to absent classmates. 

**ProxiX** enforces a multi-factor physical presence verification chain:
1. **5-Second Ephemeral QR Rotation:** The faculty screen broadcasts an encrypted, time-bounded token that expires every 5 seconds.
2. **Hardware Device-Locking:** Student accounts are cryptographically bound to a unique device UUID. Simultaneous logins or device transfers require secondary authorization.
3. **Local Biometric Challenge:** Prior to submitting the scanned token, the student must pass local biometric verification (FaceID / Fingerprint) on their authenticated device.
4. **Instant WebSocket Sync:** The instructor's dashboard reflects attendance confirmations in real time with zero manual page refreshes.

---

## 🏗️ Verification Handshake Protocol

```mermaid
sequenceDiagram
    autonumber
    actor Faculty as 👨‍🏫 Faculty Portal
    actor Student as 📱 Student Device
    participant Supabase as ⚡ Supabase Realtime & DB

    Faculty->>Supabase: Create Attendance Session
    loop Every 5 Seconds
        Faculty->>Faculty: Generate Cryptographic Ephemeral Token
        Faculty->>Student: Broadcast Dynamic Rotating QR
    end

    Student->>Student: Scan QR & Capture Token
    Student->>Student: Verify Device Hardware UUID Lock
    Student->>Student: Execute Local Biometrics (Face / Fingerprint)
    
    critical Verify & Commit
        Student->>Supabase: Submit {SessionID, Token, StudentID, Timestamp}
        Supabase->>Supabase: Validate Token Validity Window (TTL < 5s)
        Supabase->>Supabase: Check Attendance Status (No Duplicates)
        Supabase-->>Faculty: Real-Time WebSocket Push (Student Marked Present)
        Supabase-->>Student: Attendance Confirmed ✅
    end
```

---

## 🚀 Key Capabilities

- **Ephemeral QR Rotation Engine:** Continuous 5-second token cycling renders screenshot/proxy sharing completely non-functional.
- **Hardware Device Fingerprinting:** Prevents one student from logging into multiple accounts on a single phone.
- **Auditable Manual Overrides:** Faculty can manually adjust records with required mandatory justification logs for compliance.
- **Defaulter Analytics:** Identifies and highlights students falling below mandatory institutional thresholds (e.g. `< 75%`).
- **Session Sealing:** One-click session finalization locking database tables against subsequent modification.

---

## 💻 Tech Stack

- **Frontend & Interfaces:** React 18, Vite, Tailwind CSS, Lucide Icons, Canvas QR Generator.
- **Backend-as-a-Service:** Supabase (PostgreSQL, Row-Level Security, Realtime Channels, Auth).
- **Authentication & Security:** WebAuthn / Native Device Biometrics, SHA-256 session token generation.

---

## 🚀 Quickstart

### 1. Installation

```bash
git clone https://github.com/Riwitika/ProxiX.git
cd ProxiX

npm install
```

### 2. Configure Environment

Create a `.env` file in the root directory:
```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### 3. Launch Development Server

```bash
npm run dev
```

Visit `http://localhost:5173` to access the Faculty Dashboard and `/proxix-student` for the Student mobile view.

---

<div align="center">
<sub>Designed & Maintained by <a href="https://github.com/Riwitika">Riwitika</a></sub>
</div>
