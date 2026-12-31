<p align="right"><b>English</b> | <a href="README.kr.md">한국어</a></p>

<p align="center">
  <img src="assets/app-icon.png" width="96" alt="ReMe app icon" />
</p>

<h1 align="center">ReMe</h1>

<p align="center">
  <b>A diet planner for meals, exercise, water and weight in one place</b>
</p>

<p align="center">
  <a href="https://hello-reme.web.app"><b>▶ Open the app</b></a> ·
  <a href="https://yejiyeo.github.io/reme-showcase/assets/guide-ko.mp4"><b>User guide video (Korean)</b></a>
</p>

<p align="center">
  <a href="https://yejiyeo.github.io/reme-showcase/assets/guide-ko.mp4"><img src="assets/guide-ko.png" width="560" alt="Watch the ReMe user guide video" /></a>
</p>

---

## At a glance

| | |
|---|---|
| **Period** | Since Oct 29, 2026, still improving (solo) |
| **Type** | Personal portfolio project · planning, design, development and deployment |
| **Platforms** | Web app (PWA), installable from desktop and mobile browsers |
| **Stack** | Flutter Web · Dart · Provider · Firebase Auth / Firestore · WebCrypto · Cloudflare Workers · Google Gemini |
| **Source code** | Private repository. Review access is available on request. |

## What it is

Diet programs are hard to follow because what you can eat, and when, changes every week.
Set a start date, and ReMe shows **which week you are in and what to eat when**, and gathers the day's records on one screen.

It runs from a 4-week reset to 4 weeks of maintenance and then everyday care. The example schedule can be edited freely.

| <img src="assets/today.png" width="180" alt="Today"/> | <img src="assets/records.png" width="180" alt="Daily records"/> | <img src="assets/fridge.png" width="180" alt="Fridge ingredients"/> | <img src="assets/fridge-result.png" width="180" alt="Suggestions"/> | <img src="assets/voice.png" width="180" alt="Talk with AI"/> |
|:---:|:---:|:---:|:---:|:---:|
| Today | Daily records | Fridge ingredients | Suggestions | Talk with AI |

<sub>Screens made with sample data, including the fridge suggestions. Shown in Korean; the app also runs in English.</sub>

## Features

| Feature | Description |
|---|---|
| **Week-by-week guide** | Shows the current phase and meal timetable from your start date. |
| **Daily records** | Log meals, exercise, water and weight. The 24-hour fast and period calendar are optional. |
| **Fridge photo analysis** | Upload a photo and AI recognises the ingredients, then suggests groceries to buy and meals you can make. |
| **Talk with AI** | Say "I had a glass of water" and it is logged. Mistakes can be undone. |
| **Scheduled reminders** | Meal and water reminders arrive even when the app is closed. |
| **Korean and English** | Switch in Settings → Language. The whole app changes in place, reminders included; the first visit follows the browser language. |

## What I cared about

- **Health records encrypted whole** — not just the values but the type and date of each record are encrypted on the device with AES-256-GCM. Document names are made with HMAC, so the server's data alone doesn't show what was recorded for which day. The time of saving and the number of records remain visible to the server.
- **Separate consent for sensitive data** — period records, for example, ask for their own consent.
- **A minimal reminder server** — a free Cloudflare Workers cron sends the scheduled web pushes. It holds only the times and kinds of reminders, never health records.
- **Photos are not stored** — they are resized, stripped of EXIF data such as location, and used only for the analysis. They pass through a server to Google Gemini without being kept there, and the screen says so before you upload.
- **No health promises** — ReMe is not a medical device and guarantees no results. It is for adults, who confirm the precautions before starting.

## How it fits together

```mermaid
flowchart LR
  U[Screens] --> D[Domain rules<br/>pure Dart]
  U --> C[Encryption on the device]
  C -->|ciphertext| F[(Firestore)]
  U -->|reminder times and kinds| F
  W[Cloudflare Workers cron] --> F
  W -->|web push| P[Your device]
  U <-->|voice, photo analysis| G[Google Gemini]
```

## Try it

- **Web:** https://hello-reme.web.app (sign in with a Google account; choose English in Settings → Language)
- **AI features (voice, fridge photos):** need an access code. Please get in touch. Voice chat answers in the app's language; fridge suggestions are in Korean for now.
- **Source code access:** please get in touch.

## Contact

Yeji Yeo · yejiyeo@gmail.com
