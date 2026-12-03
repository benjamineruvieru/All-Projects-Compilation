<h1 align="center">Benjamin Eruvieru — Project Compilation</h1>

<p align="center">
  Senior Mobile Engineer · React Native, iOS &amp; Android · native modules in Kotlin, Swift and C++
</p>

<p align="center">
  <a href="https://www.benjamineruvieru.com.ng">Portfolio</a> ·
  <a href="https://docs.benjamineruvieru.com">Library docs</a> ·
  <a href="https://www.linkedin.com/in/benjamineruvieru/">LinkedIn</a> ·
  <a href="https://github.com/benjamineruvieru">GitHub</a>
</p>

<p align="center">
  <img alt="React Native" src="https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white">
  <img alt="Swift" src="https://img.shields.io/badge/Swift-F05138?logo=swift&logoColor=white">
  <img alt="C++" src="https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white">
  <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white">
</p>

The apps, libraries and side projects I've built over 5+ years, in one place so you don't have to dig through my whole GitHub. Newest work is at the top.

## Contents

- [Open-source libraries](#open-source-libraries)
- [Recent projects](#recent-projects)
- [Professional work](#professional-work)
- [Earlier apps](#earlier-apps)
- [Client showcase](#client-showcase)

---

## Open-source libraries

5 React Native libraries, **1.27M+ npm downloads** in total.

| Library | What it does | Downloads |
|---|---|---|
| [react-native-type-animation](https://github.com/benjamineruvieru/react-native-type-animation) | Typewriter-style text animation component | [![npm](https://img.shields.io/npm/dt/react-native-type-animation?label=)](https://www.npmjs.com/package/react-native-type-animation) |
| [react-native-pdf-from-image](https://github.com/benjamineruvieru/react-native-pdf-from-image) | Builds a PDF from an array of images. TurboModule in Kotlin and Objective-C | [![npm](https://img.shields.io/npm/dt/react-native-pdf-from-image?label=)](https://www.npmjs.com/package/react-native-pdf-from-image) |
| [react-native-credentials-manager](https://github.com/benjamineruvieru/react-native-credentials-manager) | Passkeys, passwords, Google Sign-In and Sign in with Apple through Android Credential Manager and iOS AuthenticationServices | [![npm](https://img.shields.io/npm/dt/react-native-credentials-manager?label=)](https://www.npmjs.com/package/react-native-credentials-manager) |
| [rn-text-touch-highlight](https://github.com/benjamineruvieru/rn-text-touch-highlight) | Tap and drag to highlight text | [![npm](https://img.shields.io/npm/dt/rn-text-touch-highlight?label=)](https://www.npmjs.com/package/rn-text-touch-highlight) |
| [react-native-pushdown-alert](https://github.com/benjamineruvieru/react-native-pushdown-alert) | Customizable pushdown alert component | [![npm](https://img.shields.io/npm/dt/react-native-pushdown-alert?label=)](https://www.npmjs.com/package/react-native-pushdown-alert) |

---

## Recent projects

### LiveMic
**React Native · Kotlin · C++ · Oboe/AAudio · UDP · mDNS**

Turns a phone into a microphone for Android TV, with about 50 ms end-to-end latency.
- A native audio module on the phone captures 48 kHz PCM and sends a UDP packet every 5 ms.
- The Kotlin/C++ TV receiver plays it through an adaptive jitter buffer (7.5–60 ms) that grows when the network is uneven.
- The TV app never takes audio focus, so YouTube and other apps keep playing underneath your voice.
- Phones find the TV automatically over mDNS.

### SideQuest
**Next.js · Supabase (Postgres, Realtime) · PWA**

Invite-only group planning app: availability, date polls, voting and live presence.
- Row-level security on every table; writes go through checked database functions.
- 49 migrations, 40 database test files, and Playwright end-to-end tests on desktop, Pixel and iPhone.
- Web Push encryption (RFC 8291) written on `node:crypto` without a library.

### Eryon
**Next.js · Node.js · MongoDB · AWS · Gemini** · [eryon.com.ng](https://eryon.com.ng)

Instagram scheduling and automation SaaS, built alone across the dashboard, admin panel, API and landing page.
- Timed publishing of posts, reels and stories through EventBridge Scheduler, SQS and Lambda.
- Rule-based DM auto-replies, and Gemini-generated captions and hashtags.
- Team roles and billing.

### Party Games
**React Native · Android TV (react-native-tvos) · TCP**

A charades phone app with a TV companion. Phones pair with the TV over TCP using a small JSON message protocol, and new games plug into a shared registry.

### [Flicks](https://github.com/benjamineruvieru/Flicks)
**React Native 0.81 · FlashList · WatermelonDB · Reanimated 4**

Turns your camera roll into a TikTok-style vertical feed, with photo/video filters, favourites and native video playback.

### [Kicks Citi v2](https://github.com/benjamineruvieru/kicksciti)
**React Native · AWS Lambda · Next.js** · [kicksciti.com.ng](https://www.kicksciti.com.ng)

Full rewrite of my first app, a sneaker store: a React Native app, a serverless AWS backend (SAM, Lambda, API Gateway, S3, CloudFront, SES, EventBridge Scheduler) and a Next.js admin dashboard.

<img src="2.%20Kicks%20Citi%20Mobile%20App/IMG/longmockup.png" width="100%">

---

## Professional work

Company code is private, so this section describes the work without linking to it.

| Company | Product | Highlights |
|---|---|---|
| **OmniRetail** (2025 – now) | OmniReach Agent, a field-sales and distribution app used in Nigeria and Ghana | 670+ commits. Launched the Ghana market (country-specific payments and KYC rules), added idempotent orders, geo-fenced delivery, electronic proof of delivery, sales reporting and incentives. Also worked on MplifyDOS, one codebase that ships white-labelled distributor apps for several brands |
| **Zarttech** (2024 – 2025) | Joble and Jobpays, enterprise communication and expense apps | Multi-party WebRTC video through a mediasoup SFU, CallKit/VoIP push and Live Activities, offline-first sync on WatermelonDB (60% less server load), receipt OCR with ML Kit, Vision Camera and Gemini |
| **The Bulb Africa** (2024) | JobsPro, a marketplace for skilled professionals | Built from scratch; brought in Storybook and React Native Testing Library |
| **Tinkoko** (2022 – 2023) | Agricultural e-commerce | In-app audio and video calls between farmers and buyers, and FCM push notifications |

---

## Earlier apps

<details open>
<summary><b><a href="1.%20Xarp%20Spaces">Xarp Spaces</a></b>: peer-to-peer encrypted chat, file sharing and calls over WebRTC (<a href="https://apps.apple.com/app/xarp-spaces/id6444863755">App Store</a> · <a href="https://play.google.com/store/apps/details?id=com.xarpspaces.android">Play Store</a>)</summary>
<br>
<img src="1.%20Xarp%20Spaces/IMG/chat.gif" width="280">
</details>

<details>
<summary><b><a href="14.%20Strata">Strata EXC</a></b>: white-label fintech app builder, sole developer (<a href="https://apps.apple.com/ng/app/strata-exc-white-label-builder/id6443906668">App Store</a> · <a href="https://play.google.com/store/apps/details?id=com.strataexc">Play Store</a>)</summary>
</details>

<details>
<summary><b><a href="13.%20ChitChat">ChitChat</a></b>: a command-line chat app for developers (Python, Express, MongoDB, <code>pip install chitchatcli</code>)</summary>
<br>
<img src="https://user-images.githubusercontent.com/99836377/232632148-6f6a01d8-de42-43a2-a289-67fa2f1e234a.png" width="600">
</details>

<details>
<summary><b><a href="https://github.com/mRaydio/mRaydio-Mobile">mRaydio</a></b>: create and broadcast your own radio station from your phone</summary>
</details>

---

## Client showcase

Apps built for clients. Some are live and some never launched. Click a name for more screenshots.

<table>
  <tr>
    <td align="center"><a href="10.%20Nvestos"><b>Nvestos</b></a><br><img src="10.%20Nvestos/IMG/nvestohome.png" width="200"></td>
    <td align="center"><a href="12.%20Petal%20Rescue"><b>Petal Rescue</b></a><br><img src="12.%20Petal%20Rescue/IMG/flowers1.png" width="200"></td>
    <td align="center"><a href="3.%20Morizon"><b>Morizon</b></a><br><img src="3.%20Morizon/IMG/dashboard.png" width="200"></td>
    <td align="center"><a href="4.%20NYXEX%20Swap"><b>NYXEX Swap</b></a><br><img src="4.%20NYXEX%20Swap/IMG/swap.png" width="200"></td>
  </tr>
  <tr>
    <td align="center"><a href="5.%20Ledger%20Score%20Loan%20App"><b>Ledger Score</b></a><br><img src="5.%20Ledger%20Score%20Loan%20App/IMG/ledgerscore.png" width="200"></td>
    <td align="center"><a href="11.%20Lancio%20Carriera"><b>Lancio Carriera</b></a><br><img src="11.%20Lancio%20Carriera/IMG/jobsocial1.png" width="200"></td>
    <td align="center"><a href="7.%20Educura%20Mobile%20App"><b>Educura</b></a><br><img src="7.%20Educura%20Mobile%20App/IMG/educura.png" width="200"></td>
    <td align="center"><a href="6.%20Fricca%20Mobile%20App"><b>Fricaa</b></a><br><img src="6.%20Fricca%20Mobile%20App/IMG/fricaa.png" width="200"></td>
  </tr>
  <tr>
    <td align="center"><a href="8.%20Galb%20Logistics%20Mobile%20App"><b>Galb Logistics</b></a><br><img src="8.%20Galb%20Logistics%20Mobile%20App/IMG/galb.png" width="200"></td>
    <td align="center"><a href="9.%20Gigmoni%20Mobile%20App"><b>Gigmoni</b></a><br><img src="9.%20Gigmoni%20Mobile%20App/IMG/gigmoni.png" width="200"></td>
    <td align="center"><a href="2.%20Kicks%20Citi%20Mobile%20App"><b>Kicks Citi v1</b></a><br><img src="2.%20Kicks%20Citi%20Mobile%20App/IMG/kicksciti.png" width="200"></td>
    <td></td>
  </tr>
</table>

---

<p align="center">Open to remote roles and freelance work: reach me on <a href="https://www.linkedin.com/in/benjamineruvieru/">LinkedIn</a>.</p>
