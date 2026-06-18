# 🏃 KOMIFY

> AI-powered training companion that tells you what to train today — based on your goals, recent history, and how your body is recovering.

[![Status](https://img.shields.io/badge/status-MVP%20in%20development-yellow)](https://github.com/jairfonsecap/komify)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Frontend](https://img.shields.io/badge/frontend-Angular-DD0031?logo=angular)](https://angular.io)
[![Mobile](https://img.shields.io/badge/mobile-Kotlin%20Multiplatform-7F52FF?logo=kotlin)](https://kotlinlang.org/lp/multiplatform/)

---

## 🎯 The Problem

Most amateur athletes face the same daily question: **"What should I train today?"**

Existing platforms don't solve this:
- **Strava** shows what you already did.
- **TrainingPeaks** lets a coach plan your future — but requires paying a coach.
- **Garmin Connect** gives generic suggestions that ignore your goals.

The result: most athletes train based on how they feel that morning, missing optimal training opportunities or pushing through when they should be resting.

## 💡 The Solution

KOMIFY answers that single question every day:

1. You tell it how much time you have today (e.g., "45 minutes").
2. It pulls your latest data from your watch (workouts, sleep, HRV, resting HR).
3. It considers your active goals (race in 3 months + lose 5kg).
4. It returns a structured workout — or tells you to rest if your body needs it.
5. You can refine it in plain language ("make it easier", "I'd rather cycle than run").

Every recommendation includes a clear explanation of **why** — because trust matters when an AI is telling you how to train.

---

## ✨ Key Features

- 🤖 **Daily AI recommendations** based on time available, goals, and physiological state
- ⌚ **Automatic sync** with Garmin, Apple Watch, and Huawei via OAuth (Polar, Suunto, Coros coming later)
- 🎯 **Multiple parallel goals** — train for a marathon while losing weight, the system balances both
- 😴 **Fatigue detection** — recommends rest when HRV, sleep, or resting HR indicate overtraining risk
- 💬 **Conversational refinement** — adjust recommendations in natural language
- 📊 **History and progress comparison** — see how you've evolved over time
- 🔍 **Transparent AI** — every recommendation explains its reasoning in plain language

---

## 🛠️ Tech Stack

### Frontend
- **Web:** Angular
- **Mobile:** Kotlin Multiplatform (planned for v2)

### Backend
- REST API with OpenAPI 3.0 specification
- OAuth 2.0 integrations with wearable providers
- LLM integration for recommendation generation

### Infrastructure
- Docker-based deployment
- Self-hosted on VPS for cost control during early stage
- HTTPS with TLS 1.3+ across all communications

---

## 📐 Architecture Overview

┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│  Wearable   │─────▶│   Wearable   │─────▶│   KOMIFY    │
│   (Garmin,  │OAuth │     APIs     │      │   Backend   │
│ Apple Watch)│      │              │      │             │
└─────────────┘      └──────────────┘      └──────┬──────┘
│
┌────────┴────────┐
▼                 ▼
┌──────────┐      ┌──────────┐
│   LLM    │      │ Database │
│ Provider │      │          │
└──────────┘      └──────────┘
▲
│
┌─────┴─────┐
│  Angular  │
│  Web App  │
└───────────┘

---

## 🚧 Project Status

This project is currently in **MVP development**. It is part of a software engineering academic project and is being built iteratively based on user research conducted with 18 amateur and semi-professional athletes.

### Roadmap

- [x] User research and requirements gathering
- [x] User stories definition (20 stories across 6 epics)
- [x] Requirements specification document
- [ ] Backend API implementation
- [ ] Garmin OAuth integration
- [ ] LLM recommendation engine
- [ ] Angular web app
- [ ] Beta testing with research participants
- [ ] Apple Watch integration
- [ ] Huawei integration
- [ ] Kotlin Multiplatform mobile app

---

## 🔬 Research Findings

A survey of 18 athletes informed the product decisions. Key findings:

- **94.4%** would value daily training recommendations based on personal history
- **83.3%** see strong value in time-availability as the primary input
- **89%** of those who'd accept AI recommendations want clear explanations of the reasoning
- **66.7%** want to manage multiple goals in parallel — no current platform supports this well
- **72%** of respondents practice cycling (vs 39% running) — shifted MVP priorities accordingly

Full analysis available in the project documentation.

---

## 📂 Project Structure

komify/
├── docs/              # Requirements specs, user stories, research
├── backend/           # API server and integrations
├── frontend-web/      # Angular application
├── mobile/            # Kotlin Multiplatform (future)
└── infrastructure/    # Docker, deployment configs

---

## 🤝 Contributing

This is currently a solo academic project, but feedback is always welcome. If you're an athlete who uses a sports watch and wants to share thoughts on what would make this useful for you, feel free to open an issue.

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 👤 Author

**Héctor Jair Fonseca Pinto**

Freelance software developer based in Colombia. Building KOMIFY as part of the *Análisis y Desarrollo de Software* program at SENA.

- GitHub: [@JairFonsecaP](https://github.com/JairFonsecaP)
- LinkedIn: [hectorfonsecap](https://linkedin.com/in/hectorfonsecap)

---

## 🙏 Acknowledgments

- The 18 athletes who took time to answer the research survey
- SENA — for the academic framework that made this project possible
- The open source community behind Angular, Kotlin Multiplatform, and Docker

---

*Built with ☕ and a lot of cycling sessions in Bogotá.*
