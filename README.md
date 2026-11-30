![Header](https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=220&section=header&text=Saladi%20Vishnu%20Vardhan&fontSize=44&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Android%20Developer%20%7C%20IIIT%20Allahabad&descAlignY=60&descSize=18)

<p align="center">
  <img src="profile-pic.jpg" width="280" style="border-radius: 24px; border: 3px solid #3DDC84;" alt="Saladi Vishnu Vardhan" />
</p>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=24&pause=1000&color=3DDC84&center=true&vCenter=true&width=700&lines=Android+apps+that+actually+ship;Java+%7C+Kotlin+%7C+Camera2+%7C+Overlays;7+Android+apps+built%2C+signed+and+released;B.Tech+IT+%40+IIIT+Allahabad+%7C+CGPA+8.71;Code.+Ship.+Repeat.)](https://git.io/typing-svg)

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=iit2023271&color=blueviolet&style=flat-square&label=Profile+Views" alt="Profile views" />
  <a href="https://github.com/iit2023271"><img src="https://img.shields.io/github/followers/iit2023271?label=Follow&style=social" alt="GitHub followers" /></a>
  <img src="https://img.shields.io/badge/Focus-Android%20Development-3DDC84?style=flat-square" alt="Focus" />
</p>

## 👋 About Me

I'm a B.Tech Information Technology student at **IIIT Allahabad** (2023–present, CGPA **8.71/10**) and an **Android developer** who builds small, sharp, fully-working apps — **7 Android apps shipped so far**, each signed, versioned, and released with its own APK.

I like working close to the platform: foreground services, overlay windows, Camera2, exact alarms, virtual displays, WebView hybrids. Most of my apps are built **framework-only** — compiled with the raw `aapt2 → javac → d8 → zipalign → apksigner` pipeline, no Gradle magic — so I know exactly what goes into an APK. Offline-first and private by default: if an app doesn't need the internet, it doesn't ask for it.

- 🔭 Currently exploring **Android / SWE internships**
- 📱 Building **native Android apps in Java & Kotlin**
- 💡 I build to learn, and I learn by shipping
- 🎨 I also design — Adobe After Effects, Premiere Pro, Photoshop
- ⚡ Fun fact: I once rebuilt entire projects as **type-it-yourself books** so others can learn line by line

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Android%20Studio-3DDC84?style=for-the-badge&logo=androidstudio&logoColor=white" alt="Android Studio" />
  <img src="https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white" alt="Gradle" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
</p>

**Android:** Activities & Services · Foreground services · BroadcastReceivers · Overlay windows (`TYPE_APPLICATION_OVERLAY`) · Camera2 · Exact alarms & boot rescheduling · App widgets · Accessibility services · Virtual displays · WebView + JS bridges · SQLite · APK signing & release management
**CS Fundamentals:** Data Structures & Algorithms · OOP · DBMS · Operating Systems · Computer Networks

---

## 📱 Android Apps I've Shipped

### ⏰ [AlarmBoss](https://github.com/iit2023271/AlarmBoss)
A fast, fully-offline alarm app built for people with **hundreds of alarms**: search by time, label or day; alarms grouped into hour slots; toggle-or-create (never duplicates); 3 home-screen widgets (Quick, Clock, Schedule); system or device-music ringtones; visible snooze that survives reboots.
**Stack:** Java · SQLite · Exact alarms · App widgets · 100% offline

### 📷 [FloatCam](https://github.com/iit2023271/FloatCam)
A **floating live camera window** that stays on top of other apps — resizable (S/M/L/FULL), opacity from 10–100%, tap-through mode, and every window control switchable in-app. Preview only: it records, saves and uploads nothing.
**Stack:** Java · Camera2 · Overlay windows · Foreground service

### 🔍 [FastLens](https://github.com/iit2023271/FastLens)
**Visual search at the speed of a volume press** — the live camera frame is captured and searched with Google Lens, results overlaid on the camera. No API key needed; honest failure states with Retry.
**Stack:** Kotlin · CameraX · OkHttp · Lens upload

### 🖼️ [CoverPhoto Mask](https://github.com/iit2023271/CoverPhotoMask-)
Shows a chosen photo as a **full-screen overlay that lets every tap pass through** to the apps underneath — controlled from a notification, with shake / power-button / auto-off escapes and a fully customisable swipe trigger.
**Stack:** Java · Overlay windows · Accessibility service · Foreground service

### 🔤 [FullScreen Text](https://github.com/iit2023271/-FullScreenText)
Type a message and show it **huge, full-screen**, in any colour — say it without talking. Auto-fit text (binary-search font sizing), manual sizing, and slide presets you swipe through like a gallery.
**Stack:** Java + WebView · JS bridge · Zero permissions · 100% offline

### ⬛ [Black Screen Display](https://github.com/iit2023271/BlackScreenDisplay-)
A **cue/teleprompter-style** display: white text on pure black, one segment per tap, with font / words-per-tap / brightness controls and a hide button that vanishes the text to pure black.
**Stack:** Java + WebView · JS bridge · Zero permissions · 100% offline

### 🎮 RemoteBoss
Control your phone from your laptop while the **real screen stays locked** — an SMS trigger wakes a hidden virtual display, streams it to a laptop viewer, and sends your clicks back in.
**Stack:** Java · Virtual displays · Shizuku · Accessibility · Python viewer

---

## 🚀 Also Built

### 🧁 [Bakery Inventory & Self-Service Kiosk System](https://github.com/iit2023271/inventory-pos-system)
A full-stack MERN application with **25+ RESTful APIs** — a self-service kiosk for customers plus a powerful owner dashboard. Real-time stock, temporal price history, daily inventory snapshots, custom orders, profit reports, and customer management.
**Stack:** React 19 · Node.js · Express 5 · MongoDB · Cloudinary · JWT
🔗 **Live kiosk:** https://inventorysystem-silk.vercel.app/menu

### 🤖 [DocuMind — Agentic RAG Document Assistant](https://github.com/iit2023271/DOCQA)
A full-stack RAG-based document Q&A system with a **hand-written Reason–Act–Observe agent loop** (no framework). Self-correcting retrieval with LLM relevance grading and query rewriting, HNSW-indexed vector search, and grounded answers with citations.
**Stack:** Python · FastAPI · PostgreSQL + pgvector · React · OpenAI-compatible LLMs

### 🧑‍💻 [TaskWorker — Autonomous AI Task Worker](https://github.com/iit2023271/Taskworker)
An autonomous **ReAct agent** that reads a plain-English task, drives a real browser with Playwright, fills forms, verifies its own work with an independent checker, and asks a human before anything irreversible. Built for the CentrAlign AI Engineering Intern task — 11 steps, verified end-to-end, 23 tests passing.
**Stack:** Python · Playwright · ReAct agent · PDF/file/API tools

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-stats-extended.vercel.app/api?username=iit2023271&show_icons=true&theme=radical&hide_border=true" alt="GitHub Stats" />
</p>
<p align="center">
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=iit2023271&layout=compact&theme=radical&hide_border=true" alt="Top Languages" />
</p>

## 🐍 Watch My Contributions Get Eaten

<p align="center">
  <img src="https://raw.githubusercontent.com/iit2023271/IIT2023271/output/github-snake.svg" alt="Snake animation" />
</p>

---

## 📚 Experience

**Junior Researcher — IIIT Allahabad** *(May 2026 – July 2026, Prayagraj)*
Built **NeuroPlay**, a full-stack AI-assisted web platform for gamified autism therapy across 6 interactive modules (cognitive, motor, socio-emotional), integrating real-time facial emotion recognition and body pose estimation with TensorFlow.js and FaceAPI for adaptive feedback during live therapy sessions.

**College Placement Cell Executive — IIIT Allahabad**

---

## 🏆 Achievements

- **NTSE Stage-2 Scholar** — selected among the top 2,000 students nationwide out of over 1 million candidates.
- **Amazon ML Summer School 2026** — selected among the top 3,000 students nationwide out of over 1.3 lakh candidates.
- **JEE Main 2023 — AIR 8,786** among over 1 million candidates.
- **Class XII (CBSE) — 94.4%** · **Class X — 96.16%**

---

## 📫 Connect With Me

<p align="center">
  <a href="https://linkedin.com/in/saladi-vishnu-vardhan-23146628b"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:vishnuvardhan31536@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" /></a>
  <a href="https://github.com/iit2023271"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</p>

---

<p align="center">
  <i>Currently exploring Android / SWE internships. If you like what you see, let's talk.</i>
</p>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer)
