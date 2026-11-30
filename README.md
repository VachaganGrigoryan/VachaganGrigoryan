# Hi, I'm Vachagan 👋

**Senior Software Developer @ EPAM Systems** · Backend & distributed systems · AI-native development · Yerevan, Armenia 🇦🇲

**Founder of [NeoSymbian](https://github.com/NeoSymbian)** · Open-source Symbian for modern hardware · Systems programming in C++ & Rust

[![Website](https://img.shields.io/badge/vachagan.dev-111?style=for-the-badge&logo=googlechrome&logoColor=white)](https://vachagan.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/vachagan-grigoryan/)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/VachaganGrigoryan)
[![Email](https://img.shields.io/badge/grigoryan@vachagan.dev-EA4335?style=for-the-badge&logo=maildotru&logoColor=white)](mailto:grigoryan@vachagan.dev)

## About Me
I'm **Vachagan Grigoryan**, a **Senior Software Developer** at **EPAM Systems**, based in **Yerevan, Armenia**. Since April 2026 I've been building backend services for healthcare platforms: Python and TypeScript services with REST and GraphQL APIs on AWS, built with an AI-native engineering workflow.

I have 7+ years of backend experience with Python and TypeScript, using FastAPI, Django, Strawberry GraphQL, NestJS, and Express.js, and hands-on work in Go and Rust. Before EPAM, I spent over three years at **Devico** on the **CTRL Wallet (XDEFI)** multichain wallet, building microservices, blockchain indexers, and Web3 infrastructure. Earlier work covers fintech, NFT marketplaces, and e-commerce. I care about clean architecture, automation, and performant, maintainable systems.

On the infrastructure side, I've designed and run environments on AWS and Azure, automated delivery with CI/CD, and managed containerized workloads with Docker and Kubernetes. I also run a fully self-hosted home lab. Outside work, I build native desktop and WebAssembly apps in Rust with egui, and I lead **NeoSymbian**, a systems project in C++ and Rust (see below).

AI-native development is central to how I work. I ship software through spec-driven workflows with Claude Code and other coding agents, write custom agent skills and rules that encode team conventions, integrate Model Context Protocol (MCP) servers, and build agentic and RAG systems with LangChain and LangGraph.

## 📱 NeoSymbian · Open-source Symbian for modern hardware
<a href="https://github.com/NeoSymbian"><img src="profile/assets/neosymbian-preview.png" alt="NeoSymbian UI design mockups: Phone, Contacts, Browser, Settings and the Armenian keyboard" /></a>
<p><sub>UI design mockups (v2) from the NeoSymbian design canvas.</sub></p>

**[NeoSymbian](https://github.com/NeoSymbian)** is a volunteer, non-commercial project I founded and maintain. It brings the open-source **Symbian^3 (EKA2)** code released in 2010 back to modern hardware. The first target is the **Google Pixel 3a XL**.

- **Kernel (C++):** the 2010 EKA2 kernel ported to **64-bit ARM (AArch64)**, running on all 8 cores of the real phone, with new drivers for the touchscreen, storage, modem and Wi-Fi.
- **User side:** the original 2010 Symbian user side runs unchanged in 32-bit mode, with the file server, the shell and the socket server.
- **Rust:** a Rust SDK for the Symbian user side ([e32-rs](https://github.com/NeoSymbian/e32-rs)) and a new touch UI server and apps in Rust and Slint ([neoui](https://github.com/NeoSymbian/neoui)).

What already works on the phone:
- It is installed and boots by itself, with A/B slots and a hash-checked system drive.
- **LTE calls** with two-way audio, SMS, and a Phone, Contacts and Messages app written in Rust.
- **Wi-Fi** with WPA2, and the internet through a Rust IP stack on smoltcp. Unchanged 2010 programs connect through the original socket API.
- A system keyboard in English, Armenian and Russian.

[Documentation](https://github.com/NeoSymbian/docs) · [Roadmap](https://github.com/NeoSymbian/docs/blob/main/roadmap.md) · [Kernel](https://github.com/NeoSymbian/kernel) · [Rust UI](https://github.com/NeoSymbian/neoui) · [Build system](https://github.com/NeoSymbian/build)

## 💼 Currently
- 🏥 **Senior Software Developer @ [EPAM Systems](https://www.epam.com)** (Apr 2026 – present), backend services for the healthcare domain
- 🐍 Python (FastAPI, Pydantic) and TypeScript services with **REST & GraphQL** APIs, running on **AWS**
- 🤖 **AI-native development**: coding agents, custom agent skills, MCP tooling, and LLM-powered features
- 📱 **Founder & maintainer of [NeoSymbian](https://github.com/NeoSymbian)**: Symbian on modern hardware, in C++ and Rust
- 🦀 Side projects: Rust desktop/WebAssembly apps and open-source Python tooling under [MyGenX](https://github.com/MyGenX)

## 🚀 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://p5d.notallow.cc"><img src="profile/assets/5d-painting-preview.png" alt="5D Painting" /></a>
      <h3>🎨 <a href="https://p5d.notallow.cc">5D Painting</a></h3>
      <p>Rust desktop &amp; browser studio that turns photos into printable diamond-painting and cross-stitch patterns: DMC/Anchor/Sulky thread matching, CIEDE2000 and dithering, and PDF/SVG/Excel/OXS export.</p>
      <p><code>Rust</code> <code>egui</code> <code>WebAssembly</code> <code>axum</code> <code>PostgreSQL</code></p>
      <p><a href="https://p5d.notallow.cc">Website</a> · <a href="https://github.com/VachaganGrigoryan/p5d-releases/releases/latest">Download</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://resources.vachagan.dev"><img src="profile/assets/resources-mac-preview.png" alt="Resources for Mac" /></a>
      <h3>📊 <a href="https://resources.vachagan.dev">Resources for Mac</a></h3>
      <p>Native macOS system monitor inspired by GNOME Resources: a bubble overview of apps and processes, CPU/GPU/memory/drive/network/battery pages, a menu bar extra, and a desktop widget.</p>
      <p><code>Rust</code> <code>egui</code> <code>macOS</code> <code>Homebrew</code></p>
      <p><a href="https://resources.vachagan.dev">Website</a> · <a href="https://github.com/VachaganGrigoryan/resources-mac">GitHub</a> · <code>brew install --cask VachaganGrigoryan/tap/resources-mac</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://specstat.vachagan.dev"><img src="profile/assets/specstat-preview.png" alt="SpecStat" /></a>
      <h3>🗂️ <a href="https://specstat.vachagan.dev">SpecStat</a></h3>
      <p>Serverless UI for OpenSpec that turns specs into Kanban boards, dependency graphs, trees, and timelines, with GitHub Actions as the only backend.</p>
      <p><code>Next.js</code> <code>TypeScript</code> <code>Turborepo</code> <code>GitHub Actions</code></p>
# Vachagan Grigoryan

```text
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⠀⡀⢀⠀⡄⠀⡀⢀
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠐⠐⠄⠄⠁⠀⢀⠀⠂⢀⠀⢂⠀⡀
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠐⠀⠁⠀⠈⠀⠈⠂⠄⠈⠀⠀⠄⡀⡈⠠⠀⠄⠑⠠⠀⠀⠀⠀⠀⠀⠀   Vachagan Grigoryan
⠀⠀⠀⠀⠀⠀⠀⠀⠠⠁⠀⢀⢄⢆⡦⣖⢶⡳⣟⣽⡽⣕⣗⡷⣝⢶⢴⣀⠁⠁⠀⠀⠀⠀⠀⠀   ──────────────────
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡬⢕⢕⢏⣞⢵⡻⣝⣞⣞⢾⢵⣳⢽⢮⣳⡫⣞⢷⠀⠂
⠀⠀⠀⠀⠀⠠⢔⠀⠀⠬⡪⢕⢽⢜⡮⡯⣺⣳⣳⣻⢽⢽⣺⢽⣫⣞⢮⣳⢽⡂⠀⠡⠀⠀⠀⠀   Yerevan, Armenia
⠀⠀⢀⠠⠚⠀⢀⠀⠈⡎⡎⡕⢏⠷⢽⢽⢵⣳⣳⢯⢯⣳⣻⢽⣺⢮⢗⡧⣳⡣⠀⠈⢂⢀
⠀⠀⠐⠠⡂⠌⡪⡂⢘⠜⠀⡠⡤⡤⣀⡀⠅⢗⢟⣽⡱⠋⠙⠉⠚⠙⠕⢯⣺⡒⠀⢀⠁⠀⠀⠀   Senior Software Developer · EPAM Systems
⠀⠀⡈⢐⠀⠅⢎⠆⠨⣺⢔⣀⢔⠤⡠⣞⡄⡘⣽⣞⡴⣐⢄⠉⡙⠪⢲⡱⣽⡂⠠⡣⡂⢸⡀⠀   Healthcare APIs · Python, TypeScript, AWS
⠀⠀⠀⡀⠀⠈⠈⠀⢑⢕⢟⡮⣞⡽⣝⢞⠔⡨⣷⢕⡯⣞⡼⣜⡮⣗⣯⢯⢷⠀⡃⡪⢲⣺
⠀⠀⠀⠀⠁⠂⠂⠄⠑⡸⡸⣪⢗⣯⡗⢇⢁⢮⣟⡕⡯⣳⢯⣗⣟⡷⡯⡯⣏⠀⠀⠂⠀⠈⠀⠀   Founder · NeoSymbian
⠀⠀⠀⠀⠀⠀⠀⠠⠈⠢⢣⢯⢯⢞⡂⠁⠱⠽⡾⣹⢕⣷⣹⢮⢗⣟⢽⢮⠣⠀⠀⠀⠂⠁⠀⠀   Symbian on the Pixel 3a XL
⠀⠀⠀⠀⠀⠀⠀⠀⢈⠌⡣⣳⠋⢂⠀⠂⠠⡬⣀⠀⠈⠘⠪⢯⡫⣞⡯⡣⠁⠀⠀⠀⠀⠀⠀⠀   64-bit C++ kernel · Rust UI
⠀⠀⠀⠀⠀⢀⣀⣀⢄⠨⠨⡸⠀⢏⢯⡫⡣⠓⠗⢗⡷⣖⡈⡹⡽⡑⡕⠕⠀⠄
⣀⣤⡶⠟⠛⠋⣁⣀⢠⢀⠁⠄⠈⠄⠪⢝⢴⡡⡲⣪⢞⡫⢂⠈⢆⠪⠊⠠⠀⠈⡀⠀⠀⠀⠀⠀   Open source · MyGenX
⢉⣠⣤⠶⠞⠛⠋⠀⠀⠀⢈⠀⠀⡁⠅⢐⠱⠩⢊⢒⠔⠊⡀⠂⠠⢈⠀⠈⢁⢀⢅⠀⠀⠀⠀⠀   FastQL · TypeWall · Imperator
⠛⠁⢀⠠⠀⠄⠐⢀⢄⠠⢐⢐⢀⠀⠀⠂⠀⠁⠀⠀⠀⠀⠀⡀⠄⠂⠀⢀⠬⢊⠎⡄⡀
⠀⠄⠂⡀⡐⢠⢠⣮⢪⡱⢡⢪⢖⡵⣖⢖⢒⢐⢐⠄⡂⡂⡂⡂⠅⠁⠀⠕⠈⡎⠌⡪⡢⢑⠔⠄
⠀⠀⠀⠀⠈⠀⠚⠛⠓⠯⠶⠬⣍⢍⣋⠂⡃⠑⠔⠑⡐⡐⢐⢠⠠⠠⠪⠁⠕⠅⠃⠃⠂⠁
```

<details>
<summary>Watch the terminal intro</summary>

![Animated reveal of the portrait and profile above](profile/terminal-intro.svg)

</details>

[![Website](https://img.shields.io/badge/vachagan.dev-111?style=for-the-badge&logo=googlechrome&logoColor=white)](https://vachagan.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/vachagan-grigoryan/)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/VachaganGrigoryan)
[![Email](https://img.shields.io/badge/grigoryan@vachagan.dev-EA4335?style=for-the-badge&logo=maildotru&logoColor=white)](mailto:grigoryan@vachagan.dev)

## About Me
I'm **Vachagan Grigoryan**, a **Senior Software Developer** at **EPAM Systems**, based in **Yerevan, Armenia**. Since April 2026 I've been building backend services for healthcare platforms: Python and TypeScript services with REST and GraphQL APIs on AWS, built with an AI-native engineering workflow.

I have 7+ years of backend experience with Python and TypeScript, using FastAPI, Django, Strawberry GraphQL, NestJS, and Express.js, and hands-on work in Go and Rust. Before EPAM, I spent over three years at **Devico** on the **CTRL Wallet (XDEFI)** multichain wallet, building microservices, blockchain indexers, and Web3 infrastructure. Earlier work covers fintech, NFT marketplaces, and e-commerce. I care about clean architecture, automation, and performant, maintainable systems.

On the infrastructure side, I've designed and run environments on AWS and Azure, automated delivery with CI/CD, and managed containerized workloads with Docker and Kubernetes. I also run a fully self-hosted home lab. Outside work, I build native desktop and WebAssembly apps in Rust with egui, and I lead **NeoSymbian**, a systems project in C++ and Rust (see below).

AI-native development is central to how I work. I ship software through spec-driven workflows with Claude Code and other coding agents, write custom agent skills and rules that encode team conventions, integrate Model Context Protocol (MCP) servers, and build agentic and RAG systems with LangChain and LangGraph.

## 📱 NeoSymbian · Open-source Symbian for modern hardware
<a href="https://github.com/NeoSymbian"><img src="profile/assets/neosymbian-preview.png" alt="NeoSymbian UI design mockups: Phone, Contacts, Browser, Settings and the Armenian keyboard" /></a>
<p><sub>UI design mockups (v2) from the NeoSymbian design canvas.</sub></p>

**[NeoSymbian](https://github.com/NeoSymbian)** is a volunteer, non-commercial project I founded and maintain. It brings the open-source **Symbian^3 (EKA2)** code released in 2010 back to modern hardware. The first target is the **Google Pixel 3a XL**.

- **Kernel (C++):** the 2010 EKA2 kernel ported to **64-bit ARM (AArch64)**, running on all 8 cores of the real phone, with new drivers for the touchscreen, storage, modem and Wi-Fi.
- **User side:** the original 2010 Symbian user side runs unchanged in 32-bit mode, with the file server, the shell and the socket server.
- **Rust:** a Rust SDK for the Symbian user side ([e32-rs](https://github.com/NeoSymbian/e32-rs)) and a new touch UI server and apps in Rust and Slint ([neoui](https://github.com/NeoSymbian/neoui)).

What already works on the phone:
- It is installed and boots by itself, with A/B slots and a hash-checked system drive.
- **LTE calls** with two-way audio, SMS, and a Phone, Contacts and Messages app written in Rust.
- **Wi-Fi** with WPA2, and the internet through a Rust IP stack on smoltcp. Unchanged 2010 programs connect through the original socket API.
- A system keyboard in English, Armenian and Russian.

[Documentation](https://github.com/NeoSymbian/docs) · [Roadmap](https://github.com/NeoSymbian/docs/blob/main/roadmap.md) · [Kernel](https://github.com/NeoSymbian/kernel) · [Rust UI](https://github.com/NeoSymbian/neoui) · [Build system](https://github.com/NeoSymbian/build)

## 💼 Currently
- 🏥 **Senior Software Developer @ [EPAM Systems](https://www.epam.com)** (Apr 2026 – present), backend services for the healthcare domain
- 🐍 Python (FastAPI, Pydantic) and TypeScript services with **REST & GraphQL** APIs, running on **AWS**
- 🤖 **AI-native development**: coding agents, custom agent skills, MCP tooling, and LLM-powered features
- 📱 **Founder & maintainer of [NeoSymbian](https://github.com/NeoSymbian)**: Symbian on modern hardware, in C++ and Rust
- 🦀 Side projects: Rust desktop/WebAssembly apps and open-source Python tooling under [MyGenX](https://github.com/MyGenX)

## 🚀 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://p5d.notallow.cc"><img src="profile/assets/5d-painting-preview.png" alt="5D Painting" /></a>
      <h3>🎨 <a href="https://p5d.notallow.cc">5D Painting</a></h3>
      <p>Rust desktop &amp; browser studio that turns photos into printable diamond-painting and cross-stitch patterns: DMC/Anchor/Sulky thread matching, CIEDE2000 and dithering, and PDF/SVG/Excel/OXS export.</p>
      <p><code>Rust</code> <code>egui</code> <code>WebAssembly</code> <code>axum</code> <code>PostgreSQL</code></p>
      <p><a href="https://p5d.notallow.cc">Website</a> · <a href="https://github.com/VachaganGrigoryan/p5d-releases/releases/latest">Download</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://resources.vachagan.dev"><img src="profile/assets/resources-mac-preview.png" alt="Resources for Mac" /></a>
      <h3>📊 <a href="https://resources.vachagan.dev">Resources for Mac</a></h3>
      <p>Native macOS system monitor inspired by GNOME Resources: a bubble overview of apps and processes, CPU/GPU/memory/drive/network/battery pages, a menu bar extra, and a desktop widget.</p>
      <p><code>Rust</code> <code>egui</code> <code>macOS</code> <code>Homebrew</code></p>
      <p><a href="https://resources.vachagan.dev">Website</a> · <a href="https://github.com/VachaganGrigoryan/resources-mac">GitHub</a> · <code>brew install --cask VachaganGrigoryan/tap/resources-mac</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://specstat.vachagan.dev"><img src="profile/assets/specstat-preview.png" alt="SpecStat" /></a>
      <h3>🗂️ <a href="https://specstat.vachagan.dev">SpecStat</a></h3>
      <p>Serverless UI for OpenSpec that turns specs into Kanban boards, dependency graphs, trees, and timelines, with GitHub Actions as the only backend.</p>
      <p><code>Next.js</code> <code>TypeScript</code> <code>Turborepo</code> <code>GitHub Actions</code></p>
      <p><a href="https://specstat.vachagan.dev">Website</a> · <a href="https://github.com/MyGenX/SpecStat">GitHub</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://chat.vachagan.dev"><img src="profile/assets/vogi-preview.png" alt="Vogi" /></a>
      <h3>💬 <a href="https://chat.vachagan.dev">Vogi</a></h3>
      <p>Realtime chat and calling platform with WebRTC audio/video calls, presence, and media messaging, plus web and Android clients. A Rust microservices backend is in progress.</p>
      <p><code>FastAPI</code> <code>Socket.IO</code> <code>WebRTC</code> <code>Redis</code> <code>Rust</code></p>
      <p><a href="https://chat.vachagan.dev">Website</a> · <a href="https://github.com/VachaganGrigoryan/VoiceChat">API</a> · <a href="https://github.com/VachaganGrigoryan/web-voice-chat">Frontend</a></p>
    </td>
  </tr>
</table>

### 📦 Open Source · [MyGenX](https://github.com/MyGenX)
| Project | What it is | Links |
| --- | --- | --- |
| **[FastQL](https://github.com/MyGenX/FastQL)** | Code-first Python GraphQL framework with its own execution engine, DI, subscriptions, Federation v2, and FastAPI/Starlette/Django/Flask integrations | [Docs](https://fastql.vachagan.dev) · [PyPI](https://pypi.org/project/mygenx-fastql/) |
| **[TypeWall](https://github.com/MyGenX/TypeWall)** | Strict, schema-first runtime validation for Python with structured errors, composable schemas, and JSON Schema/OpenAPI output | [Docs](https://typewall.mintlify.app) · [PyPI](https://pypi.org/project/typewall/) |
| **[Imperator](https://github.com/MyGenX/Imperator)** | Stack-aware rules compiler for AI coding agents: one rule set compiled for Claude Code, Cursor, Codex, and Gemini | [GitHub](https://github.com/MyGenX/Imperator) |
| **[pybi](https://github.com/MyGenX/pybi)** | Go CLI that generates Python projects from external template catalogs | [Templates](https://github.com/MyGenX/python-templates) |
| **[tasgi](https://github.com/MyGenX/tasgi)** | Experimental ASGI runtime running handlers safely across asyncio and thread runtimes | [PyPI](https://pypi.org/project/tasgi/) |

### 🧩 More Apps & Tools
| Project | What it is | Stack |
| --- | --- | --- |
| **[Formula](https://github.com/VachaganGrigoryan/Formula)** | CAD-style formula workbench with live interactive viewports (Fourier, Lorenz, Mandelbrot, Bézier…) and LaTeX/Jupyter export | Rust · egui · WASM |
| **[TiVi](https://tivi.vachagan.dev)** | IPTV ecosystem: playlist sync, EPG browsing, web companion, and an LG webOS TV app | Next.js · Django · webOS |
| **[Resume Builder](https://resume.vachagan.dev)** | Privacy-first, client-side CV builder with multiple templates and JSON export | React · TypeScript |
| **[Freestudio](https://freestudio.vachagan.dev)** | Browser-based, Photoshop-inspired image editor | React · TypeScript |
| **[Family Tree](https://fy-tree.vercel.app)** | Family tree builder with visualization and PNG/PDF export | React · Supabase |

👉 Full portfolio with case studies: **[vachagan.dev](https://vachagan.dev)**

## 🧭 Experience
| Period | Company | Role |
| --- | --- | --- |
| Apr 2026 – Present | **EPAM Systems** | Senior Software Developer (healthcare) |
| Dec 2022 – Mar 2026 | **Devico** · client: CTRL Wallet (XDEFI) | Senior Backend / Blockchain Developer |
| Apr 2022 – Dec 2022 | **S-Pro** | Python Developer (part-time) |
| Jun 2021 – Mar 2022 | **Zestbloom Inc.** | Python / Django Developer |
| Sep 2019 – May 2021 | **Instigate Mobile CJSC** | SQA Python Engineer |
| Feb 2017 – Apr 2019 | **Independent** | Software Developer |

## 🔧 Tech Stack
<p>
  <img src="https://skillicons.dev/icons?i=python,ts,rust,cpp,go,fastapi,django,graphql,nestjs,postgres,redis,docker,kubernetes,aws,nextjs,react,tailwind&perline=8" alt="Tech stack icons" />
</p>

| Area | Tools |
| --- | --- |
| **Languages** | Python, TypeScript, Rust, C++, Go |
| **Backend & APIs** | FastAPI, Pydantic, Django / DRF, Strawberry GraphQL, NestJS, Express.js, gRPC |
| **Data & Messaging** | PostgreSQL, Redis, NoSQL, NATS, RabbitMQ, Celery |
| **Cloud & DevOps** | AWS, Azure, Docker, Kubernetes, Terraform, GitHub Actions, Linux |
| **Observability** | OpenTelemetry, Jaeger, Prometheus, Grafana |
| **AI / LLM** | Claude Code, Custom Agent Skills, MCP, RAG, AI Agents, LangChain, LangGraph, OpenAI Codex |
| **Systems** | Symbian EKA2 kernel, AArch64, embedded Rust (`no_std`), Slint, QEMU |
| **Desktop & Web** | egui, WebAssembly, Next.js, React, Tailwind CSS |
| **Domains** | Healthcare, Fintech, Blockchain / Web3, E-commerce |

## 🎓 Recent Learning
Anthropic courses (2026): *AI Fluency: Framework & Foundations* · *Claude 101* · *Claude Code 101* · *Introduction to Model Context Protocol* · *Building with the Claude API*

## 🤝 Looking for Collaborators
I'm looking for contributors and potential long-term maintainers to help grow the [MyGenX](https://github.com/MyGenX) open-source organization, especially:

- **[FastQL](https://github.com/MyGenX/FastQL):** GraphQL engine development, framework integrations, tests, docs, performance, and ecosystem tooling.
- **[TypeWall](https://github.com/MyGenX/TypeWall):** validation features, typing, integrations, docs, benchmarks, and release engineering.

Start with a focused issue, a docs improvement, a test, or a pull request. Developers interested in sustained ownership can grow into reviewing changes, shaping roadmaps, and maintaining releases. TypeWall has a [contribution guide](https://github.com/MyGenX/TypeWall/blob/main/CONTRIBUTING.md); for FastQL, open an issue or discussion before starting a substantial change.

## 📫 Get in Touch
- 🌐 **Website:** [vachagan.dev](https://vachagan.dev)
- 💼 **LinkedIn:** [Vachagan Grigoryan](https://www.linkedin.com/in/vachagan-grigoryan/)
- ✈️ **Telegram:** [@VachaganGrigoryan](https://t.me/VachaganGrigoryan)
- ✉️ **Email:** grigoryan@vachagan.dev

Always happy to connect with fellow developers. ✨
      <p><a href="https://specstat.vachagan.dev">Website</a> · <a href="https://github.com/MyGenX/SpecStat">GitHub</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://chat.vachagan.dev"><img src="profile/assets/vogi-preview.png" alt="Vogi" /></a>
      <h3>💬 <a href="https://chat.vachagan.dev">Vogi</a></h3>
      <p>Realtime chat and calling platform with WebRTC audio/video calls, presence, and media messaging, plus web and Android clients. A Rust microservices backend is in progress.</p>
      <p><code>FastAPI</code> <code>Socket.IO</code> <code>WebRTC</code> <code>Redis</code> <code>Rust</code></p>
      <p><a href="https://chat.vachagan.dev">Website</a> · <a href="https://github.com/VachaganGrigoryan/VoiceChat">API</a> · <a href="https://github.com/VachaganGrigoryan/web-voice-chat">Frontend</a></p>
    </td>
  </tr>
</table>

### 📦 Open Source · [MyGenX](https://github.com/MyGenX)
| Project | What it is | Links |
| --- | --- | --- |
| **[FastQL](https://github.com/MyGenX/FastQL)** | Code-first Python GraphQL framework with its own execution engine, DI, subscriptions, Federation v2, and FastAPI/Starlette/Django/Flask integrations | [Docs](https://fastql.vachagan.dev) · [PyPI](https://pypi.org/project/mygenx-fastql/) |
| **[TypeWall](https://github.com/MyGenX/TypeWall)** | Strict, schema-first runtime validation for Python with structured errors, composable schemas, and JSON Schema/OpenAPI output | [Docs](https://typewall.mintlify.app) · [PyPI](https://pypi.org/project/typewall/) |
| **[Imperator](https://github.com/MyGenX/Imperator)** | Stack-aware rules compiler for AI coding agents: one rule set compiled for Claude Code, Cursor, Codex, and Gemini | [GitHub](https://github.com/MyGenX/Imperator) |
| **[pybi](https://github.com/MyGenX/pybi)** | Go CLI that generates Python projects from external template catalogs | [Templates](https://github.com/MyGenX/python-templates) |
| **[tasgi](https://github.com/MyGenX/tasgi)** | Experimental ASGI runtime running handlers safely across asyncio and thread runtimes | [PyPI](https://pypi.org/project/tasgi/) |

### 🧩 More Apps & Tools
| Project | What it is | Stack |
| --- | --- | --- |
| **[Formula](https://github.com/VachaganGrigoryan/Formula)** | CAD-style formula workbench with live interactive viewports (Fourier, Lorenz, Mandelbrot, Bézier…) and LaTeX/Jupyter export | Rust · egui · WASM |
| **[TiVi](https://tivi.vachagan.dev)** | IPTV ecosystem: playlist sync, EPG browsing, web companion, and an LG webOS TV app | Next.js · Django · webOS |
| **[Resume Builder](https://resume.vachagan.dev)** | Privacy-first, client-side CV builder with multiple templates and JSON export | React · TypeScript |
| **[Freestudio](https://freestudio.vachagan.dev)** | Browser-based, Photoshop-inspired image editor | React · TypeScript |
| **[Family Tree](https://fy-tree.vercel.app)** | Family tree builder with visualization and PNG/PDF export | React · Supabase |

👉 Full portfolio with case studies: **[vachagan.dev](https://vachagan.dev)**

## 🧭 Experience
| Period | Company | Role |
| --- | --- | --- |
| Apr 2026 – Present | **EPAM Systems** | Senior Software Developer (healthcare) |
| Dec 2022 – Mar 2026 | **Devico** · client: CTRL Wallet (XDEFI) | Senior Backend / Blockchain Developer |
| Apr 2022 – Dec 2022 | **S-Pro** | Python Developer (part-time) |
| Jun 2021 – Mar 2022 | **Zestbloom Inc.** | Python / Django Developer |
| Sep 2019 – May 2021 | **Instigate Mobile CJSC** | SQA Python Engineer |
| Feb 2017 – Apr 2019 | **Independent** | Software Developer |

## 🔧 Tech Stack
<p>
  <img src="https://skillicons.dev/icons?i=python,ts,rust,cpp,go,fastapi,django,graphql,nestjs,postgres,redis,docker,kubernetes,aws,nextjs,react,tailwind&perline=8" alt="Tech stack icons" />
</p>

| Area | Tools |
| --- | --- |
| **Languages** | Python, TypeScript, Rust, C++, Go |
| **Backend & APIs** | FastAPI, Pydantic, Django / DRF, Strawberry GraphQL, NestJS, Express.js, gRPC |
| **Data & Messaging** | PostgreSQL, Redis, NoSQL, NATS, RabbitMQ, Celery |
| **Cloud & DevOps** | AWS, Azure, Docker, Kubernetes, Terraform, GitHub Actions, Linux |
| **Observability** | OpenTelemetry, Jaeger, Prometheus, Grafana |
| **AI / LLM** | Claude Code, Custom Agent Skills, MCP, RAG, AI Agents, LangChain, LangGraph, OpenAI Codex |
| **Systems** | Symbian EKA2 kernel, AArch64, embedded Rust (`no_std`), Slint, QEMU |
| **Desktop & Web** | egui, WebAssembly, Next.js, React, Tailwind CSS |
| **Domains** | Healthcare, Fintech, Blockchain / Web3, E-commerce |

## 🎓 Recent Learning
Anthropic courses (2026): *AI Fluency: Framework & Foundations* · *Claude 101* · *Claude Code 101* · *Introduction to Model Context Protocol* · *Building with the Claude API*

## 🤝 Looking for Collaborators
I'm looking for contributors and potential long-term maintainers to help grow the [MyGenX](https://github.com/MyGenX) open-source organization, especially:

- **[FastQL](https://github.com/MyGenX/FastQL):** GraphQL engine development, framework integrations, tests, docs, performance, and ecosystem tooling.
- **[TypeWall](https://github.com/MyGenX/TypeWall):** validation features, typing, integrations, docs, benchmarks, and release engineering.

Start with a focused issue, a docs improvement, a test, or a pull request. Developers interested in sustained ownership can grow into reviewing changes, shaping roadmaps, and maintaining releases. TypeWall has a [contribution guide](https://github.com/MyGenX/TypeWall/blob/main/CONTRIBUTING.md); for FastQL, open an issue or discussion before starting a substantial change.

## 📫 Get in Touch
- 🌐 **Website:** [vachagan.dev](https://vachagan.dev)
- 💼 **LinkedIn:** [Vachagan Grigoryan](https://www.linkedin.com/in/vachagan-grigoryan/)
- ✈️ **Telegram:** [@VachaganGrigoryan](https://t.me/VachaganGrigoryan)
- ✉️ **Email:** grigoryan@vachagan.dev

Always happy to connect with fellow developers. ✨
