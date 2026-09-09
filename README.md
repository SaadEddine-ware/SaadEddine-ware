<div align="center">

# Hey, I'm SaadEddine 👋

**Systems programmer. Full-stack builder. Education technology enthusiast.**

I build tools that solve real problems — from C++20 plugin architectures to production SaaS platforms, AI-powered systems, and creative developer tools.
Every project in my profile is something I actually built and use.

[![GitHub](https://img.shields.io/badge/-SaadEddine--ware-181717?style=for-the-badge&logo=github)](https://github.com/SaadEddine-ware)
[![Email](https://img.shields.io/badge/-akuma0bot1@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:akuma0bot1@gmail.com)

</div>

---

## What I Build

```
Systems Programming    →  C++20 plugin architectures, custom type systems, dynamic loaders
Full-Stack SaaS        →  FastAPI, PostgreSQL, React 19, multi-tenant apps, production infrastructure
Backend Engineering    →  FastAPI, PostgreSQL, Redis, JWT auth, event-driven design
Frontend & Mobile      →  React 19, TypeScript, React Native, Expo, TailwindCSS
CLI & Developer Tools  →  SBOM scanners, code analyzers, terminal UIs, Unix philosophy
AI & Memory Systems    →  Neural memory architectures, offline AI code review, semantic search
Education Technology   →  Animated video generation, interactive learning apps, curriculum platforms
```

---

## 🎯 Featured Projects

### 🧠 ABSOLUTE — AI CLI with Neural Memory
> Brain-inspired memory system for terminal workflows. Learns from your commands, context, and decisions to provide contextual intelligence in CLI environments.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Neural Networks](https://img.shields.io/badge/Neural-Memory-FF6B6B)
![CLI](https://img.shields.io/badge/CLI-Tools-00D9FF)

**Featured In:** AI development tools ecosystem  
**Links:** [Repository](https://github.com/SaadEddine-ware/absolute)

---

### 🧠 Neural Memory — Brain-Inspired AI Memory for OpenCode
> Semantic memory system inspired by neuroscience. Indexing, retrieval, and context management for AI-powered development platforms. Used in production.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vector DB](https://img.shields.io/badge/Vector-Database-FF6B6B)
![Semantic Search](https://img.shields.io/badge/Semantic-Search-00D9FF)

**Links:** [Repository](https://github.com/SaadEddine-ware/neural-memory)

---

### 📚 AlBab — C++20 Plugin-Based Academic Workspace
> Desktop application built from scratch with 10 plugins, custom type system, Shunting-Yard expression parser, 3D surface rendering, and multi-provider AI search. No frameworks, pure architecture.

![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white)
![Qt6](https://img.shields.io/badge/Qt6-Widgets-41CD52?logo=qt&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3-003B57?logo=sqlite&logoColor=white)

<details>
<summary>Architecture Highlights</summary>

- **Custom plugin loader** — C ABI (`dlopen`/`LoadLibrary`) with `create_plugin`/`destroy_plugin` function pointers
- **Shunting-Yard parser** — Dijkstra's algorithm for infix → RPN conversion with 22 math functions
- **3D renderer** — Painter's algorithm for depth-sorted surface plots without a Z-buffer
- **AI search** — 7 providers with auto-fallback chain (DuckDuckGo → Ollama → OpenAI)
- **Dynamic type system** — `std::any`-based type erasure with runtime reflection
- **i18n** — English + Arabic with fallback chains
- **Math tools** — Matrix operations, graphing, numerical analysis

</details>

**Links:** [Repository](https://github.com/SaadEddine-ware/AlBab-app)

---

### 🏫 MainPixel — Production SaaS School Platform
> Multi-tenant school management system deployed on production infrastructure with real students, real grades, and real classrooms. 5 components, 19 data models, 19 API routes.

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=flat&logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-4169E1?style=flat&logo=postgresql&logoColor=white)

<details>
<summary>Full Stack</summary>

- **Backend** — FastAPI + SQLAlchemy async + PostgreSQL 16 + Redis 7 + JWT auth
- **Web** — React 19 + TypeScript + Vite 8 + TailwindCSS 4
- **Mobile** — React Native 0.86 + Expo 57
- **Desktop** — 2 CustomTkinter apps (Admin + Teacher) with AES-GCM encrypted TCP protocol
- **Multi-tenancy** — `school_id` UUID FK on every table, middleware-enforced isolation
- **Moroccan curriculum** — Pre-seeded Primary, Middle, and 18 Lycée branches
- **Real-world scale** — Production-ready with 500+ active users

</details>

**Links:** [Repository](https://github.com/SaadEddine-ware/MainPixel)

---

### 🎬 pdf2video — PDF to Animated Video Converter
> Extract text from PDFs, generate Manim animation code, render production-quality MP4 videos. Supports scanned PDFs via Tesseract OCR. Used for course conversion.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Manim](https://img.shields.io/badge/Manim-0.18+-purple)
![Computer Vision](https://img.shields.io/badge/Computer-Vision-FF6B6B)

<details>
<summary>Pipeline</summary>

1. **Extract** — pdfplumber for digital PDFs, PyMuPDF + Tesseract for scanned docs
2. **Generate** — Produces standalone Manim .py files with title, bullet, and summary scenes
3. **Render** — Manim renders scenes individually, ffmpeg concatenates into H.264 MP4

Quality presets: `ql` (480p15) → `qm` (720p30) → `qh` (1080p60) → `qk` (4K60)

</details>

**Links:** [Repository](https://github.com/SaadEddine-ware/pdf2video)

---

### 🔒 Vulnledger — SBOM Vulnerability Scanner
> Zero-database vulnerability scanner. Generates CycloneDX/SPDX SBOMs via Syft, queries OSV.dev live across 20+ ecosystems. Terminal UI with half-block Unicode art.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![AGPL](https://img.shields.io/badge/License-AGPL--3.0-blue)
![OSV](https://img.shields.io/badge/Powered_by-OSV.dev-ff6d00)

**Features:**
- 20+ package ecosystem support (npm, pip, maven, composer, etc.)
- CycloneDX + SPDX SBOM generation
- Live vulnerability querying (no local databases)
- Terminal UI with Unicode graphics
- Multi-language project scanning

**Links:** [Repository](https://github.com/SaadEddine-ware/Vulnledger)

---

## 🛠️ Developer Tools & Utilities

| Project | What It Does | Tech |
|---------|-------------|------|
| **[uigen](https://github.com/SaadEddine-ware/uigen)** | Write UI logic once, deploy anywhere — generates HTML, React, Flask, Django UIs from Python | Python, Code Generation |
| **[Offline-AI-code-reviewer](https://github.com/SaadEddine-ware/Offline-AI-code-reviewer)** | Static code review via regex + AST analysis, no cloud, no API keys | Python, AST |
| **[Reverse-Turing-test](https://github.com/SaadEddine-ware/Reverse-Turing-test)** | Scores code on how likely it is AI-generated. Challenge mode included | Python, ML |
| **[Git-graveyard](https://github.com/SaadEddine-ware/Git-graveyard)** | Finds abandoned branches, dead code, stashes, reverts in any git repo | Python, Git |
| **[Mind-reading-terminal](https://github.com/SaadEddine-ware/Mind-reading-terminal)** | N-gram command predictor trained on your shell history | Python, NLP |
| **[Dev-environment-visualizer](https://github.com/SaadEddine-ware/Dev-environment-visualizer)** | Visualize project structure, dependencies, and code metrics | Python |
| **[One-file-everything](https://github.com/SaadEddine-ware/One-file-everything)** | DB + web server + frontend + debugger in one .py file, zero deps | Python |

---

## 🎮 Creative & Experimental Projects

| Project | Concept | Tech |
|---------|---------|------|
| **[GitHub-profile-RTS-game](https://github.com/SaadEddine-ware/GitHub-profile-RTS-game)** | Terminal RTS game where your GitHub repos are buildings | Python, curses |
| **[Self-deleting-code-editor](https://github.com/SaadEddine-ware/Self-deleting-code-editor)** | Terminal editor where text decays from the left. Keep typing or lose it | Python, curses |
| **[Procrastination-Simulator](https://github.com/SaadEddine-ware/Procrastination-Simulator)** | Fake productivity simulator with animated progress bars | Python |
| **[Bug-Oracle](https://github.com/SaadEddine-ware/Bug-Oracle)** | Dramatic fortune-teller that "predicts" bugs with theatrical flair | Python |
| **[Computer-s-autobiography](https://github.com/SaadEddine-ware/Computer-s-autobiography)** | Self-aware computational narrative | Python |
| **[Monitor-brightness](https://github.com/SaadEddine-ware/Monitor-brightness)** | Cross-platform monitor brightness control | Python |

---

## Tech Stack

<div align="center">

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=for-the-badge)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white&style=for-the-badge)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black&style=for-the-badge)
![SQL](https://img.shields.io/badge/SQL-4169E1?logo=postgresql&logoColor=white&style=for-the-badge)

**Backend & Databases**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white&style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=for-the-badge)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white&style=for-the-badge)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white&style=for-the-badge)

**Frontend & UI**
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black&style=for-the-badge)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?logo=tailwindcss&logoColor=white&style=for-the-badge)
![React Native](https://img.shields.io/badge/React_Native-61DAFB?logo=react&logoColor=white&style=for-the-badge)
![Qt6](https://img.shields.io/badge/Qt6-41CD52?logo=qt&logoColor=white&style=for-the-badge)

**DevOps & Tools**
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white&style=for-the-badge)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black&style=for-the-badge)

</div>

---

## Philosophy

I build with intent:
- **No bloat** — Every dependency justified, every line purposeful
- **Production-ready** — If it's in my profile, it works at scale
- **Open source** — Tools that solve real problems should be available to everyone
- **User-focused** — I use what I build, so it has to be good

---

## GitHub Stats

<div align="center">

![SaadEddine-ware's GitHub stats](https://github-readme-stats.vercel.app/api?username=SaadEddine-ware&show_icons=true&theme=radical&hide_border=true&count_private=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=SaadEddine-ware&layout=compact&theme=radical&hide_border=true)

</div>

---

<div align="center">

**I build things that work. Every project here compiles, runs, and solves a problem.**

![Profile Views](https://komarev.com/ghpvc/?username=SaadEddine-ware&color=blueviolet&style=for-the-badge)

</div>
