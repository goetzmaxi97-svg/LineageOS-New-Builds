# LineageOS & Custom ROM Builds – Samsung Galaxy Devices

Inoffizielle, optimierte **LineageOS**- und **Ubuntu Touch**-Builds für ausgewählte Samsung-Galaxy-Smartphones und -Tablets.

## Unterstützte Geräte & Downloads

Alle fertigen ROM-Archive (`.zip`) sowie passende Recoveries stehen direkt unter **[Releases](https://github.com)** zum Download bereit:

| Gerät | Modellnummer | Codename | Verfügbare Builds | Download |
| :--- | :--- | :--- | :--- | :--- |
| **Samsung Galaxy A5 (2017)** | `SM-A520F` | `a5y17lte` | Ubuntu Touch (20.04) / LineageOS | [Zum Release](https://github.com) |
| **Samsung Galaxy Tab S 10.5 LTE** | `SM-T805` | `chagalllte` | LineageOS 18.1 (Android 11) | [Zum Release](https://github.com) |
| **Samsung Galaxy S6** | `SM-G920F` | `zerofltexx` | LineageOS | Geplant / In Vorbereitung |
| **Samsung Galaxy A30s** | `SM-A307FN/DS` | `a30s` | LineageOS | Geplant / In Vorbereitung |

---

## Installationsanleitung (Clean Flash)

> **Hinweis:** Vor dem Flashen immer ein vollständiges Backup deiner persönlichen Daten anlegen. Das Flashen erfolgt auf eigene Verantwortung.

1. **Download Mode starten:** Gerät ausschalten und **`Leiser` + `Home` + `Power`** (bzw. `Lauter + Leiser + USB-Kabel` beim A30s) gedrückt halten.
2. **Custom Recovery flashen:** Passendes **TWRP** oder **Lineage Recovery** über **Odin** (Windows) oder **Heimdall** (Linux) in den `AP`-Slot flashen (ohne *Auto-Reboot*, danach direkt mit **`Lauter` + `Home` + `Power`** ins Recovery booten).
3. **Speicher bereinigen:** Im Recovery **`Wipe` → `Format Data`** ausführen (mit `yes` bestätigen) und anschließend **`Dalvik / ART Cache`**, **`Cache`**, **`System`** sowie **`Data`** wipen.
4. **ROM installieren:** Das heruntergeladene ROM-Archiv (`.zip`) aus den **[Releases](https://github.com)** per `adb sideload` oder SD-Karte installieren.
5. **Optional:** Direkt im Anschluss passende **GApps** (z. B. MindTheGapps) oder **Magisk** flashen und das System neu starten.

---

## Hinweise & Feedback
* Bei Fragen, Bootlogs (`logcat` / `last_kmsg`) oder Rückmeldungen zu einzelnen Geräten gerne ein **[Issue](https://github.com)** eröffnen.
