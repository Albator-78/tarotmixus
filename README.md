# ✦ Tarot Mix — Open Reading & Metapsychological Birth Reference

**Tarot Mix** is a self-contained, offline-capable Progressive Web App (PWA) combining **Yoav Ben-Dov's Open Reading method** (*Tarot — The Open Reading* / CBD Tarot de Marseille) with the **Metapsychological Birth Reference (13 Houses)** and an interactive **Deck Image Mixer**.

---

## ✨ Features

* **🃏 Open Readings (Yoav Ben-Dov Method)**
  * **3-Card Major Spread:** Classic left-to-right open narrative reading.
  * **Wirth Cross (5 Major Arcana):** For, Against, Advice, Outcome, and Synthesis.
  * **Extended 7-Card Spread:** Full 78/79-card sequential reading.
  * **Ben-Dov Background Piles:** 3 Major Arcana supported by their underlying Minor Arcana context piles.
  * **Blank Card (`z00`) Support:** Optional 79th card that can be kept blank or intentionally covered during a reading.
* **✧ Metapsychological Birth Reference (13 Houses)**
  * Automatic calculation of Houses 1 to 13 from any birth date and current year (with classic `|H3 - H2|` or variant `|H1 - H3|` House 7 formula).
  * Local profile saving (`localStorage`) and automatic resonance detection between drawn spread cards and your 13 Birth Houses.
* **📖 79-Card Encyclopedia**
  * Full searchable reference for all 22 Major Arcana, 56 Minor Arcana, and the Blank Card with keywords, upright meanings, and shadow/reversed aspects.
* **🎨 Deck Manager & Image Mixer**
  * Automatic loading of `./csmithbw.zip` at the repository root (with fallback to `./cbd/` or `./Cbd.zip`, plus SVG engraving fallback).
  * Import custom `.zip` archives (`csmithbw.zip`, `Cbd.zip`, `arcane-wirth-main.zip`, `krates98-tarot-main.zip`), individual card images, or export/import JSON mix configurations stored in `IndexedDB`.
* **📲 Offline-First PWA**
  * Installable on Android, iOS/iPadOS, and desktop browsers with Service Worker caching (`sw.js`).

---

## 📁 Repository Structure

Place all files at the root of your repository (or GitHub Pages branch):

```text
.
├── index.html       # Main single-file application (UI, Tarot engine, Birth Reference, Mixer)
├── manifest.json    # PWA Web App Manifest
├── sw.js            # Service Worker for offline caching
├── csmithbw.zip     # Card deck archive (m0–m21, minor suits w/c/d/s, back.gif)
├── icon-192.png     # PWA app icon (192x192)
├── icon-512.png     # PWA app icon (512x512)
└── README.md        # Project documentation
