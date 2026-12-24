# AERONIQ Privacy Policy

Last updated: 24 December 2026 (applies to AERONIQ 1.16.x)
Contact: sanchitmandlik704@gmail.com

AERONIQ is an offline-first utility for aviation maintenance engineers. It has no accounts, no ads and no analytics, and it does not track you.

## What stays on your phone
Your notes, check entries, saved places, settings, scan files and backup files are stored on your phone only. AERONIQ does not upload them anywhere. If you create a backup file, it is saved where you choose and you control it. Uninstalling the app, or clearing its data in Android settings, removes what the app stored. The automatic backup file (Aero_AUTO.json) is saved on your phone in Documents/AERONIQ/Auto and is never uploaded.

## What is sent over the internet
Only features that need live data go online. Nothing is sent to the developer.

| Feature | Service | What is sent |
|---|---|---|
| Weather, forecast, air quality, place search | Open-Meteo (api.open-meteo.com, air-quality-api.open-meteo.com, geocoding-api.open-meteo.com) | Coordinates of your current or chosen place, or the place name you typed |
| Place name from coordinates (first try) | Android and Google location services on your phone | Coordinates |
| Place name from coordinates (fallback) | BigDataCloud (api.bigdatacloud.net) | Coordinates |
| Road distance to the nearest airport | OSRM routing service (router.project-osrm.org) | Coordinates of your location and of the airport |
| Place search and place name (fallback) | OpenStreetMap Nominatim (nominatim.openstreetmap.org) | The place name you typed, or your coordinates |
| Airport weather reports (METAR) | Aviation Weather Center (aviationweather.gov) | Airport codes or a map area near your location |
| Update check | GitHub (raw.githubusercontent.com) | A request for the public version file |

These services receive your IP address and the request itself, as any website does, and they have their own privacy policies. AERONIQ does not send your name, contacts, files or notes.

Home-screen weather widgets use the last location AERONIQ saved and request the same weather data from Open-Meteo in the background. They do not track your location on their own.

## Permissions and why
- **Location:** weather for where you are, and the nearest airport.
- **Camera and flashlight:** the document scanner, torch and compass tools.
- **Vibration:** haptic feedback, which you can turn off.
- **Display over other apps:** the optional floating "Back to AERONIQ" button.
- **See installed apps:** to offer a choice of browser for web links.
- **Battery optimisation request and wake lock:** keep the floating button alive and keep the screen on when you ask.

Location, camera and the other permissions are only used while you use those features. You can refuse or withdraw any permission in Android settings. The rest of the app keeps working.

## Document scanner
Scanning uses Google's on-device document scanner. Scans are saved on your phone, in the AERONIQ folder in Pictures or Documents.

## Children
AERONIQ is a professional tool and is not directed at children.

## Your choices
You can use the app with every permission refused, and delete all app data from Android settings at any time. To ask a question about this policy, write to the contact address above.

## Changes
If this policy changes, the new version will be published at the same place with a new date.

## Important notice
AERONIQ is a calculation and reference aid. It is not a source of approved maintenance data. Always refer to approved aircraft manuals, your organisation's procedures and applicable operator requirements, and verify every result before relying on it.
