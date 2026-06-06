# Privacy Policy

**Last updated:** June 6, 2026

This privacy policy describes how BundleCast ("we", "our", or "the app") handles your information when you use the **BundleCast** mobile application (the "App").

We take your privacy and your child's privacy seriously. The App is designed to minimise data collection by default.

---

## 1. Information We Collect

### 1.1 Location Data (Precise GPS)

The App collects your device's precise GPS coordinates to fetch local weather forecasts, air quality data, and severe weather alerts. This is essential for the core functionality of the App.

**How it's used:** Your coordinates are sent to:

- **WeatherAPI.com** (`api.weatherapi.com`) : weather forecast and air quality data (primary provider)
- **Open-Meteo** (`api.open-meteo.com`) : fallback weather forecast and air quality data
- **Nominatim / OpenStreetMap** (`nominatim.openstreetmap.org`) : reverse geocoding (coordinates → city name)
- **National Weather Service** (`api.weather.gov`) : US severe weather alerts

**What is NOT done:** Location data is never stored on our servers, never shared with advertisers, never sold, and never used for analytics. Baby profile data is never combined with location data for transmission.

### 1.2 Baby Profile

If you choose to set up a baby profile, the following information is stored **exclusively on your device** using `SharedPreferences`:

- Baby's name (optional used only for personalised UI copy)
- Age stage (newborn / baby / toddler)
- Known pollen sensitivity (yes / no / not sure)

**This data never leaves your device.** It is not transmitted to any server, not shared with any third party, and not accessible to us.

### 1.3 Advertising & Consent

The App uses **Google Mobile Ads (AdMob)** to serve banner ads to users who have not purchased a paid entitlement. AdMob may collect:

- Device advertising ID
- Device type and OS version
- General location (coarse, not precise GPS)
- Ad interactions

We use Google's **User Messaging Platform (UMP)** SDK to obtain your consent before personalised ads are served, as required by GDPR and similar regulations. You can change your consent choices at any time in the App's settings.

For more information, see [Google's Privacy Policy](https://policies.google.com/privacy).

### 1.4 In-App Purchases

When you purchase a paid entitlement (one-time lifetime purchase or subscription), the transaction is processed entirely by **Google Play Store**. We never receive or store your payment information. Purchase receipts are verified through Google Play's servers to grant access to paid features.

---

## 2. Information We Do NOT Collect

We deliberately do **not** collect:

- Email addresses or phone numbers
- Account credentials or passwords
- Names (except the optional baby name stored locally)
- Photos, camera, or microphone data
- Browsing history or web activity
- Social media accounts or contacts
- Health or medical data
- Any data from children under 13 beyond the optional baby profile (which never leaves the device)

---

## 3. Third-Party Services

| Service                      | Purpose                                  | Data Sent                   | Privacy Policy                                                         |
| ---------------------------- | ---------------------------------------- | --------------------------- | ---------------------------------------------------------------------- |
| Service                      | Purpose                                  | Data Sent                   | Privacy Policy                                                         |
| ---                          | ---                                      | ---                         | ---                                                                    |
| WeatherAPI.com               | Weather forecast, air quality (primary)  | Latitude + longitude        | [weatherapi.com/privacy.aspx](https://www.weatherapi.com/privacy.aspx) |
| Open-Meteo                   | Weather forecast, air quality (fallback) | Latitude + longitude        | [open-meteo.com/en/privacy](https://open-meteo.com/en/privacy)         |
| Nominatim (OSM)              | Reverse geocoding                        | Latitude + longitude        | [osm.org/privacy](https://osm.org/privacy)                             |
| NWS API                      | US weather alerts                        | Latitude + longitude        | [weather.gov/privacy](https://weather.gov/privacy)                     |
| MeteoAlarm                   | European weather alerts                  | None (static feeds)         | N/A                                                                    |
| Google Mobile Ads (AdMob)    | Banner ads                               | Advertising ID, device info | [policies.google.com/privacy](https://policies.google.com/privacy)     |
| Google Play In-App Purchases | Payment processing                       | Purchase transaction data   | [policies.google.com/privacy](https://policies.google.com/privacy)     |

---

## 4. Data Storage & Security

- **Baby profile** is stored locally using `SharedPreferences` (encrypted storage on supported devices).
- **Weather cache** is stored locally using Hive — no cloud backup.
- **No cloud servers:** The App has no backend. No user data is stored on any server controlled by us.
- All network requests use HTTPS.

---

## 5. Children's Privacy

The App is designed for parents and caregivers of babies and young children. We are committed to complying with the **Children's Online Privacy Protection Act (COPPA)** and similar regulations.

- We do **not** knowingly collect personal information from children under 13.
- The optional baby profile is stored **entirely on-device** and never transmitted.
- If you believe a child has provided personal information through the App, contact us and we will investigate.

---

## 6. Data Retention & Deletion

- All locally stored data (baby profile, weather cache, settings) persists until you uninstall the App or clear the App's data through your device settings.
- Uninstalling the App removes all locally stored data.
- We cannot delete data from our end because we never receive it.

---

## 7. Your Rights

Depending on your jurisdiction, you may have the right to:

- **Access** information about what data is collected (this policy describes it fully)
- **Delete** your data — uninstall the App to remove all local data
- **Opt out** of personalised ads via the App's consent dialog or your device's ad settings
- **Withdraw consent** at any time through the App's settings

To exercise any rights, contact us at the email below.

---

## 8. Changes to This Policy

We may update this privacy policy from time to time. Changes will be posted within the App and on this page. Continued use of the App after changes constitutes acceptance of the updated policy.

---

## 9. Contact Us

If you have questions about this privacy policy or the App's data practices, please contact:

**Email:** ammar.ahmed@gmail.com  
**Developer:** Still Signal

---

_© 2026 BundleCast. All rights reserved._
