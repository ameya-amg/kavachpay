# KavachPay — On-Device UPI & Scam Shield

> **Track:** FinTech and Commerce · **Event:** iQOO Builders Cup – India Edition (Dec 2026)  
> **Tagline:** Real-time, on-device warnings against UPI fraud, spoofed QR/screenshots, and "digital arrest" scam calls—built natively for Android with LiteRT/NNAPI.

---

## 1. The Problem

India processes over **15 billion UPI transactions every month**, leaving everyday smartphone users, senior citizens, and micro-merchants exposed to real-time social-engineering fraud:

1. **Fake UPI Payment Screenshots & Tampered Receipts:** Shopkeepers and sellers are shown doctored payment confirmation screenshots during busy hours.
2. **Malicious Collect Requests & Spoofed QR Codes:** Users mistake "Request Money" prompts for incoming payments or scan tampered merchant QR stickers.
3. **"Digital Arrest" & Screen-Share Scams:** Fraudsters impersonate police, CBI, customs, or bank officials over voice/video calls, keeping victims under psychological pressure while coercing them to install remote-access apps or transfer money.

Existing anti-fraud tools either act **after** money is lost or require uploading sensitive bank notifications, screenshots, and call audio to remote servers—creating latency and severe privacy risks.

---

## 2. The Solution: KavachPay

**KavachPay** is a privacy-first Android co-pilot (**always-on screen/QR guard, plus opt-in mic capture during calls**) that **warns users at the exact moment of decision, before money moves**, without sending financial screens, SMS/notifications, or call audio to the cloud.

### Core Capabilities

| Module | What It Catches | How the Phone Handles It |
| :--- | :--- | :--- |
| **1. Pre-Pay UPI & Collect Guard** | Collect-request scams, suspicious VPA handles, urgency/reward lures as payment screens appear | Read-only `AccessibilityService` + `NotificationListenerService` + lightweight on-device classifier triggers a high-contrast warning overlay before the user pays |
| **2. QR & Screenshot Verifier** | Spoofed/overlaid QR payloads, mismatched merchant VPAs, doctored payment confirmation screenshots | **CameraX + ML Kit OCR / Barcode** + rule checks (transaction ID format, timestamp/status consistency, editing-app traces) working offline |
| **3. Live Scam-Call & Coercion Shield** | Hindi/Hinglish/English "digital arrest" scripts, fake KYC/customs threats, OTP/PIN requests during calls | **CallScreeningService + opt-in speakerphone mic capture** + offline ASR + lightweight on-device classifier triggers haptic SOS vibration + visual banner + optional guardian alert |
| **4. Remote-Access Conflict Detector** | Active screen-sharing or remote-control apps running alongside UPI/banking apps | Android foreground/installed-package & projection risk checks surface a warning before sensitive flows |

---

## 3. System Architecture (On-Device First)

```mermaid
flowchart TD
    subgraph Phone["Android Device (LiteRT / NNAPI + CPU)"]
        CAM["CameraX + ML Kit\n(QR & Receipt OCR)"] --> PRE["Local Pre-Processor\n(UPI URI Parser & Rule Checks)"]
        MIC["Speakerphone Mic Capture\n(Opt-In Offline ASR)"] --> CLS["Lightweight On-Device Classifier\n(LiteRT / TFLite · SLM on Roadmap)"]
        SYS["Accessibility & Notification\nListeners (Read-Only)"] --> PRE
        PRE --> CLS
        CLS --> RISK["Risk Engine\n(Score 0–100 + Explainable Reason)"]
        RISK -->|"Low Risk"| OK["Silent Pass\n(Minimal Battery/UX Friction)"]
        RISK -->|"High Risk"| GUARD["Instant Warning:\nHaptic Buzz + Overlay Alert +\n1-Tap Guardian SOS"]
    end

    CLOUD["Optional Encrypted Threat Hash Sync\n(Known Fraud VPAs / Domains Only — Zero PII)"] -.->|"Offline-Capable"| RISK
```

### Why the Phone Is Irreplaceable
- **Real-Time Pre-Pay Warnings:** Scams happen in 10–30 seconds during a call or checkout; warnings must trigger locally on the phone before the user pays.
- **On-Device Financial Privacy:** Banking notifications, UPI screens, and call transcripts stay on the phone—no audio or screens are uploaded.
- **Hardware & OS Integration:** Depends directly on Android's camera pipeline, haptics motor, microphone, `CallScreeningService`, `NotificationListenerService`, and `AccessibilityService`—impossible as a web app.
- **HackTracker-Friendly Footprint:** Event-driven inference (triggers only on camera scan, payment screen foregrounding, notification arrival, or opt-in speakerphone call mode) keeps idle battery drain, thermals, and frame drops minimal.

---

## 4. Tech Stack & MVP Scope

| Layer | Technology |
| :--- | :--- |
| **Mobile App** | Native Android (Kotlin, Jetpack Compose, Material 3) |
| **Camera & Vision** | CameraX, Google ML Kit (Barcode Scanning & On-Device Text Recognition v2) |
| **On-Device AI** | Lightweight on-device classifier (LiteRT / TFLite) via NNAPI for Hindi/Hinglish/English; on-device SLM on roadmap |
| **Voice / Audio** | Opt-in speakerphone mic capture with offline ASR (Vosk / Whisper-tiny) |
| **System Signals** | `CallScreeningService`, `NotificationListenerService`, `AccessibilityService` (read-only UI event filter), `VibratorManager` |
| **Local Storage** | Room + EncryptedSharedPreferences (local risk logs & trusted guardian contacts) |

---

## 5. Roadmap (Round 2 → Grand Finale)

- **Round 1 (Dec 9–15): Idea & Architecture** — Finalize threat taxonomy (UPI collect, QR swap, fake screenshot, digital arrest scripts) and system architecture.
- **Round 2 MVP Prototype (Dec 16–20):**
  - Working Android APK with **QR & UPI URI Checker** (CameraX + ML Kit).
  - **Payment Screenshot Verifier** (OCR + rule checks: transaction ID format, timestamp/status consistency, editing-app traces).
  - **Scam-Call & Screen-Share Guard** (opt-in speakerphone mic capture + Hindi/Hinglish/English classifier + overlay warning + guardian SOS trigger).
- **Grand Finale on iQOO 16 (Dec 26–27):**
  - Optimize LiteRT/NNAPI execution, memory, thermals, and battery efficiency for clean HackTracker telemetry.
  - Evaluate compact on-device SLM upgrade where device headroom permits.
  - End-to-end live stage demo using real QR codes, doctored screenshots, and a live speakerphone scam-call simulation.

---

## 6. Business Viability & Impact

- **Target Users:** 350M+ Indian UPI users, elderly parents (high-value target for digital arrest scams), and 60M+ kirana/micro-merchants vulnerable to fake payment screenshots.
- **Revenue Model:**
  1. **B2C Freemium ("Family Shield"):** Free personal QR/UPI guard; paid ₹49–₹99/month family plan alerting children/guardians when an elderly parent encounters a high-risk scam call or screen-share attempt.
  2. **B2B2C SDK Licensing:** Lightweight on-device risk-scoring SDK licensed to UPI apps, neobanks, and merchant soundbox/POS platforms.
