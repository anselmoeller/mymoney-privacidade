# Privacy policy — Paz Financeira 2.5.0

Revised December 10, 2026

## Local synchronization

Optional Pro synchronization connects authorized Android (10 or later) and Windows devices on the same private network. Windows is the host. Pairing and communication process credentials, pairing and database identifiers, local IP and port, certificate fingerprint, hashes, exchange state and conflict information; TLS 1.3 transport verifies the paired certificate. Compatible financial records, notes, tasks and recordings can be transferred subject to negotiated capabilities, permissions, available files and size limits. Automatic sync depends on app state and availability. No developer sync server is used. Revoking a pairing prevents future exchanges but does not erase received copies. PIN and Pro license are not synchronized. Keep an independent backup.

## Family planning and imports

Pro tools process entered data locally for purchase planning, forecasts, budget checkups, subscriptions, quick entry, family budgeting and debt payoff. Statement import reads user-selected compatible OFX, QFX, CSV and XLSX files, which may contain dates, amounts, descriptions and transaction identifiers; review precedes saving and no bank login is required. Family budgeting stores names or nicknames, income, contributions, expenses and goals, and can share an encrypted read-only summary with a separate key. This is not an online family account. Review the content and share the key separately; recipients can retain copies and shared files cannot be revoked remotely. Estimates do not guarantee results.

## Windows: data and licenses

On Windows, structured databases use AES-256-GCM with keys protected by Windows secure storage (Electron safeStorage/DPAPI); the optional access PIN has 8–16 digits. Audio is not automatically protected in the same way. Windows Hello is not advertised as available. Recording, compatible local transcription and OCR depend on permissions and resources; temporary WAV files may remain after failures. Windows voice typing (Win+H) may use online services according to system settings. Windows backup creation and restoration require Pro; its portable backup uses a separate 8–16-digit PIN and AES-256-GCM/scrypt. Automatic backup requires the running app and accessible vault. PDF, TXT and other exports may contain personal data and are not automatically protected. Reminders may appear on the lock screen. Microsoft handles Windows payments and licenses and may process account, transaction, license, device and connection data under its own policy. Android and Windows purchases are independent. Windows does not use AdMob, Firebase announcements or developer remote telemetry. Optional exchange-rate queries send currency codes, not balances. Data remains until deleted; remove exports separately. The developer cannot remotely delete or restore local databases.

## Optional diagnostics and announcements

In the official Android edition, Analytics, Crashlytics, Performance Monitoring and FCM announcements are optional, independent and disabled by default. Local diagnostics do not transmit their records. Authorized services may process usage events, technical identifiers, device and connection data, crashes, metrics and language topics as appropriate. Financial amounts, PINs, notes, images and audio are not intentionally added. Revocation does not erase data already received by providers; technical SDK components may continue operating. AdMob advertising and purchase verification are addressed below.

## 1. App and purpose


This policy applies to Financial Peace (previously known as MyMoney, MeuDinheiro and MiDinero), developed by Anselmo Eller, Android package com.anspro.mymoney.app, version 2.5.0. The app helps users organize personal expenses, income, notes, voice recordings, tasks, journals, and savings plans. It is not a bank, brokerage, or bank payment service.


Core personal records are stored locally. No online developer account is required to create or store them.



## 2. Information you enter


Depending on the features you use, Financial Peace stores financial amounts and dates, payment status, income sources, tasks and reminders, note text, journal entries, savings goals, audio recordings, text recognized from photos, and language, region, currency, appearance, and access preferences.


The optional sign-in PIN must be 8 to 16 digits. A registered PIN is also required for protected backup operations and entry to the audio management screen. Please do not store banking passwords or complete card numbers in notes.



## 3. Local storage and security


Structured profile records, including financial entries, income, text notes, and tasks, are encrypted at rest using AES-256-GCM. Encryption keys are kept in operating-system-protected secure storage. Some interface preferences use different storage protections.


Recorded audio files are held in the app-private area but are not automatically encrypted in the same way as structured databases. PIN and recovery code protection and biometric authentication rely on device security mechanisms. Financial Peace does not collect or store fingerprint templates.


No security control eliminates all risk, particularly on modified or unprotected devices.


The Local diagnostics and usage panel in Settings keeps approximate counts of launches, visits by feature and local operations, together with a limited list of technical error codes on this device. Counters are saved in local preferences; error codes are saved in operating-system-protected secure storage. No PINs, financial amounts, note content, profile identifiers, error messages or stack traces are logged. These records are not sent to the developer or analytics services and can be erased separately from the panel. These counts do not measure Google Play installations.



## 4. Voice, transcription, camera, and OCR


With microphone permission, you can record voice notes locally. Transcribing a previously recorded audio file, when supported, explicitly requires on-device recognition and does not permit network-based audio processing. The action appears only when the system reports a compatible installed local language model; audio format support may still vary. Live dictation is separate and may use operating-system or third-party speech services that process speech over a network depending on device configuration. Availability varies by Android/iOS version, language, and device.


When you take or select a photo to scan text, OCR runs on your device. The app does not attach the original image to the saved note, and attempts to remove its temporary image files; the OS or other apps may retain their own copies. Only text you decide to save becomes a note.


You can select and delete multiple text or audio notes. Deleting local records does not delete copies you previously shared or exported.



## 5. Backups and exports

On Android, creating manual or automatic backups requires Pro. Free users can restore an existing backup once per installation; unsuccessful attempts do not consume this allowance. Portable v4 backups use AES-256-GCM and scrypt; a random key is protected by the PIN and recovery code in effect at creation. New automatic copies use these credentials and the selected local folder; legacy files require their original credentials. Changing the PIN does not rewrite earlier files. Automatic backups are attempted while the app is open or resumes, not guaranteed while closed. .mymoney files exclude audio; .myaudio and .myaudiopack are separate exports protected by the relevant credential. Restore data before importing audio. PDF, TXT and directly shared audio are not automatically PIN-protected. You control storage and deletion. Android system backup remains disabled. Backups do not transfer Pro licenses. The developer provides no cloud backup.

## 6. Ads and privacy choices


In the free version, Google AdMob may serve advertising. Depending on device, consent choices, and Google policies, advertising providers may collect or share IP address, device and advertising identifiers, ad interaction metrics, and diagnostics for delivery, measurement, and fraud prevention. The app uses Google’s User Messaging Platform (UMP) to refresh privacy choices and display consent messages where required in your region. It checks whether UMP permits ad requests before requesting ads. Where Google requires an ongoing choice, **Ad Preferences** appears in Settings. Banner requests are configured for non-personalized advertising; nevertheless, technical data may still be processed for ad delivery, measurement, security, and fraud prevention. If required advertising permission is unavailable, you can continue using personal and financial features.


Recognized Financial Peace Pro users do not see advertising banners. The Google Android SDK applies advertising and age-related treatment settings. This does not prevent independent processing by Google Play or technical purchase verification. Financial Peace does not upload the content of your finances, notes, or audio to advertising services.



## 7. Financial Peace Pro purchases and fraud prevention


Google Play processes payments for the permanent Financial Peace Pro product. The app does not receive your full payment card number. To check or restore entitlement, the app sends the product identifier, Google Play purchase token, randomly generated request identifier and temporary Play Integrity token over HTTPS to the license verification server hosted on Google Cloud.


The server checks ownership, purchase state, and acknowledgement through the Google Play Developer API. It receives no PIN, financial entries, private notes, or voice recordings. Google Play, Play Integrity, and Google Cloud may independently process technical security information, IP addresses, and request logs for operational or anti-fraud purposes. Retention periods for technical logs and any international transfers depend on the providers’ systems, settings, and applicable terms. Verification helps confirm legitimate entitlements and prevent fraud.


Entitlement may be rechecked after device changes, refunds, or restoration. Play Integrity checks can limit purchases on uncertified devices or devices that do not meet security requirements.



## 8. Notifications and permissions


With your authorization, Financial Peace schedules local reminders that may show the titles and due dates of bills, notes, or tasks in system notifications. Depending on your device settings, some information may appear on the lock screen. You can disable reminders in Financial Peace or Android settings. Exact delivery depends on device permissions and battery restrictions.


Camera, microphone, notifications, biometrics and individual file selection are requested only when needed. If you opt in to Pro automatic offline backups, you grant persistent access only to the local folder you selected for writing and verifying copies; this can be revoked in Android settings or by turning off the feature. Financial Peace does not browse unrelated files or your photo library.



## 9. Reference exchange rates and external services


An optional home-screen card retrieves reference exchange rates from the Frankfurter API. Only the relevant currency codes are sent, not financial balances, account values, or personal notes. The provider may receive technical connection data, such as an IP address.


Links opened voluntarily (YouTube, privacy policy, store, support) and Google Play in-app updates are subject to the independent policies of their providers. Main third-party services include **Google (Google Play, Google Play Billing, Play Integrity, AdMob/UMP, and Google Cloud)** and **Frankfurter**, depending on features used. Personal financial entries, notes, and audio are not sent by the app as part of exchange-rate requests or advertising. See the [Google Privacy Policy](https://policies.google.com/privacy?hl=en).



## 10. Retention and deletion


Local records are retained until deleted, app data is cleared or the app is removed. Settings allows category/profile deletion; exports and copies already received by other devices must be deleted separately. The developer operates no online account or central record-sync server and cannot remotely read, recover or erase local databases. External technical retention depends on the provider and legal obligations. Contact the privacy address below to exercise applicable access, correction, deletion and other rights, including under LGPD and GDPR where applicable. Do not send PINs or financial records to support. The official websites are hosted on GitHub Pages, which may process technical access data such as IP addresses. External videos and links, including YouTube and stores, are subject to their providers’ policies.



## 11. Children and teens


Financial Peace is not specifically directed at children. It should be used in accordance with the age rating displayed on Google Play, with parental guidance where appropriate. It does not provide regulated financial services.



## 12. Your rights, changes, and contact


You can access, edit, and delete your local entries through the app. Depending on applicable law, including Brazilian LGPD, the EU/UK GDPR, and applicable U.S. state privacy laws, you may request information about data processing and exercise rights of access, correction, deletion, objection, or consent withdrawal where available. For requests involving technical data controlled by the developer, privacy questions, or third-party processing, contact us using the email below. Advertising choices may also be reviewed through in-app preferences when available and the provider’s controls. We cannot decrypt or recover records that remain solely on your device without access to it.


We may update this policy when features, providers, or legal obligations change. The last-updated date on this page identifies the current revision.



## 13. Data controller contact


Application developer and privacy contact: [moneyproapp@gmail.com](mailto:moneyproapp@gmail.com) (Anselmo Eller).





## Optional official announcements — Firebase Cloud Messaging


On supported Android app versions, Financial Peace can send general announcements about updates, maintenance and new features through Google Firebase Cloud Messaging (FCM). This feature is off by default and only starts after you opt in through the Notification Center and grant the relevant Android notification permission.


With your consent, Firebase may process a technical registration token and installation identifiers, the topic for your selected app language, an IP address and technical device and delivery data. These are used to route announcements. The app does not include financial balances, expenses, PINs, note contents, recordings or backup files in FCM messages. The developer does not operate a personal database of users’ FCM tokens.


Messages follow the language chosen inside the app, which may differ from your Android system language. If you change languages, the app attempts to leave the previous topic before joining the new one. While offline, changes and unsubscribe requests may remain pending until connectivity returns. Delivery is not guaranteed; notification content may appear on the lock screen depending on device settings.


You can opt out at any time in the Notification Center. This is separate from local bill and task reminders, optional Firebase Analytics, Crashlytics and Performance Monitoring settings, and advertising choices. Google processes technical information under its own privacy policies. A Pro purchase is not required.


[Firebase Privacy and Security](https://firebase.google.com/support/privacy) · [Google Privacy Policy](https://policies.google.com/privacy)



[Privacy policy](https://anselmoeller.github.io/mymoney-privacidade/en/) · [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement)

<!-- PF-LOJAS-OFICIAIS-BEGIN -->

## Get Paz Financeira from the official stores

- [Android — Google Play](https://play.google.com/store/apps/details?id=com.anspro.mymoney.app)
- [Windows — Microsoft Store](https://apps.microsoft.com/detail/9N6FN4RZTFW4)

<!-- PF-LOJAS-OFICIAIS-END -->

<!-- PF250:privacy BEGIN -->
## 2.5.0 · Privacy policy

Reference version 2.5.0. Check the version available in each store.

On Android, live note dictation uses the system speech service, which may process speech online depending on the provider and settings. In version 2.5.0, Quick Entry prioritizes on-device recognition; if unavailable, users may explicitly choose the system service after a notice about possible online processing. Compatible recorded-file transcription remains local. On Windows, built-in recognition uses a compatible local engine. Availability depends on microphones, permissions, languages and installed models. Local-network audio transfer is separate and optional, only when enabled. Compatible backups may preserve preferences and feature exploration progress; they do not transfer PINs, licenses or sync credentials.
<!-- PF250:privacy END -->

<!-- PFREF:BEGIN -->
Reference version 2.5.0. Check the version available in each store.
<!-- PFREF:END -->
