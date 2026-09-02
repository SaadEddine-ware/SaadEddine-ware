<div align="center">

# Hey, I'm SaadEddine 👋

**Systems programmer. Full-stack builder. Education technology enthusiast.**

I build tools that solve real problems — from C++ plugin architectures to production SaaS platforms.
Every project in my profile is something I actually built and use.

[![GitHub](https://img.shields.io/badge/-SaadEddine--ware-181717?style=for-the-badge&logo=github)](https://github.com/SaadEddine-ware)
[![Email](https://img.shields.io/badge/-akuma0bot1@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:akuma0bot1@gmail.com)

</div>

---

## What I Build

```
Systems Programming    →  C++20 plugin architectures, custom type systems, dynamic loaders
Backend Engineering    →  FastAPI, PostgreSQL, multi-tenant SaaS, JWT auth, event-driven design
Frontend & Mobile      →  React 19, TypeScript, React Native, Expo, TailwindCSS
CLI Tools              →  SBOM scanners, code analyzers, terminal UIs with half-block Unicode art
Education Technology   →  Animated video generation, AI-powered search, desktop learning tools
```

---

## Featured Projects

### AlBab — C++20 Plugin-Based Academic Workspace
> A desktop application built from scratch with 10 plugins, a custom type system, Shunting-Yard expression parser, 3D surface rendering with painter's algorithm, and multi-provider AI search. No borrowed abstractions.

![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white)
![Qt6](https://img.shields.io/badge/Qt6-Widgets-41CD52?logo=qt&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3-003B57?logo=sqlite&logoColor=white)

<details>
<summary>What's inside</summary>

- **Custom plugin loader** — C ABI (`dlopen`/`LoadLibrary`) with `create_plugin`/`destroy_plugin` function pointers
- **Shunting-Yard parser** — Dijkstra's algorithm for infix → RPN conversion with 22 math functions
- **3D renderer** — Painter's algorithm for depth-sorted surface plots without a Z-buffer
- **AI search** — 7 providers with auto-fallback chain (DuckDuckGo → Ollama → OpenAI)
- **Dynamic type system** — `std::any`-based type erasure with runtime reflection
- **i18n** — English + Arabic with fallback chains

</details>

---

### MainPixel — Production SaaS School Platform
> Multi-tenant school management system deployed on production infrastructure with real students, real grades, and real classrooms. 5 components, 19 models, 19 API routes.

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=flat&logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-4169E1?style=flat&logo=postgresql&logoColor=white)

<details>
<summary>Architecture</summary>

- **Backend** — FastAPI + SQLAlchemy async + PostgreSQL 16 + Redis 7
- **Web** — React 19 + TypeScript + Vite 8 + TailwindCSS 4
- **Mobile** — React Native 0.86 + Expo 57
- **Desktop** — 2 CustomTkinter apps (Admin + Teacher) with AES-GCM encrypted TCP protocol
- **Multi-tenancy** — `school_id` UUID FK on every table, middleware-enforced isolation
- **Moroccan curriculum** — Pre-seeded Primary, Middle, and 18 Lycee branches

</details>

---

### pdf2video — PDF to Animated Video Converter
> Extract text from PDFs, generate Manim animation code, render production-quality MP4 videos. Supports scanned PDFs via Tesseract OCR.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Manim](https://img.shields.io/badge/Manim-0.18+-purple)
![MIT](https://img.shields.io/badge/License-MIT-green)

<details>
<summary>Pipeline</summary>

1. **Extract** — pdfplumber for digital PDFs, PyMuPDF + Tesseract for scanned docs
2. **Generate** — Produces standalone Manim .py files with title, bullet, and summary scenes
3. **Render** — Manim renders scenes individually, ffmpeg concatenates into H.264 MP4

Quality presets: `ql` (480p15) → `qm` (720p30) → `qh` (1080p60) → `qk` (4K60)

</details>

---

### Vulnledger — SBOM Vulnerability Scanner
> Zero-database vulnerability scanner. Generates CycloneDX SBOMs via Syft, queries OSV.dev live across 20+ ecosystems. Terminal UI with half-block Unicode art.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![AGPL](https://img.shields.io/badge/License-AGPL--3.0-blue)
![OSV](https://img.shields.io/badge/Powered_by-OSV.dev-ff6d00)

---

## More Projects

| Project | What It Does | Tech |
|---------|-------------|------|
| **[Offline-AI-code-reviewer](https://github.com/SaadEddine-ware/Offline-AI-code-reviewer)** | Static code review — regex + AST analysis, no cloud, no API keys | Python, AST |
| **[Reverse-Turing-test](https://github.com/SaadEddine-ware/Reverse-Turing-test)** | Scores code on how likely it is AI-generated. Challenge mode included | Python |
| **[Git-graveyard](https://github.com/SaadEddine-ware/Git-graveyard)** | Finds abandoned branches, dead code, stashes, reverts in any git repo | Python |
| **[GitHub-profile-RTS-game](https://github.com/SaadEddine-ware/GitHub-profile-RTS-game)** | Terminal RTS game using your GitHub repos as buildings | Python, curses |
| **[Mind-reading-terminal](https://github.com/SaadEddine-ware/Mind-reading-terminal)** | N-gram command predictor trained on your shell history | Python |
| **[One-file-everything](https://github.com/SaadEddine-ware/One-file-everything)** | DB + web server + frontend + debugger in one .py file, zero deps | Python |
| **[Self-deleting-code-editor](https://github.com/SaadEddine-ware/Self-deleting-code-editor)** | Terminal editor where text decays from the left. Keep typing or lose it | Python, curses |
| **[Bug-Oracle](https://github.com/SaadEddine-ware/Bug-Oracle)** | Dramatic fortune-teller that "predicts" bugs with theatrical flair | Python |
| **[Procrastination-Simulator](https://github.com/SaadEddine-ware/Procrastination-Simulator)** | Fake productivity simulator with animated progress bars | Python |
| **[uigen](https://github.com/SaadEddine-ware/uigen)** | Write UI logic once, deploy anywhere — generates HTML, React, Flask, Django | Python |

---

## Tech Stack

<div align="center">

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=for-the-badge)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white&style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black&style=for-the-badge)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=for-the-badge)
![SQL](https://img.shields.io/badge/SQL-4169E1?logo=postgresql&logoColor=white&style=for-the-badge)

**Frameworks & Tools**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white&style=for-the-badge)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black&style=for-the-badge)
![Qt6](https://img.shields.io/badge/Qt6-41CD52?logo=qt&logoColor=white&style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=for-the-badge)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white&style=for-the-badge)

</div>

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
