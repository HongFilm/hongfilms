<p align="center">
  <img width="100%" src="./assets/banner.svg" alt="HongFilms - Offline-First Film Production Software Suite" />
</p>

<p align="center">
  <a href="https://hongfilms.com"><img src="https://img.shields.io/badge/Website-hongfilms.com-0E0E12?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://app.hongfilms.com"><img src="https://img.shields.io/badge/Product-app.hongfilms.com-E53935?style=for-the-badge&logo=pwa&logoColor=white" alt="Web App" /></a>
  <a href="https://www.linkedin.com/company/hongfilms-id/"><img src="https://img.shields.io/badge/LinkedIn-HongFilms-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:founder@hongfilms.com"><img src="https://img.shields.io/badge/Contact-founder%40hongfilms.com-1C1D24?style=for-the-badge&logo=maildotru&logoColor=white" alt="Contact" /></a>
</p>

> **Proprietary Software Notice:** All HongFilms application source code (iOS/Android mobile builds, web PWA, backend APIs, billing, and multi-crew sync services) is proprietary and maintained in private repositories. This public repository serves exclusively as the official product showcase, architecture summary, and visual documentation.

---

## Overview

**HongFilms** is an offline-first film production software suite built in Yogyakarta, Indonesia for cinematographers, camera assistants (1st AC / 2nd AC), DITs, and script supervisors across Southeast Asia.

On most commercial and cinema sets, camera departments still juggle USD-priced iOS-only viewfinder apps, manual spreadsheets for camera reports, and paper notes that break down before DIT handoff. HongFilms unifies pre-production framing (**Cam**) and on-set multi-cam logging (**Log**) into one local-first platform built to work inside soundstages and remote exteriors with zero cell coverage.

---

## Product Preview

<table>
  <tr>
    <td align="center" width="25%">
      <img src="./assets/screens/home.webp" alt="HongFilms Home Hub" width="200" /><br/>
      <sub><b>Project Hub</b><br/>Unified multi-project workspace</sub>
    </td>
    <td align="center" width="25%">
      <img src="./assets/screens/cam.webp" alt="HongFilms Cam Viewfinder" width="200" /><br/>
      <sub><b>Cam (Viewfinder)</b><br/>27 cinema cameras, 22 lens series</sub>
    </td>
    <td align="center" width="25%">
      <img src="./assets/screens/log-slate.webp" alt="HongFilms Log Slate" width="200" /><br/>
      <sub><b>Log (Digital Slate)</b><br/>Multi-cam A-Z, PRINT/HOLD/NG</sub>
    </td>
    <td align="center" width="25%">
      <img src="./assets/screens/export.webp" alt="HongFilms Export" width="200" /><br/>
      <sub><b>DIT Export</b><br/>Deterministic A4 PDF & CSV</sub>
    </td>
  </tr>
</table>

### Sample Multi-Cam Camera Report Output (A4 Landscape PDF)

<p align="center">
  <img width="92%" src="./assets/camera-report-sample.png" alt="HongFilms Multi-Cam A4 Landscape Camera Report PDF Sample" />
</p>

---

## Product Suite

| Module | Status | Key Capabilities |
| :--- | :--- | :--- |
| **Cam** | Live | Director's viewfinder with manufacturer-sourced sensor data covering **27 cinema cameras** across 7 brands (ARRI, Sony, RED, Blackmagic, Canon, Panasonic, DJI) in **180 recording modes** and **22 cinema lens series**, dual framelines, gyroscope lens calibration, and anamorphic squeeze calculation. |
| **Log** | Live | Multi-camera (A to Z) digital slate and camera report logger with haptic steppers, one-tap `PRINT` / `HOLD` / `NG` status, automatic clip naming, portable `.hongfilms` backups, and deterministic A4 landscape PDF and CSV daily camera reports for DIT handoff. |
| **Note** | In Development | Script supervisor continuity logging, scene breakdowns, and photo reference tracking linked directly to logged takes. |
| **Grade** | In Development | On-set `.CUBE` 3D LUT management, frame grabs, and look bible reference packages for post-production colorists. |

---

## Architecture Highlights

- **100% Offline-First Core:** Local SQLite persistence (OPFS on web PWA, native SQLite on iOS and Android) ensures uninterrupted operation in studios and remote locations with zero connectivity.
- **Deterministic DIT Handoff:** Client-side generation of ascending-sorted A4 landscape PDF camera reports, structured CSV logs, and portable `.hongfilms` project archives.
- **Cloud Sync Roadmap:** Multi-crew real-time synchronization, team permissions, and encrypted backup storage built for regional low-latency deployment across Southeast Asia.
- **Bilingual Interface:** Full Indonesian and English support aligned with regional commercial and feature film crew terminology.

---

## Founding Team

| Name | Role | Profile |
| :--- | :--- | :--- |
| **Shinosuke Alexander Swandjaya** | Founder (Product & Mobile Engineering) | [Portfolio](https://shinosukeas.netlify.app/) |
| **Muhammad Abel Abhinaya Riananto** | Co-Founder (Software Engineering & Film Ecosystem) | [@muhamadabel](https://github.com/muhamadabel) / [LinkedIn](https://www.linkedin.com/in/muhamadabel/) |
| **Hafidz Rizqullah Prasetya** | Co-Founder (Product Systems, Infrastructure & Business) | [@hafidzrizqullahprasetya](https://github.com/hafidzrizqullahprasetya) |

---

## Legal & Contact

- **Website:** [hongfilms.com](https://hongfilms.com)
- **About:** [hongfilms.com/en/about](https://hongfilms.com/en/about)
- **Privacy Policy:** [hongfilms.com/en/privacy](https://hongfilms.com/en/privacy)
- **Terms of Service:** [hongfilms.com/en/terms](https://hongfilms.com/en/terms)
- **Email:** `founder@hongfilms.com`

Copyright (c) 2026 HongFilms. All Rights Reserved. See [`LICENSE`](./LICENSE).
