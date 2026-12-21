# KIC-Korean-In-Context

**KIC · Korean in Context**: learn polite Korean in real situations. It has 36 short lessons, 10,594 words with native-speaker recordings, Hangul tracing, practice exercises and word checkpoints.

This repository hosts the ready-to-use web app. Open it at **https://suiiigihub07.github.io/KIC-Korean-In-Context/**

## Install

**iPhone / iPad (Safari)**
1. Open the link above in **Safari**.
2. Tap **Share** (the square with an arrow) → **Add to Home Screen** → **Add**.
3. Open **KIC** from your Home Screen. It runs full screen, like an app.

**Android**
- Use the same link in Chrome → menu ⋮ → **Add to Home screen** / **Install app**, or
- install the Android app (APK) that the project team shares.

Your progress (lessons, remembered words, checkpoints, streak) stays on your device in the browser's storage. Nothing is sent to a server, and there is no sign-up or tracking.

## Project

DEU Global Learning Showcase 2026 · Software Engineering
B K Suraj, Khand Thakuri Shraddha · Department of Intelligence Computing, Dong-Eui University
Advisor: Prof. Hamdi Abdurhman Ahmed

Built with Flutter. Data is stored locally with SQLite (drift, compiled to WebAssembly in the browser).

## Credits and licenses

- **Vocabulary and native-speaker recordings:** 한국어기초사전 (Basic Korean Dictionary), National Institute of Korean Language, https://krdict.korean.go.kr, licensed under [CC BY-SA 2.0 KR](https://creativecommons.org/licenses/by-sa/2.0/kr/). KIC selected and grouped the words and shortened the English. The recordings were trimmed, volume-normalized and compressed to AAC (`assets/assets/audio/`). These adapted recordings and word data are shared under the same license.
- **Font:** "KIC Sans" is a subset of Pretendard by Kil Hyung-jin, renamed as the [SIL Open Font License 1.1](https://github.com/orioncactus/pretendard/blob/main/LICENSE) requires for modified versions (Reserved Font Name: Pretendard). See `assets/assets/fonts/OFL.txt`.
- **Software libraries:** see `assets/NOTICES` for the Flutter and package licenses.
