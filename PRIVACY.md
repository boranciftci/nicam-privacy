# Privacy Policy for NiCam

**Effective Date:** May 23, 2026
**Last Updated:** May 23, 2026

This Privacy Policy describes how the NiCam mobile application ("NiCam," "the App," "we," "us," or "our") handles information when you use the App. NiCam is an independent iOS application that simulates the look and feel of vintage film photography.

By downloading, installing, or using NiCam, you agree to the practices described in this Privacy Policy. If you do not agree, please uninstall the App and discontinue use.

---

## 1. Who We Are (Data Controller)

NiCam is developed and operated by an independent individual developer:

- **Developer:** Boran (individual developer)
- **App Name:** NiCam
- **Platform:** iOS (Apple App Store)
- **Contact email:** boranjobs@gmail.com

For any privacy-related questions, data subject requests, or complaints, you may contact us at **boranjobs@gmail.com**. We aim to respond within 30 days.

---

## 2. Summary (TL;DR)

We have designed NiCam to be **privacy-first**:

- ✅ **We do NOT collect, store, sell, or share your personal information.**
- ✅ **We do NOT use analytics, advertising, tracking, or attribution SDKs.**
- ✅ **Your photos and videos stay on your device.** They are never uploaded to our servers because **we do not operate any servers that receive your photos.**
- ✅ **We do NOT track you across other apps or websites.**
- ✅ **We do NOT know who you are.** NiCam does not require an account, login, email, name, or any sign-up.
- 🔒 The **only** third-party service we use is **RevenueCat**, exclusively to process and validate in-app subscription purchases on our behalf. This is described in detail in Section 5.

If you never make an in-app purchase, **no data leaves your device** as a result of using NiCam.

---

## 3. Information We Do NOT Collect

To remove ambiguity, the following categories of information are **never** collected by NiCam:

- Your name, email address, phone number, or mailing address
- Your date of birth, gender, or demographic information
- Your precise or approximate geographic location (NiCam does not request the Location permission)
- Your contacts, calendar, reminders, microphone audio, motion data, or health data
- Your browsing history or activity in other apps
- The contents of your photo library beyond what you explicitly choose to interact with
- Cookies, advertising identifiers (IDFA), or tracking pixels
- Crash logs sent to third parties (we rely only on Apple's standard, opt-in crash reporting that you control in iOS Settings → Privacy & Security → Analytics & Improvements)

NiCam does **not** display the App Tracking Transparency (ATT) prompt because we do **not** perform any tracking that would require it under Apple's policies.

---

## 4. Information Processed Locally on Your Device

NiCam processes the following information **only on your device**. None of it is transmitted to us or to any third party (subject to the RevenueCat exception described in Section 5, which does not involve any of the items below).

### 4.1 Camera Feed
When you grant camera permission, NiCam accesses your device's camera to provide a live viewfinder and to capture photos. The live camera feed is processed in real time on-device using Apple's AVFoundation, Core Image, and Metal frameworks to apply film-style filters. **The camera feed is never recorded, transmitted, or stored except as a still photo you explicitly capture.**

### 4.2 Photos You Capture in NiCam
Photos you take inside NiCam are processed on-device (filter, grain, vignette, optional date stamp, optional signature) and saved to your device storage and/or your iOS Photo Library if you grant the "Add to Photos" permission. These photos remain on your device. We do not have any servers that receive them and we do not upload them.

### 4.3 Photos You Import from Your Photo Library
If you choose to import existing photos from your Photo Library into a NiCam roll, those photos are read from your library and processed on-device using the same filtering pipeline. We access only the specific photos you select via Apple's system picker. **We do not scan or index your photo library.**

### 4.4 App Preferences
NiCam stores your in-app preferences locally on your device using Apple's `UserDefaults`. Examples include:
- Selected film stock / look
- Whether the date stamp is enabled
- Whether the signature stamp is enabled
- Capture quality setting
- Onboarding / paywall / rating-prompt completion flags
- Counts used to decide whether to surface the in-app rating prompt

This data never leaves your device. Deleting the App removes it.

### 4.5 Your Film Rolls and Photo Metadata
Film rolls and the metadata associated with your captured frames (e.g., film stock used, timestamp, order in the roll) are stored locally on your device.

---

## 5. The One Third Party: RevenueCat (Subscription Processing)

To offer optional premium ("Pro") features via subscription, NiCam integrates the **RevenueCat** SDK (provided by RevenueCat, Inc., a US-based company). RevenueCat is used **only** to:

1. Communicate with Apple's StoreKit framework on our behalf;
2. Validate your purchase receipts with the Apple App Store;
3. Tell the App whether you currently have an active "NiCam Premium" entitlement;
4. Allow you to restore previous purchases on the same Apple ID.

### 5.1 What RevenueCat Receives

When you interact with the paywall or make a purchase, RevenueCat may automatically receive:

- A randomly generated, **anonymous user identifier** (RevenueCat App User ID) — this is **not** linked to your name, email, or Apple ID
- The opaque purchase receipt issued by Apple for your transaction
- The product identifier of the subscription you purchased (e.g., weekly / yearly Pro)
- The subscription's status (active, expired, in grace period, etc.)
- Standard device and platform metadata required for receipt validation (e.g., iOS version, device model, country/region as reported by Apple, App version, locale)
- Approximate IP-derived country (used by RevenueCat for fraud prevention and analytics on their side)

### 5.2 What RevenueCat Does NOT Receive From Us

- Your photos, camera feed, or photo library content
- Your name, email, phone, contacts, or any account credentials
- Your precise location
- Anything you do inside the App that is unrelated to purchases

### 5.3 Apple App Store
Apple itself processes the actual payment. Apple's handling of your payment information is governed by Apple's own privacy policy. We never see your full payment card details — these are handled entirely by Apple.

### 5.4 More Information
- **RevenueCat's privacy policy:** https://www.revenuecat.com/privacy
- **Apple's privacy policy:** https://www.apple.com/legal/privacy/

---

## 6. Permissions NiCam Requests

NiCam will request the following iOS permissions. You can revoke any of them at any time in **iOS Settings → Privacy & Security**, or in **Settings → NiCam**.

| Permission | Why we ask | What happens if you deny |
|---|---|---|
| **Camera** (`NSCameraUsageDescription`) | To show the live viewfinder and capture photos with film effects | The camera-based shooting modes are unavailable. You can still browse imported photos. |
| **Add to Photo Library** (`NSPhotoLibraryAddUsageDescription`) | To save the photos you take or process in NiCam to your iOS Photos app | Photos may only remain inside NiCam and not appear in your system Photos library. |

NiCam does **not** request: Location, Microphone, Contacts, Calendar, Reminders, Motion & Fitness, Health, Bluetooth, Local Network, or Tracking.

---

## 7. Children's Privacy

NiCam is **not directed to children under the age of 13** (or the equivalent minimum age in your jurisdiction, e.g., 16 in parts of the EU). We do not knowingly collect personal information from children. Because NiCam does not collect personal information from anyone, there is no targeted data collection from minors.

If you believe a child has provided personal information to us in a way we did not anticipate, please contact us at **boranjobs@gmail.com** and we will take appropriate action.

---

## 8. Your Rights

Because NiCam does not collect personal information directly, in most cases there is no personal data held by us to access, correct, or delete. However, depending on your jurisdiction, you may have certain legal rights as described below. To exercise any of these rights, email **boranjobs@gmail.com**.

### 8.1 For Users in Türkiye (KVKK — Kişisel Verilerin Korunması Kanunu, Law No. 6698)

Under KVKK, you have the right to:
- Learn whether your personal data is being processed;
- Request information about how your data is processed and for what purpose;
- Learn the third parties to whom your data is transferred (in our case: RevenueCat and Apple, as described above);
- Request correction of inaccurate or incomplete data;
- Request deletion or destruction of your data;
- Object to the processing of your data via automated systems;
- Request compensation for damages arising from unlawful processing.

You may also lodge a complaint with the Turkish Personal Data Protection Authority (KVKK Kurumu) at https://www.kvkk.gov.tr.

### 8.2 For Users in the European Economic Area, the United Kingdom, and Switzerland (GDPR / UK GDPR)

You have the right to:
- **Access** the personal data we hold about you;
- **Rectify** inaccurate personal data;
- **Erase** your personal data ("right to be forgotten");
- **Restrict** or **object to** processing;
- **Data portability** — receive your data in a structured, machine-readable format;
- **Withdraw consent** at any time, where processing is based on consent;
- **Lodge a complaint** with your local supervisory authority.

**Legal bases for processing** (under GDPR Article 6) for the limited data described in Section 5:
- **Contractual necessity (Art. 6(1)(b))** — to deliver the subscription/Pro features you purchased;
- **Legitimate interests (Art. 6(1)(f))** — to validate purchases, prevent fraud, and keep the App secure.

We do **not** transfer your personal data internationally beyond what RevenueCat and Apple necessarily do as part of providing their services. RevenueCat is based in the United States; Apple operates globally. Where international transfers occur, they rely on the data importers' own safeguards (e.g., Standard Contractual Clauses, where applicable).

### 8.3 For Users in California (CCPA / CPRA)

You have the right to:
- Know what personal information is collected, used, shared, or sold;
- Delete personal information held about you;
- Opt out of the sale or sharing of personal information;
- Non-discrimination for exercising your rights;
- Correct inaccurate personal information.

**We do not "sell" or "share" personal information** as those terms are defined under the CCPA/CPRA. We have not done so in the preceding 12 months.

### 8.4 Other Jurisdictions

If you reside in another jurisdiction with applicable data-protection law (e.g., LGPD in Brazil, PIPEDA in Canada, POPIA in South Africa, the Australian Privacy Act), you may have similar rights. Please contact us at **boranjobs@gmail.com** and we will address your request consistent with applicable law.

---

## 9. Data Retention

- **On-device data** (your photos, rolls, preferences) is retained on your device until you delete it, delete a roll, or uninstall the App. We have no ability to access or delete it remotely.
- **Subscription / receipt data** held by RevenueCat is retained according to RevenueCat's own retention practices and applicable tax/accounting laws. See https://www.revenuecat.com/privacy.
- We ourselves do not maintain a separate user database.

---

## 10. Security

Because NiCam does not collect personal data on our own servers, the typical risks associated with server breaches do not apply. Your photos and preferences are protected by:
- iOS sandboxing (each app is isolated from other apps' data);
- iOS device encryption (your photos are encrypted at rest when your device is locked, per Apple's platform security);
- Apple's StoreKit and RevenueCat's TLS-encrypted purchase-validation pipeline.

No method of electronic storage is 100% secure. While we use commercially reasonable means consistent with the architecture above, we cannot guarantee absolute security.

---

## 11. Links to Third-Party Services

NiCam may contain links to external resources, including:
- Apple's App Store (for subscription management, restoring purchases, rating the App);
- This privacy policy hosted on GitHub;
- Any "Contact Us" link that opens your email client.

We are not responsible for the privacy practices of those external services. Please review their privacy policies independently.

---

## 12. Do Not Track

Some browsers transmit "Do Not Track" signals. Because NiCam is a mobile app and does not perform cross-site tracking, DNT signals do not apply. NiCam does not track you, regardless of any signal.

---

## 13. Changes to This Privacy Policy

We may update this Privacy Policy from time to time, for example to reflect new App features, new legal requirements, or changes in our third-party providers. When we do:

- The **"Last Updated"** date at the top of this document will change;
- The updated policy will be available at the same URL where you found this one (the GitHub repository);
- Material changes will be highlighted in the App or in our public release notes.

Continued use of NiCam after an update constitutes acceptance of the revised policy. If you do not agree with a change, please discontinue use of the App.

---

## 14. Governing Law

This Privacy Policy is provided by an independent developer based in the Republic of Türkiye. To the extent permitted by applicable mandatory consumer-protection or data-protection law of your country of residence, this policy is governed by the laws of the Republic of Türkiye, without regard to its conflict-of-laws provisions. Nothing in this section limits your statutory rights as a consumer in your country of residence.

---

## 15. Contact

For any questions, requests, complaints, or to exercise any of the rights described above:

**Email:** boranjobs@gmail.com
**Subject line tip:** Please include "NiCam Privacy" so we can route your request quickly.

We aim to acknowledge requests within 7 days and to respond substantively within 30 days, as required by most applicable laws.

---

*This document is published publicly at the NiCam GitHub repository so that any user, regulator, or App Store reviewer can verify our practices at any time.*
