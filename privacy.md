# HerProtocol — Privacy Policy

**Version 0.1 (MVP) · Effective 2026-05-15**

> **TL;DR**: HerProtocol reads your wearable's biometric data (with your permission) and shows you what it means in the context of your cycle. Everything stays on your iPhone. We don't have user accounts. We don't collect your name, email, or any identifier. We don't run a server, and we don't share or sell anything. The only network calls we make are to Oura's official servers, and only if you choose to connect Oura directly.

---

## 1. Who we are

HerProtocol is an iOS wellness application. "HerProtocol," "we," "us," and "our" refer to the developer of the app. This policy describes how the app handles your data.

Contact: **ceres1044@gmail.com**

## 2. Plain-English overview of what we do (and don't do)

| What we do | What we don't do |
|---|---|
| Read your Heart Rate Variability, sleep, body temperature, resting heart rate, workouts, and cycle data from Apple Health (with your permission) | Collect your name, email address, phone number, or any personally identifying information |
| Optionally read richer biometric data directly from Oura's servers, if you choose to connect your Oura account via OAuth | Run any server, backend, or cloud database |
| Store everything we read on your iPhone only (using Apple's SwiftData) | Sell, share, or transmit your data to advertisers, analytics services, marketing partners, or any third party |
| Translate your numbers into cycle-aware insights shown on your daily card | Track your location, contacts, microphone, camera, or anything outside of HealthKit and Oura |
| Store your Oura authorization token in your iPhone's secure Keychain | Use your data for any machine-learning model training, market research, or any purpose other than showing you your own insights |

## 3. What data the app reads

### 3.1 From Apple HealthKit (with your permission)

When you first launch HerProtocol, iOS shows you a permission screen listing exactly what health data we'd like to read. We request read access only — never write. The data categories are:

- Heart Rate Variability (HRV)
- Resting Heart Rate
- Heart Rate (overnight and workouts)
- Sleep stages and sleep duration
- Body temperature (where your device supplies it)
- Menstrual flow and cycle data
- Workouts and activity sessions

You can grant or deny each category individually in the iOS permission sheet, and change any of them later in iOS Settings → Privacy & Security → Health → HerProtocol.

### 3.2 From Oura's API (only if you connect Oura)

If you choose to connect your Oura ring directly via OAuth, HerProtocol asks Oura's servers for:

- Daily summaries (sleep, readiness, activity)
- Heart rate timeseries (including overnight HRV waveforms)
- Workout sessions
- Restorative sessions
- User-logged tags
- Basic personal info (age, height, weight — used for cold-start population baselines until your personal baseline calibrates)

We do not request access to your Oura email address.

You can revoke HerProtocol's Oura access at any time in your Oura account settings at cloud.ouraring.com.

### 3.3 What we do NOT collect

We do not collect:

- Your name
- Your email address
- Your phone number
- Your location
- Your contacts
- Your photos or videos
- Any data from your microphone or camera
- Any device identifier we don't strictly need
- Any browsing history or app usage outside HerProtocol itself

## 4. Where your data lives

- **All data is stored on your iPhone**, in Apple's local SwiftData store. We do not run a backend server.
- **Your Oura authorization token** is stored in your iPhone's Keychain, which Apple encrypts at rest.
- **Network calls** are made only to Oura's official servers (cloud.ouraring.com and api.ouraring.com), and only when you've connected Oura.
- **Apple HealthKit data never leaves your device** as a result of using HerProtocol. Apple's own privacy architecture enforces this.

If you uninstall HerProtocol, all on-device data is removed by iOS along with the app. The data we read from HealthKit remains in your Apple Health app (we never modify or delete it). Your Oura account and its data on Oura's servers are unaffected.

## 5. Cookies, trackers, analytics

- No cookies — there is no web component.
- No third-party SDKs that collect or transmit your data.
- No analytics services (no Firebase, no Mixpanel, no Amplitude, none).
- No advertising identifiers.
- No crash reporting via third-party services in this version (may be added in a future version using Apple's built-in MetricKit, which keeps crash data on-device or aggregated by Apple without identifying you to us).

## 6. Children

HerProtocol is intended for adults aged 18 and older. We do not knowingly collect data from anyone under 13 (or under 16 in the European Economic Area). The app does not solicit personally identifying information from anyone, so the question is largely moot, but if you believe a minor has used the app, you can delete the app and all locally-stored data will be removed.

## 7. International users

The app currently launches in the US App Store. If you use it outside the US:

- Apple HealthKit data stays on your iPhone regardless of where you are.
- Oura's servers may be located in the US or EU; their privacy policy at ouraring.com/privacy-policy governs that data.
- We do not transfer your data across borders because we do not have a server.

The app is not currently distributed in the China App Store. If and when we launch there, this policy will be updated to reflect any China-specific data-residency requirements.

## 8. Your rights

Because we do not collect any personally identifying information and do not maintain a server, traditional "right to access" or "right to deletion" requests are not applicable in the usual sense. To control your data:

- **To stop reading HealthKit data**: iOS Settings → Privacy & Security → Health → HerProtocol → toggle off.
- **To stop reading Oura data**: cloud.ouraring.com → Authorized apps → Revoke HerProtocol.
- **To delete all your HerProtocol data**: uninstall the app from your iPhone. iOS removes all on-device data and the Keychain entry.

## 9. Security

- Oura tokens stored using `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` — meaning the tokens are only accessible when your iPhone is unlocked, and never sync to iCloud or other devices.
- HealthKit access flows through Apple's standard authorization layer.
- No data transmitted over the internet to any HerProtocol-controlled server (because there isn't one).

No security is perfect, but the on-device architecture meaningfully reduces the surface area compared to a traditional cloud-backed app.

## 10. Changes to this policy

We may update this policy when we add or change features. If we make a material change (anything that meaningfully expands what data we read or where it goes), we'll update the "Effective" date at the top and surface a notice in the app on next launch.

Older versions of this policy will remain visible in the git history of this document.

## 11. Contact

Questions, concerns, or requests: **ceres1044@gmail.com**

---

*This document is HerProtocol's MVP privacy policy for the developer-testing tier. A more comprehensive policy authored with legal review will replace it before the app is opened to more than 10 users.*
