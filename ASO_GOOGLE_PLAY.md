<div align="center">

# 📊 Google Play Store ASO & Release Master Manual
### *Optimization Strategy, Keystore Signatures & Release Runbook for `com.jinimedia.probill_invoice_estimate`*

</div>

---

## 🎯 App Store Funnel Conversion Architecture

```mermaid
graph TD
    A["🔍 Organic Search / AdMob Campaign\n('Invoice Maker', 'Estimate Builder', 'Proof of Work')"] --> B["🖼️ Store Impression\n(App Icon V1 + Feature Graphic Banner)"]
    B --> C["📄 Product Details Page View\n(Short Description + 5 Marketing Mockup Screenshots)"]
    C --> D["📲 High-Intent Installation\n(Under 30MB fast download, zero login barrier)"]
    D --> E["⚡ Instant 30-Second First Invoice\n(100% Offline SQLite, Pre-filled Trade SOP)"]
    E --> F["⭐️ 5-Star Store Review & Pro Upgrade\n(In-App Review Prompt + WhatsApp Sharing)"]
```

---

## 📋 Google Play Store Listing Copy Specifications

```mermaid
pie title Listing Copy Character Utilization
    "App Title Used (29)" : 29
    "App Title Remaining (1)" : 1
    "Short Description Used (76)" : 76
    "Short Description Remaining (4)" : 4
```

| Console Input Field | Production Metadata | Character Count / Limit | Compliance Status |
| :--- | :--- | :---: | :---: |
| **App Title** | `ProBill: Estimates & Invoices` | **29 / 30** | ✅ 100% Compliant |
| **Short Description** | `Free invoices and estimates with before/after photos and customer signature.` | **76 / 80** | ✅ Within limit |
| **Package Name** | `com.jinimedia.probill_invoice_estimate` | Reverse Domain | ✅ Certified |
| **Category** | Business / Productivity / Finance | Store Standard | ✅ Verified |
| **Developer Email** | `jinimedia.inc@gmail.com` | Official Support | ✅ Active |
| **Privacy Policy URL** | `https://jinimediainc-crypto.github.io/probill-website/privacy-policy.html` | HTTPS Static | ✅ Live |
| **Terms of Use URL** | `https://jinimediainc-crypto.github.io/probill-website/terms-of-use.html` | HTTPS Static | ✅ Live |
| **Data Safety URL** | `https://jinimediainc-crypto.github.io/probill-website/data-safety.html` | HTTPS Static | ✅ Live |
| **app-ads.txt URL** | `https://jinimediainc-crypto.github.io/probill-website/app-ads.txt` | Direct Seller | ✅ Certified |

---

## 🔑 Production Keystore & Certificate Verification

```mermaid
flowchart LR
    A["🔐 upload-keystore.jks\n(RSA 2048-bit / 10,000 Days)"] --> B["⚙️ key.properties\n(Alias: probill_upload_key)"]
    B --> C["📦 Gradle bundleRelease\n(build.gradle.kts)"]
    C --> D["🛡️ validateSigningRelease\n(Verified Certificate)"]
    D --> E["✅ app-release.aab\n(Ready for Google Play Console)"]
```

### 🔐 Keystore Parameter Reference:
- **Keystore File**: `android/app/upload-keystore.jks`
- **Key Alias**: `probill_upload_key`
- **Store & Key Password**: kept only in the local `key.properties` file. Never write it in this repository.
- **Certificate Identity**: `CN=Jini Media Inc, OU=Mobile, O=Jini Media Inc, L=Surat, ST=Gujarat, C=IN`
- **Protection**: Secured via `.gitignore` (`key.properties`, `*.jks`, `*.keystore`)

---

## 📈 Monetization Policy (from version 1.1.0)

```mermaid
stateDiagram-v2
    [*] --> FreeTier: App Launch
    
    state FreeTier {
        [*] --> UnlimitedInvoices: Create, share and print free
        UnlimitedInvoices --> AdAfterTask: Bill saved or shared
        AdAfterTask --> UnlimitedInvoices: At most one ad per 90 seconds
        UnlimitedInvoices --> OptionalVideo: User wants an extra
        OptionalVideo --> UnlimitedInvoices: Extra unlocked
    }

    state ProTier {
        [*] --> UnlimitedMode: Auto-Renewing Sub / Lifetime
        UnlimitedMode --> ZeroAds: Complete Ad Suppression
        UnlimitedMode --> CustomBrand: ProBill Line Removed
        UnlimitedMode --> OwnCloud: Sync to Your Own Supabase Project
    }

    FreeTier --> ProTier: Subscribes to Pro ($9.99/mo or $79.99/yr)
```

---

## 🚀 5-Step Google Play Console Upload Runbook

```mermaid
graph TD
    Step1["1️⃣ Open Google Play Console\n(Select 'ProBill: Estimates & Invoices')"] --> Step2["2️⃣ Navigate to Production / Closed Testing\n(Create New Release)"]
    Step2 --> Step3["3️⃣ Upload 'app-release.aab'\n(build/app/outputs/bundle/release/app-release.aab)"]
    Step3 --> Step4["4️⃣ Paste Store Listing Copy & Upload Graphics\n(App Icon, Feature Graphic, 5 Mockups)"]
    Step4 --> Step5["5️⃣ Submit for Review & Roll Out!\n(Internal testers get instant access)"]
```

---

<div align="center">
  <sub>Documented for <strong>Jini Media Inc.</strong> • ProBill Release Engineering</sub>
</div>
