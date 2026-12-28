<div align="center">

# ⚡ ProBill: Estimates & Invoices
### *High-Performance Offline Invoicing, Estimate Builder & POS Suite*

[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS%20%7C%20Web-blue?style=for-the-badge&logo=flutter)](https://flutter.dev)
[![Architecture](https://img.shields.io/badge/Database-100%25%20On--Device%20SQLite-003B57?style=for-the-badge&logo=sqlite)](https://sqlite.org)
[![Compliance](https://img.shields.io/badge/Store%20Compliance-Google%20Play%20%7C%20Apple%205.1.1-success?style=for-the-badge&logo=google-play)](https://play.google.com)
[![Publisher](https://img.shields.io/badge/Publisher-Jini%20Media%20Inc.-emerald?style=for-the-badge)](https://jinimediainc-crypto.github.io/probill-website/)

---

### 🌐 Official Web Portal & Compliance Hub
**[Live Web Portal](https://jinimediainc-crypto.github.io/probill-website/)** • **[Privacy Policy](https://jinimediainc-crypto.github.io/probill-website/privacy-policy.html)** • **[Terms of Use](https://jinimediainc-crypto.github.io/probill-website/terms-of-use.html)** • **[Data Safety](https://jinimediainc-crypto.github.io/probill-website/data-safety.html)** • **[app-ads.txt](https://jinimediainc-crypto.github.io/probill-website/app-ads.txt)**

</div>

---

## 🏛️ System Architecture Topology

```mermaid
flowchart TB
    subgraph ClientLayer["📱 Client Layer (Android / iOS / Web)"]
        UI["🎨 Responsive Adaptive UI\n(Cupertino + Material 3)"]
        State["⚡ Provider State Management\n(DocumentProvider, BusinessProvider)"]
        Engine["📐 Deterministic Calculation Engine\n(US Tax • UK VAT/CIS • EU MwSt • Indian GST)"]
    end

    subgraph DataLayer["🔒 100% Local Sovereign Data Layer"]
        DB[("🗄️ Local SQLite Database\n(On This Device)")]
        Prefs["⚙️ SharedPreferences\n(Currency, Theme, Trade SOP)"]
    end

    subgraph BYOCLayer["☁️ User-Owned Backup"]
        GDrive["📤 Backup File\n(Share to Any App or Folder)"]
        ICloud["☁️ Your Supabase Project\n(Optional, Pro)"]
    end

    subgraph HardwareLayer["🖨️ Hardware & Export Peripherals"]
        Thermal["🧾 Receipt Layouts\n(58mm / 80mm Cash Receipts)"]
        PDF["📄 Vector PDF Engine\n(10 Switchable Designer Templates)"]
        WhatsApp["💬 WhatsApp Fast Dispatch\n(wa.me Payment Reminders)"]
    end

    UI --> State
    State --> Engine
    State --> DB
    State --> Prefs
    DB -.->|Manual Export| GDrive
    DB -.->|HTTPS Sync| ICloud
    State --> Thermal
    State --> PDF
    State --> WhatsApp
```

---

## 🌟 Core Feature Matrix

| Feature | Free Forever Starter | Pro Tier Unlimited | Technical Implementation |
| :--- | :---: | :---: | :--- |
| **Document Creation** | **Unlimited** (from 1.1.0) | **Unlimited ⚡** | SQLite Transaction Engine |
| **Trade Catalogues** | 34+ Trade SOP Presets | **34+ Trade SOP Presets** | Instant JSON Seed Loader |
| **Privacy & Storage** | 100% Local SQLite | 100% Local SQLite | SHA-256 Checksum, Optional Password |
| **Ad Experience** | Non-intrusive AdMob | **100% Ad-Free** | Dynamic Tree-shaken AdService |
| **PDF Branding** | Small "Created with ProBill" line | **Clean Custom Branding** | High-Res PDF Spooler |
| **Backup** | Manual Export | Manual Export + Your Own Supabase Sync | Share Sheet / HTTPS |
| **Hardware Printing** | 58mm / 80mm Receipts | 58mm / 80mm Receipts | Android Print System |

---

## 🗺️ Visual Cloud Sync Workflow (Zero Developer Server)

```mermaid
sequenceDiagram
    autonumber
    actor Contractor as 👷 Contractor
    participant App as 📱 ProBill App
    participant SQLite as 🗄️ Local SQLite DB
    participant Cloud as ☁️ User's Supabase Project

    Contractor->>App: Creates Estimate / Collects Cash
    App->>SQLite: Writes Record (Zero Cloud Latency)
    SQLite-->>App: Confirmed (Local Storage)
    
    rect rgb(20, 35, 60)
    Note over App,Cloud: Optional Pro Sync
    App->>SQLite: Read Changed Records
    App->>Cloud: Upload over HTTPS
    Cloud-->>App: 200 OK
    end
    
    App-->>Contractor: ✅ Saved
```

---

## 📁 Repository Directory Structure

```
probill-website/
├── 📄 index.html              # Modern, high-conversion App Landing Page
├── 🔒 privacy-policy.html     # GDPR & Apple 5.1.1 compliant Privacy Policy
├── 📜 terms-of-use.html       # StoreKit & Google Play In-App Purchase Terms
├── 🛡️ data-safety.html        # Google Play Data Safety Nutrition Label
├── 🏷️ app-ads.txt             # Google AdMob Authorized Digital Seller line
├── ⚙️ .nojekyll               # GitHub Pages raw static routing bypass
├── 📘 ASO_GOOGLE_PLAY.md      # Google Play Store ASO Master Guide
└── 🖼️ assets/
    ├── app_icon_named_v1.png  # Primary App Icon (512x512 PNG)
    ├── app_icon_named_v2.jpg  # Dark Obsidian Icon Concept
    ├── feature_graphic.jpg    # Google Play Store Banner (1024x500)
    ├── screenshot_1.jpg       # 30-Second Estimates Mockup
    ├── screenshot_2.jpg       # Thermal POS & PDF Mockup
    ├── screenshot_3.jpg       # 100% Offline Mockup
    ├── screenshot_4.jpg       # 34+ Trade Catalogues Mockup
    └── screenshot_5.jpg       # Client Ledgers & WhatsApp Mockup
```

---

## 🚀 Instant GitHub Pages Deployment Flow

```mermaid
graph LR
    A["💻 Local Repo\n(probill-website)"] -->|git push origin main| B["🐙 GitHub\n(main branch)"]
    B -->|GitHub Actions\npages-build-deployment| C["🌐 Global Edge CDN\n(GitHub Pages)"]
    C --> D["📱 Live Verified URLs\n(Landing, Policies, app-ads.txt)"]
```

> [!TIP]
> **AdMob `app-ads.txt` Verification**: Google AdMob crawlers scan `https://jinimediainc-crypto.github.io/probill-website/app-ads.txt` every 24 hours. Once your app is linked in AdMob, crawler status will display **Verified (Green)** automatically.

---

<div align="center">
  <sub>Built with precision by <strong>Jini Media Inc.</strong> • Contact: <a href="mailto:jinimedia.inc@gmail.com">jinimedia.inc@gmail.com</a></sub>
</div>
