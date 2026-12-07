# Privacy Policy for EmberHour

**Effective Date:** December 8, 2026  
**Application:** EmberHour (`com.mememe.emberhour`)  
**Developer:** Mememe

EmberHour ("the App") is a client-side Android application for landscape and street photographers. Your privacy is important to us. This Privacy Policy explains what data the App accesses, how it is used, and your choices.

## 1. No User Accounts or Developer Servers
EmberHour operates without user accounts, sign-in, advertising SDKs, analytics trackers, or developer-operated backend servers. We do not collect, store, sell, or share your personal information.

## 2. Information Accessed by the App

### a. Device Location (Approximate & Precise)
- **Permissions:** `ACCESS_COARSE_LOCATION`, `ACCESS_FINE_LOCATION`
- **Purpose:** Used strictly for core app functionality:
  - Calculating local sunrise, sunset, golden hour, blue hour, and solar azimuth angles on your device.
  - Querying weather, cloud layers, air quality, and terrain elevation for your current coordinates.
  - Reverse-geocoding your coordinates via Android's built-in Geocoder to display a readable place name.
  - Evaluating scheduled local T-90 minute golden hour alerts via Android WorkManager.
- **Storage & Retention:** Your latest coordinates and offline forecast cache are stored locally on your device in an app-private Room database (`emberhour.db`). You can delete cached forecasts at any time from **Settings → Clear Offline Cache**, revoke location permission in Android system settings, or uninstall the App to remove all local data.

### b. Device Orientation / Compass Sensors
- **Purpose:** Used in-memory on the Horizon Map screen to display your live facing direction and camera field-of-view cone relative to the sun's azimuth.
- **Storage:** Sensor readings are never saved to disk or transmitted off your device.

### c. Notifications
- **Permission:** `POST_NOTIFICATIONS` (Android 13+)
- **Purpose:** Used solely to deliver local notifications 90 minutes before sunrise or sunset when your local Ember Score meets or exceeds your chosen threshold.

## 3. Third-Party Public Services
To provide live forecasts, terrain profiles, and map tiles, the App connects directly from your device to the following public services:
- **Open-Meteo** (`https://open-meteo.com`): Receives latitude and longitude coordinates to return hourly cloud cover, visibility, humidity, temperature, air quality/aerosol data, and Digital Elevation Model (DEM) terrain elevations.
- **OpenFreeMap / OpenStreetMap** (`https://openfreemap.org`): Receives standard map tile requests to render the interactive Horizon Map.

Each third-party service handles network requests (such as your IP address and requested coordinates/map tiles) under its own privacy policy.

## 4. Children's Privacy
EmberHour is a general-audience photography utility and does not knowingly collect personal information from children.

## 5. Changes to This Policy
We may update this Privacy Policy from time to time. Updates will be posted on this page with a revised effective date.

## 6. Contact
If you have questions about this Privacy Policy, please open an issue at:  
https://github.com/paulwongkwan/emberhour-privacy/issues
