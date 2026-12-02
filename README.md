# Hi, I'm Emad Abouelsaad

Computer Science (Cloud Computing) student at Akademia WSB, based in Poland. I build IoT, cloud, mobile and web projects, and I'm looking for IT support and cloud roles in Poland.

## What I work with

- **Languages:** Python, JavaScript, TypeScript, Dart, C++ (Arduino), Kotlin, SQL, Bash, PowerShell
- **Web and mobile:** React.js, Node.js, Express, Socket.IO (real-time), Flask, Vite, Chart.js, PWA (service workers, offline-first, installable), IndexedDB (Dexie.js), Flutter, React Native (Expo), Jetpack Compose
- **Cloud and backend:** Firebase (Firestore, Realtime Database, Authentication, Cloud Functions, Security Rules, Emulator Suite, Hosting), Azure (VMs, App Service, Functions, Cosmos DB, Data Factory), Netlify Functions (serverless), AWS basics
- **IoT and embedded:** ESP8266, sensors, relays, I2C
- **DevOps and testing:** AI-assisted development (Claude Code), Git and GitHub, GitHub Actions (CI/CD), Docker, Firebase Emulator Suite, Security Rules tests, Flutter tests, Playwright, Vitest, pytest
- **Systems and networking:** Linux, Active Directory, Azure AD, Cisco IOS, Packet Tracer, IPv4 and IPv6 addressing and subnetting, VLANs, OSPF, ACLs, switch and router security
- **Data and ML:** Pandas, Scikit-learn, Matplotlib, PostgreSQL
- **LLM serving:** OpenVINO Model Server, vLLM, inference benchmarking (TTFT, TPOT, throughput)

## Featured projects

**[Smart Greenhouse System](https://github.com/Emad-Abouelsaad/smart-greenhouse-iot)** - my bachelor thesis project.
An IoT platform that monitors temperature, humidity, soil moisture, light and air quality, and controls a fan, a water pump and LED grow lights, manually or automatically.

- ESP8266 firmware in C++ with offline automation and pump safety limits
- Firebase backend: Realtime Database with security rules, Authentication, scheduled and event-driven Cloud Functions
- React dashboard with live charts, alerts, history and CSV export
- 65 automated tests (Vitest, pytest, Playwright), GitHub Actions CI (including the firmware build) and Docker deployment

**[Bouncr](https://github.com/Emad-Abouelsaad/bouncr)** - the digital bouncer for student events.
A Flutter and Firebase app where student clubs publish events and attendees get server-signed QR tickets that are checked at the door: no fake tickets, no double entry, no overbooking.

- Cloud Functions in TypeScript issue HMAC-signed tickets; optimistic concurrency control means 40 simultaneous RSVPs for 5 seats always give exactly 5 tickets
- Firestore Security Rules: owner-only edits and tickets read-only for clients, proven by 21 emulator tests
- Organiser door scanner with the camera, one-time check-in, offline-first saving
- 74 automated tests on the Firebase Emulator Suite, GitHub Actions CI, protected main branch and reviewed pull requests

**7amed Family Screw** - a real-time multiplayer card game for my family and friends (private repo).
An online Skrew-style card game played from any phone over a link, by 2 to 6 players across Egypt, the Gulf and Europe on iPhone and Android.
I designed the game, its rules, screens and every detail of the experience, and built it with AI-assisted development over many iterations of play-testing and feedback.

- Server-authoritative game engine in TypeScript: hidden cards never leave the server, every move is validated, and each player only receives their own view of the table
- Real-time multiplayer with Node.js and Socket.IO: 4-letter room codes and share links, reconnection to the same seat, turn timers, bots, and auto-play for players who go AFK
- React + TypeScript client: card flights and flips with the Web Animations API, sound design with Web Audio, Arabic RTL and English, mobile-first layout tested on many screen sizes without scrolling
- Media reactions: 29 stickers and 31 short video clips with sound, compressed for mobile data (about 200 KB each), prefetched in the background, rate-limited per player and placed so they never cover the cards
- Security hardening: character-only join, same-origin sockets, room-code guessing limit, rate limits, Content Security Policy and security headers, dev servers bound to localhost
- Installable PWA with its own icon, 85 automated Vitest tests (rules engine, rooms, reconnection, bots, security), 85+ commits and about 8,000 lines of TypeScript

## Other projects

**Cloud**
- **[LLM Inference Benchmark](https://github.com/Emad-Abouelsaad/llm-inference-benchmark):** runs an LLM in Docker with OpenVINO Model Server (CPU) or vLLM (GPU), measures time to first token and throughput under concurrent load with async Python, stores every run in PostgreSQL and runs weekly on GitHub Actions
- **[Azure App Service CI/CD](https://github.com/Emad-Abouelsaad/azure-app-service-nodejs-deploy):** Node.js REST API deployed to Azure App Service with a GitHub Actions pipeline and passwordless OIDC sign-in
- **[Flask REST API](https://github.com/Emad-Abouelsaad/flask-rest-api):** Python API ready for PaaS deployment with Gunicorn, health check, pytest tests and GitHub Actions CI
- **[Serverless function](https://github.com/Emad-Abouelsaad/serverless-netlify-function):** Node.js Netlify Function (AWS Lambda) called from a static web page
- **[Cloud static website](https://github.com/Emad-Abouelsaad/cloud-static-website):** static site with continuous deployment from GitHub
- **Azure cloud labs:** IaaS, PaaS and serverless deployments, Cosmos DB, Data Factory pipelines

**Apps and data**
- **[AutoLog](https://github.com/Emad-Abouelsaad/autolog) ([live app](https://emad-abouelsaad.github.io/autolog/)):** offline-first PWA for car service history, document expiry dates and running costs, with reminders by date and by km. React, TypeScript and IndexedDB (Dexie.js), multi-store transactions, 23 Vitest tests and automatic deployment to GitHub Pages with GitHub Actions
- **[Study Room Booking App](https://github.com/Emad-Abouelsaad/study-room-booking-app):** Android app in Kotlin and Jetpack Compose with Firebase Authentication, Firestore and real-time room status
- **[React Native mobile labs](https://github.com/Emad-Abouelsaad/react-native-mobile-labs):** two Expo apps using REST APIs, GPS location, live weather and nearby places
- **[Titanic survival prediction](https://github.com/Emad-Abouelsaad/titanic-survival-prediction):** Python, Pandas and Scikit-learn, 81% accuracy
- **[Python programming labs](https://github.com/Emad-Abouelsaad/python-fundamentals-labs):** 48 exercises from data types to functional programming

**Networking**
- **Corporate network:** two-site enterprise network in Cisco Packet Tracer with VLANs, OSPF, ACLs and a GRE VPN

## Certifications and courses

Credential IDs and verification links are on my [LinkedIn profile](https://www.linkedin.com/in/emad-abouelsaad/details/certifications/).

**Cisco Networking Academy**
- CCNA: Introduction to Networks (Nov 2026)
- Network Support and Security (Sep 2026)
- Network Addressing and Basic Troubleshooting (Sep 2026)
- Networking Devices and Initial Configuration (May 2026)
- Networking Basics (May 2026)
- Getting Started with Cisco Packet Tracer (May 2026)

**Cloud, Linux and DevOps** (Coursera and DolfinED)
- Git and GitHub Mastery (Jan 2026)
- AWS Core Services Introduction (Oct 2025)
- Linux Bootcamp (Oct 2025)
- Preparing for DP-900: Microsoft Azure Data Fundamentals, Microsoft course on Coursera (Jun 2025)
- IT, Cloud, TCP/IP and DevOps Fundamentals (May 2025)

## Contact

- LinkedIn: [linkedin.com/in/emad-abouelsaad](https://www.linkedin.com/in/emad-abouelsaad)
- Email: emadabouelsaad.pro@gmail.com
