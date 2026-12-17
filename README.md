<p align="center">
  <img src="https://user-images.githubusercontent.com/8293810/46977822-72575800-d0cd-11e8-90d9-6132083a0c33.png" alt="OpenStud+ banner" />
</p>

<p align="center">
  <a href="https://github.com/matypist/openstud_client/releases/latest">
    <img src="https://img.shields.io/github/v/tag/matypist/openstud_client" alt="GitHub tag" />
  </a>
  <a href="https://android-arsenal.com/api?level=23">
    <img src="https://img.shields.io/badge/API-23%2B-brightgreen.svg?style=flat" alt="API 23+" />
  </a>
  <a href="https://www.gnu.org/licenses/gpl-3.0">
    <img src="https://img.shields.io/badge/License-GPL%20v3-blue.svg" alt="License: GPL v3" />
  </a>
  <a href="https://t.me/OpenStud">
    <img src="https://img.shields.io/badge/Telegram-Channel-26A5E4?logo=telegram&logoColor=white" alt="Telegram Channel" />
  </a>
</p>

**OpenStud+** is an **unofficial**, open-source Android client for Sapienza University of Rome's **Infostud** platform, powered by [`openstud_driver`](https://github.com/matypist/openstud_driver).

Originally created by [Leonardo Sarra](https://github.com/leosarra/), this fork is maintained by [Matteo Collica](https://github.com/matypist/) to keep the app working with Infostud's latest authentication, exam booking, and API changes while continuing its development.

> Built with Java 8, targeting Android 13 (API 33), and supporting Android 6.0 (API 23) and above.

---

## 🔗 Useful Links / Link Utili

| | English | Italiano |
|---|---|---|
| 📥 **Download APK** | [**Download latest version's APK**](https://github.com/matypist/openstud_client/releases/latest/download/OpenStud.apk) | [**Scarica l'APK della versione più recente**](https://github.com/matypist/openstud_client/releases/latest/download/OpenStud.apk) |
| 📣 **Telegram Channel** | [Join the Telegram channel](https://t.me/OpenStud) to not miss any **app updates** | [Entra nel canale Telegram](https://t.me/OpenStud) per non perderti **futuri aggiornamenti** dell'app |
| 💬 **Telegram Group** | [Join the Telegram group](https://osgroup.sapienzastudents.net) for **chat and support** | [Entra nel gruppo Telegram](https://osgroup.sapienzastudents.net) per **chat e supporto** |

---

## 📸 Screenshots

<table>
  <tr>
    <td align="center">
      <img src="docs/screenshots/exams_light.png" width="240" alt="Completed Exams" /><br />
      <sub><b>Completed Exams</b></sub>
    </td>
    <td align="center">
      <img src="docs/screenshots/reservations_light.png" width="240" alt="Active Reservations" /><br />
      <sub><b>Active Reservations</b></sub>
    </td>
    <td align="center">
      <img src="docs/screenshots/stats_light.png" width="240" alt="Career Statistics" /><br />
      <sub><b>Career Statistics</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/screenshots/calendar_light.png" width="240" alt="Calendar" /><br />
      <sub><b>Calendar &amp; Lessons</b></sub>
    </td>
    <td align="center">
      <img src="docs/screenshots/profile_light.png" width="240" alt="Student Profile" /><br />
      <sub><b>Student Profile</b></sub>
    </td>
    <td align="center">
      <img src="docs/screenshots/exams_dark.png" width="240" alt="Dark Theme" /><br />
      <sub><b>Dark Theme</b></sub>
    </td>
  </tr>
</table>

<sub><i>Screenshots captured using fictional demo data.</i></sub>

---

## 🚀 Features

OpenStud+ covers the core functionality of Infostud in a fast, native Material interface:

- **Exams & Reservations**
  - View completed exams with SSD, CFU, date, and grade
  - Search available exam sessions (including channel info) and view doable exams
  - Manage active reservations, cancel bookings, and download/store PDF receipts
  - Compile class surveys (**OPIS**) directly from the app
- **Career Statistics**
  - Arithmetic and weighted GPA, base graduation grade, and total ECTS/CFU
  - Interactive grade progression and distribution charts
  - Add simulated ("what-if") exams and customize laude / min-max calculation rules
- **Calendar & Home Screen Widgets**
  - Monthly calendar for exams, reservations, and custom course lessons
  - Home screen widgets for upcoming exams and GPA summary
- **Profile & Tuition**
  - Access student profile info (student ID, course & course code, institutional/personal email, ISEE)
  - Check paid and unpaid tuition slips (*Bollettini*)
- **Campus & Customization**
  - Browse Sapienza news, university events, and Sapienza Students Network (SSNet) links
  - Biometric unlock support and **Light**, **Dark**, and **AMOLED Black** themes

---

## 🛠️ Building from Source

### Prerequisites
- **JDK 17** (configured as Gradle JVM in Android Studio or via `JAVA_HOME`)
- **Android SDK** with Platform 33 (downloaded automatically by Gradle when licenses are accepted)

### Build Commands
```bash
git clone https://github.com/matypist/openstud_client.git
cd openstud_client
./gradlew :app:assembleFossDebug
```

The app defines two product flavors: `foss` and `play`.

---

## ✨ Special Thanks

Huge thanks to:
- [leosarra](https://github.com/leosarra/) (**Leonardo Sarra**) who originally conceived, created, and maintained this project ([original repo](https://github.com/leosarra/openstud_client));
- **Luigi Russo** who largely contributed to OpenStud Driver's [repository](https://github.com/matypist/openstud_driver);
- **Leonardo Razovic** for the icon and logo;
- **Valerio Silvestro** who helped leosarra test the app in its early stages;
- **Ugo Possenti** who inspired leosarra with his [Medium article](https://medium.com/@MEPoss/ora-infostud-non-fa-più-schifo-21720720e556);
- Everyone who [reported bugs](https://github.com/matypist/openstud_client/issues/new?title=[ISSUE]%20Please%20choose%20a%20title%20for%20this%20issue&body=Please%20describe%20the%20issue%20in%20detail%20here.%20Thanks%20in%20advance!) or [suggested new features or improvements](https://github.com/matypist/openstud_client/issues/new?title=[FEATURE%20REQUEST]%20Please%20choose%20a%20title%20for%20this%20feature%20request&body=Please%20describe%20the%20request%20in%20detail%20here.%20Thanks%20in%20advance!).

## 📄 License

This project is licensed under the **GNU General Public License v3.0** - see [LICENSE](LICENSE) for details.
