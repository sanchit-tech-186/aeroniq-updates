# AERONIQ User Guide

**Engineered for Aviation.** This guide covers every part of AERONIQ 1.14.x, from the first start to the home-screen widgets. Everything works offline except weather, METAR fetching, place search and the update check.

> AERONIQ is a calculation and reference aid. It is not a source of approved maintenance data. Check every result against approved manuals and your organisation's procedures.

---

## 1. Getting started

1. Install the app (see [README](README.md)) and open it.
2. Read the short **Before you start** notice and tap **I UNDERSTAND**.
3. Allow **Location** if you want weather for where you are. You can say no. The rest of the app works without it.
4. You land on the home screen: live **IST** and **UTC** clocks at the top, the weather tile, then the tools as tiles you can open and close.

**Tips**
- Tap a tile's arrow to open or close it.
- Wherever you see **TAP TO COPY**, tapping the result copies it.
- Use the Android back button or the back arrow to step back one screen at a time.

## 2. Home screen map

| Where | What it is |
|---|---|
| Top | Live IST and UTC clocks |
| Weather tile | Weather and METAR for you or any airport |
| Tiles | Stopwatch, IST ↔ UTC Converter, Elapsed Time, Calculator Centre, MEL Calculator, Quick Tools |
| Search bar | Searches abbreviations, ATA chapters, formulas and more |
| Side panel | Swipe in from the screen edge for quick buttons |
| Settings | Display mode, haptics, clock display, accessibility, weather alerts, About |

## 3. Tools, one by one

### Stopwatch
Press **START** to run, **LAP** to record a lap, and use the same button to stop. Laps are listed below. The stopwatch keeps accurate time even when the screen is busy.

### IST ↔ UTC Converter
1. Choose **IST → UTC** or **UTC → IST**.
2. Type the time in 24-hour form (hours, then minutes). Or press **USE CURRENT TIME**.
3. The result shows at once, with **SAME DAY**, **PREVIOUS DAY** or **NEXT DAY**. Tap the result to copy it.

### Elapsed Time Calculator
Enter a start date and time and an end date and time. The tile shows the total duration in hours and minutes. Tap the result to copy.

### Calculator Centre
Three tabs: **STANDARD**, **TIME** and **UNITS**.
- **Standard:** a normal calculator with memory (**M**) and **HISTORY**. History can be copied or cleared.
- **Time:** a calculator for clock times and durations. A clock-time difference helper can insert its result into your expression. If the end time is earlier than the start time, it counts as the next day.
- **Units:** convert **Category-wise** (pick a category, then units) or **Any-to-any**. Volume to mass needs a density, so pick Water, Jet A / A-1, Avgas 100LL or enter a custom density. Those densities are typical values only, so use the measured or documented figure. There is also a **torque wrench extension** calculator: enter the wrench length, the extension length and the angle to see the setting that gives the torque you want at the fastener.

### MEL Calculator
1. Choose the date the defect was discovered (UTC).
2. Read the expiry dates for **Category A, B, C and D**.
3. The discovery day is not counted. Each interval ends at 23:59 UTC on the date shown.
4. B, C and D are fixed at 3, 10 and 120 days. **Tap Category A** to change its number of days. Always check against your approved MEL.

### Quick Tools
Reference material you can search and open offline:
- **Aviation abbreviations**
- **ATA chapter index** (orientation only, use the manufacturer manual for content)
- **Aircraft zones and stations**
- **METAR decoder:** paste a METAR or SPECI and read it in plain words, with the UTC time and the Indian time, and the flight category from the main report. Unknown groups are listed instead of guessed.
- **SI and aviation unit reference**
- **Formulas and constants**
- **Personal notes and bookmarks**
- **Backup and restore:** **EXPORT BACKUP** saves your notes, bookmarks, history and settings to a file, and **IMPORT BACKUP** loads them back (see section 8).

## 4. Weather tile

- Shows weather for your location or for a place you pick, with the raw METAR line when one is available.
- **Tap the name** to search any airport or place (for example VABB or a town name).
- **Swipe** between your saved places.
- **Tap the raw METAR line** to copy it. If it is cut short, the tap also opens the full line.
- A small dot shows how fresh the data is.
- **Weather alerts** (Settings) can pulse the tile when conditions need attention. The limits are starting values chosen for AERONIQ, not official limits.

## 5. Notes

Open **Notes** from the side panel (or the **Notes** shortcut on the app icon).

**Check entries** at the top: **A/C** (registration) and **FLT NO**. Use **×** to clear one, or the round **×** to clear all.

Entry rows:
- **C/ON** and **C/OFF**: type the time in UTC (4 digits). The matching Indian time shows beside it.
- **MJO II** (ENG 1 and ENG 2), **HYJET** (SYS A and SYS B): any value, such as 250.5.
- **FUEL**: ARR, HOLD and FINAL.

**My notes:** tap **ADD NOTE**, type, **SAVE**. Delete with **×**.

## 6. Side panel and shortcuts

Swipe in from the left or right edge to open the side panel. Default buttons: **Signal, Notes, WhatsApp, Compass, Camera (Docs Scanner), Torch** and **Side buttons**.

- **Reorder:** long-press a button and drag it.
- **Remove or add back:** open **Side buttons**.
- **Add your own:** in **Side buttons**, add a web link (https) or an app by its package name, give it a name, then **ADD SHORTCUT**.

**Flight-ops signal:** the **Signal** button opens a full-screen colour light. Turn on **FLASH** first for flashing, or tap **GREEN** or **RED** for steady light. **Hold FLASH for SOS.**

**Compass:** shows magnetic heading and a level indicator. It is indicative only, not for compass calibration, swing or navigation. Metal and magnets near the phone cause errors. **LOCK HEADING** freezes the reading. The level dot turns green within 1°.

**Docs Scanner:** scan a document to a photo or a PDF. You choose the PDF name. Scans are saved in the AERONIQ folder on your phone.

**App icon shortcuts:** long-press the AERONIQ icon on the home screen to jump straight to **Notes** or **Signal**.

## 7. Home-screen widgets

Long-press the home screen, choose **Widgets**, then **AERONIQ**. There are 10 widgets in dark and light:

| Widget | What it shows |
|---|---|
| Clock | IST and UTC side by side |
| Mini | One clock. Tap the time to switch IST and UTC |
| Wx | Temperature, condition, wind and visibility |
| Wx Full | Wind, gust, visibility, QNH, humidity, elevation, air quality and sunrise or sunset |
| Time + Wx | Both clocks plus weather in a single 4x2 widget |

- **Tap the time** on a clock widget to open your phone's clock app.
- **Tap SUN** on a full or combined widget to flip between sunrise and sunset.
- **Resize:** long-press the widget and drag the handles to make it wider (4 to 5 cells, Mini 2 to 3). Drag to 5 cells to fill the width of the screen.
- After updating the app, **remove and re-add widgets** so new layouts and taps apply.
- Weather widgets use the last location saved by the app, so open the weather tile once after you install.

## 8. Backup and restore

1. Open **Quick Tools**, then **Backup and restore**.
2. Tap **EXPORT BACKUP**. It is saved in **Documents/AERONIQ**.
3. To restore, tap **IMPORT BACKUP** and choose the backup file.

Keep the file somewhere safe (cloud drive or computer). Android's own app backup is switched off, so a backup file is the only way to move your data to a new phone.

## 9. Settings

Open the menu, then **Settings**.
- **Display Mode:** changes the app's look (dark or light). Tap the button to cycle through the options.
- **Haptic feedback:** short vibrations. Turn off to silence them everywhere in the app.
- **Keep screen awake:** keeps the screen on while the app is open.
- **Clock display:** 24-hour and 12-hour, 24-hour only, or 12-hour only.
- **Accessibility:** **Larger tap targets** (every button at least 48 px tall, easier with gloves), **Larger text**, and **Reduce motion**. All off by default.
- **Weather alerts:** pulses the weather tile for thunderstorm (red), heavy rain (amber), and wind or gust and visibility limits you set.
- **About:** version, update check, privacy policy, data sources, open-source licences and what's new.
- **Reset:** returns appearance and clock preferences to default. It does not delete stopwatch, calculator history or notes.

## 10. Floating "Back to AERONIQ" button

When you open WhatsApp, a browser or another app from AERONIQ, a small button can float over it so you can return in one tap. It needs the **Display over other apps** permission, and you can move it by dragging.

## 11. Updates

1. Open **Settings → About → CHECK FOR UPDATE**, or wait for the **UPDATE AVAILABLE** pop-up when you open the app.
2. Tap **UPDATE NOW**. This opens the download page.
3. Tap **DOWNLOAD APK**, open the file and install over the old version. Your data stays.

## 12. Privacy

No accounts, no ads, no tracking. Notes and settings stay on your phone. See [PRIVACY.md](PRIVACY.md).

## 13. Troubleshooting

| Problem | Try this |
|---|---|
| Weather is empty | Check internet and Location permission. Tap the name to pick a place by hand |
| Widget shows old layout or does nothing | Remove it and add it again |
| Clock-widget time tap does nothing | Open the app once, then re-add the widget |
| Sound or vibration unwanted | Settings → Haptic feedback → off |
| Back button floats in the wrong place | Drag it where you want it |
| Install blocked | Allow **install unknown apps** for your browser, then open the file again |

## 14. Contact

sanchitmandlik704@gmail.com
