# Privacy Policy for Smart File Manager

**Effective Date:** November 14, 2026  
**Last Updated:** November 29, 2026

Thank you for choosing to use Smart File Manager ("we", "us", or "our"). We are committed to protecting your personal information and your right to privacy. This Privacy Policy explains what information our application collects, how we use it, and what rights you have in relation to it.

By using Smart File Manager, you agree to the practices described in this Privacy Policy.

---

## 1. Information We Collect and Access

Smart File Manager is a local storage utility designed to help you organize, browse, clean, and manage the files on your Android device. All core file operations are performed **strictly locally on your device**. We do not upload, sync, or transmit your personal files, photos, videos, or documents to our servers or any third-party cloud services.

To provide these features, our application requests specific device permissions:

### A. All Files Access (`MANAGE_EXTERNAL_STORAGE`, `READ/WRITE_EXTERNAL_STORAGE`)
To function as a complete file manager on Android 11+ and legacy versions, the app requires broad storage management permissions.
* **Why we need it:** This permission allows the app to scan, categorize (Images, Videos, Audio, Documents, Archives, APKs), move, copy, rename, delete, compress/extract ZIP archives, and clean junk files across internal storage, SD cards, and connected USB OTG drives.
* **How it is used:** All file indexing and management occurs **100% offline and locally**. Your files never leave your device.

### B. Installed Applications & APK Management (`QUERY_ALL_PACKAGES`, `REQUEST_INSTALL_PACKAGES`, `REQUEST_DELETE_PACKAGES`)
The app features an "App Manager" and "APK Manager" that allow you to view installed applications, inspect storage consumption, back up APKs, install local APK files, and prompt for uninstallation.
* **Why we need it:** We query your device's package manager to display installed applications, analyze their storage footprint, and facilitate local APK extraction, while install and delete permissions allow you to launch Android's system package installer or uninstaller for selected apps.
* **How it is used:** App list and APK data are processed entirely on-device and are never tracked, recorded, or shared with external servers.

### C. Secure Vault (Android Keystore Local Encryption)
The app includes a "Secure Vault" feature to protect sensitive files behind a PIN.
* **How it works:** Files moved to the Secure Vault are encrypted locally using AES-GCM encryption managed by Android Keystore (hardware-backed where supported by your device).
* **Zero-Knowledge Architecture:** We do not possess your PIN, nor do we have access to your encrypted files or a master recovery backdoor.
* **Data Loss Warning:** Because encryption is strictly local and secure, **if you forget your PIN, your encrypted files cannot be recovered by us or anyone else**. Uninstalling the app, resetting the Vault, or clearing app storage data permanently deletes the local decryption keys, resulting in the permanent loss of vaulted files.

### D. Local Network & PC Sync (Local Wi-Fi File Sharing)
The app provides a "Connect to PC" feature that enables you to browse and transfer files between your phone and computer over your local Wi-Fi network.
* **Permissions used:** `INTERNET`, `ACCESS_WIFI_STATE`, `ACCESS_NETWORK_STATE`.
* **How it works:** The app runs temporary, PIN-protected local HTTP and FTP servers exclusively on your private local area network (LAN). All file transfers occur directly peer-to-peer between your mobile device and your computer. **No files or data are ever routed through, intercepted by, or stored on external cloud servers.**

### E. Phone-to-Phone (P2P) File Sharing & Location Permission Clarification
The app supports direct, high-speed device-to-device file transfer using Wi-Fi Direct technology.
* **Permissions used:** `NEARBY_WIFI_DEVICES` (Android 13+), `CHANGE_WIFI_STATE`, and `ACCESS_FINE_LOCATION` (Android 12 and below, API ≤ 32).
* **Important Location Clarification:** **Smart File Manager DOES NOT track, collect, record, or share your GPS or geographical location.** Under older Android operating system architecture (Android 12 and below), the Android OS technically bundled Wi-Fi Direct peer discovery and local Wi-Fi SSID scanning under the location permission group. On Android 13+, the app explicitly uses `NEARBY_WIFI_DEVICES` with the `neverForLocation` flag. The permission is used solely to discover nearby devices for direct file transfer.

### F. Storage Cleaner & Trash Bin
The app provides junk file cleaning, duplicate detection, and a local Recycle Bin with customizable retention auto-cleanup.
* **How it works:** Storage analysis identifies temporary cache files, empty folders, and duplicate files by calculating local file checksums and directory attributes. All scanning and deletion operations are executed strictly on-device.

---

## 2. Third-Party Services, Analytics, and Advertising

While we do not collect personal data directly, the app integrates industry-standard third-party SDKs to provide crash reporting, diagnostic telemetry, in-app purchases, and advertising.

### A. Google Mobile Ads (AdMob) & Advertising ID
We use **Google AdMob** to display advertisements (banner ads, full-screen interstitial ads, and rewarded video ads) within the free tier of the application.
* **What is collected:** Google AdMob may collect and process device identifiers (including the Android Advertising ID / GAID), coarse IP-derived location, device signals, and ad interaction metrics to serve, measure, and prevent fraud in advertising.
* **User Control:** You can reset your Advertising ID or disable personalized advertising at any time through your Android device settings (**Settings > Google > Ads**).

### B. Consent Management (GDPR, UK GDPR & CCPA Compliance)
We implement Google's **User Messaging Platform (UMP) SDK** to comply with regional privacy regulations (including the European General Data Protection Regulation and the California Consumer Privacy Act).
* **Consent Choices:** Users in applicable regions (such as the EEA and UK) are presented with a consent dialog allowing them to accept or reject personalized advertising and data processing.
* **Updating Your Preferences:** You can review or update your advertising privacy consent choices at any time directly within the app by going to **Settings > Ad Privacy & Consent**.

### C. In-App Purchases (Google Play Billing)
The app offers an optional one-time purchase ("Smart File Manager Pro") to permanently remove all advertisements and unlock instant Turbo Clean features.
* **Payment Processing:** All purchases and financial transactions are handled **exclusively by Google LLC via Google Play In-App Billing**.
* **Financial Data Security:** We do **not** collect, view, process, or store credit card numbers, bank account details, or payment credentials. Our app receives only an anonymous purchase verification token from Google Play to confirm your Pro status, which is saved locally on your device in secure local preferences.

### D. Analytics & Performance (Google Analytics for Firebase)
We use **Firebase Analytics** to understand aggregated user engagement trends (such as feature popularity and ad/Pro conversion metrics).
* **What is collected:** Basic app usage and interaction events (such as ad displays, Pro upgrade interactions, and in-app promotional link clicks), along with automatically collected app lifecycle events, device/OS information, and Firebase/advertising identifiers. This data is aggregated and does not contain your personal files or file contents.

### E. Crash Reporting (Firebase Crashlytics)
To maintain app stability and fix technical bugs, we use **Firebase Crashlytics**.
* **What is collected:** When an unexpected crash occurs, Crashlytics automatically collects technical diagnostics, including stack traces, device model, operating system version, and system state at the time of the crash. This data is strictly diagnostic and contains no personal file data.

### F. Configuration Management (Firebase Remote Config)
We use **Firebase Remote Config** to retrieve non-personal operational configurations, such as feature flags, operational kill-switches, and minimum supported app version checks.

**Third-Party Privacy Policies:**
* [Google Privacy Policy](https://policies.google.com/privacy)
* [Google AdMob Privacy & Terms](https://support.google.com/admob/answer/6128543)
* [Firebase Privacy and Security](https://firebase.google.com/support/privacy)

---

## 3. Data Sharing and Disclosure

We **do not sell, rent, trade, or monetize** your personal information or personal files under any circumstances.

We only disclose technical data to third parties under the following conditions:
* **Service Providers:** To Google Play Services, Firebase, and AdMob for the technical purposes described above (crash diagnostics, billing verification, and advertising), subject to their respective privacy standards.
* **Legal Requirements:** If required by mandatory legal processes, court orders, or applicable law, to the minimal extent strictly necessary.

Because Smart File Manager is designed as a local-first utility, your documents, images, videos, audio, and personal files remain entirely on your device and under your direct physical custody.

---

## 4. Data Security

We implement industry-standard security safeguards to protect your data:
* **Local Processing:** All file operations, hashing, and archive extractions run in local app processes.
* **Cryptographic Standards:** Secure Vault uses AES-GCM encryption managed by Android Keystore.
* **Network Isolation:** The PC Sync web server is bound solely to local Wi-Fi sockets and does not expose ports to the public internet.

However, please be aware that no physical device or electronic storage system is completely invulnerable to loss, theft, hardware failure, or operating system compromise.

---

## 5. Data Retention and Deletion

* **Local Files:** Your files remain on your device for as long as you choose to keep them. You can delete individual files, empty the Trash bin, or uninstall the app at any time to remove all locally stored app data.
* **Vault Data:** Vault files and local cryptographic keys are completely erased if you delete them within the Vault, reset the Vault, or clear app data in system settings.
* **Diagnostic Data:** Crash and analytics logs collected by Firebase are retained according to Google's standard data retention schedules (typically 14 months) and are automatically deleted thereafter.

---

## 6. User Rights (GDPR & CCPA/CPRA)

Depending on your country or state of residence, you may possess specific legal rights regarding your data:
* **Right to Access & Portability:** All your files and data are stored locally on your device, giving you immediate access and full portability at all times.
* **Right to Deletion:** You can delete any files or app data directly through the app interface or your device's application manager.
* **Right to Opt-Out of Tracking/Targeting:** You can opt out of personalized ads via your device settings or via the in-app "Ad Privacy & Consent" menu (under Settings).
* **Right to Non-Discrimination:** We do not discriminate against users for exercising any of their privacy rights.

---

## 7. Children's Privacy

Smart File Manager is a general utility application and is not directed to children under the age of 13 (or under 16 in the European Economic Area). We do not knowingly collect personal information from children. Because our application does not require user accounts, email addresses, or personal registration, no personal data from minors is gathered.

---

## 8. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect operational, legal, or regulatory updates, or changes in application features. When updates are published, the "Last Updated" date at the top of this policy will be revised. We encourage you to review this policy periodically.

---

## 9. Contact Us

If you have any questions, concerns, or inquiries regarding this Privacy Policy or our data practices, please contact us at:

* **Email:** [pahan.ranjit.0201@gmail.com](mailto:pahan.ranjit.0201@gmail.com)  
* **Developer:** Smart File Manager Team  
* **Privacy Policy URL:** [https://ranjit-git.github.io/file-manager-privacy-policy/](https://ranjit-git.github.io/file-manager-privacy-policy/)
