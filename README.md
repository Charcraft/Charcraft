# Charcraft — Build. Scale. Optimize.

[![GitHub](https://img.shields.io/badge/GitHub-Charcraft-181717?logo=github)](https://github.com/Charcraft)
[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Node](https://img.shields.io/badge/Node-18%2B-339933?logo=node.js)](https://nodejs.org)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python)](https://python.org)
[![proveit](https://img.shields.io/badge/proveit-capability%20attestation-FF6B35)](https://github.com/Charcraft/proveit)
[![tech-stack-advisor](https://img.shields.io/badge/tech--stack--advisor-OpenCode%20skill-7C3AED)](https://github.com/Charcraft/tech-stack-advisor)
[![CI](https://github.com/Charcraft/proveit/actions/workflows/ci.yml/badge.svg)](https://github.com/Charcraft/proveit/actions)

> **Carlos de Jesús Martínez Pineda** — Ingeniero de Software / AI Agent Orchestrator / Full-Stack Developer  
> Chiapas, México · Remoto / Chiapas · `charcraftycarlos@gmail.com`  
> Español (nativo) · Inglés (técnico fluido, en aprendizaje)

---

## 🎯 Qué hago

Estudiante de Ingeniería en Software convertido en developer autodidacta que **construye sistemas reales con IA**. Orquestro agentes especializados para entregar producto: desde pipelines de automatización YouTube hasta agentes médicos RAG, pasando por tools de capability attestation para LLMs.

**No hago tutoriales — hago cosas que corren en producción.**

---

## 🧠 Stack verificado (de proyectos reales)

### Lenguajes & Runtime
| Lenguaje | Nivel | Proyectos clave |
|----------|-------|-----------------|
| **Python** | Intermedio‑Avanzado | niava, proveit (backend), doc4vania, faceless‑factory, cms‑core‑api, local‑ai |
| **TypeScript / JavaScript** | Intermedio | CXRLOSMP‑LANDING (Astro), tech‑stack‑advisor, design‑lab (Next.js), 3D tools |
| **Kotlin** | Base | mvvm_c (Android Jetpack Compose) |
| **Java / C++** | Base | Académico |

### Frameworks & Librerías
| Área | Stack |
|------|-------|
| **Backend Python** | FastAPI, SQLAlchemy 2.0, Alembic, Pydantic v2 |
| **Frontend** | Astro, Tailwind CSS, GSAP, Three.js · Next.js, React |
| **Mobile** | Jetpack Compose (Android) |
| **UI/UX** | Streamlit (niava UI, BotPublicador) |

### IA / Agentes / LLMs
| Capacidad | Stack / Herramientas |
|-----------|---------------------|
| **Inference local** | Ollama (qwen, llama, nemotron) |
| **APIs cloud** | OpenAI, Gemini, HuggingFace, NVIDIA NIM |
| **RAG** | Chunking semántico, hybrid search (BM25 + vector), reranking |
| **Orquestación** | Subagentes especializados, memoria persistente (markdown facts + JSON), context passing (`AGENT_CONTEXT`), debugging colaborativo |
| **Verificación** | **proveit** — capability probes + claim gating (zero alucinaciones de entorno) |
| **Workflow diario** | OpenCode, Claude Code, Cursor, Codex, Antigravity |

### Infra & DevOps
`Git/GitHub Actions` · `Docker / Docker Compose` · `Vercel` · `VPS/SSH` · **MCP servers**: context7, github, chrome-devtools, figma, supabase, robloxstudio, blender

### Bases de datos
`SQLite` (local, niava memory) · `PostgreSQL` (producción: doc4vania, cms-core-api) · `Supabase` (managed PostgreSQL)

### 3D / Creative
`TripoSR` (image→3D) · `Blender` (MCP/bpy: retopo, UV, PBR bake, LODs, animation) · `Material Maker` (PBR procedural) · `Roblox Open Cloud` (mesh upload + config)

### Testing & Calidad
`proveit` (capability contracts) · `pytest` · `Vitest/Jest` · `Playwright` (E2E) · `Lighthouse / Core Web Vitals`

---

## 🚀 Proyectos destacados

### 1. **[proveit](https://github.com/Charcraft/proveit)** — Capability Attestation for AI Agents
```bash
npx github:Charcraft/proveit probe --browser && npx github:Charcraft/proveit prompt --write AGENTS.md
```
- **Stack**: Node.js 18+, zero deps, 12 checks (shell, fs, net, binaries, git, browser CDP)
- **Output**: Contrato Markdown/JSON + claim scanner (EN/ES) para CI
- **Estado**: Público · 2⭐ · CI passing · Docs completas
- **Uso**: Evita alucinaciones de "no puedo acceder a tu máquina" en agentes de código

### 2. **[niava](https://github.com/Charcraft/niava)** — Autonomous Agent with Persistent Memory
- **Stack**: Python, Ollama, Playwright/CDP, ElevenLabs/Coqui TTS, Facebook Graph API
- **Features**: Memoria persistente (markdown facts + scheduled JSON), browser automation real, voice synthesis, social posting verificado (página CJEZP), tool registry extensible, vault para secrets
- **Debugging real**: Corregí token user→page y proveedor `None` propagado con subagentes
- **Estado**: Funcional local, listo para open-source

### 3. **[tech-stack-advisor](https://github.com/Charcraft/tech-stack-advisor)** — OpenCode Skill: Tech Stack Decision Engine
```bash
npx skills add Charcraft/tech-stack-advisor
```
- **Stack**: Python (detección), Bash/Node (plantillas), OpenCode skill protocol
- **Features**: Heurísticas de codebase → 5‑7 preguntas clave → Stack principal + 2 alternativas + ADR (`STACK_DECISION.md`) + `NEXT_STEPS.md` + 4 plantillas prod‑ready (Go, Python, Rust, Node)
- **Estado**: Público · Skill publicado · MIT license

### 4. **[faceless-factory](https://github.com/Charcraft/faceless-factory)** — YouTube Automation Pipeline
- **Stack**: Python, Playwright/CDP, ffmpeg, TTS APIs, YouTube Data API
- **Pipeline**: Topic research → Script generation → Asset generation (audio, images, video) → CDP upload → Caption verification → Metrics tracking
- **Estado**: Funcional, logs y verificadores implementados

### 5. **doc4vania** — Medical RAG Agent *(PRIVADO)*
- **Stack**: NVIDIA NIM, FastAPI, Next.js, PostgreSQL/pgvector, hybrid search + rerank
- **Arquitectura**: RAG pipeline producción‑ready, auth, rate limiting, observabilidad
- **Nota**: Repo privado por datos médicos sensibles. Arquitectura documentada en este perfil.

### 6. **[local-ai](https://github.com/Charcraft/local-ai)** — Private Inference Stack
- **Stack**: Ollama + OpenWebUI + RAG local (Chroma/pgvector), Docker Compose
- **Features**: Model management, chat UI, document ingestion, private inference sin cloud
- **Estado**: Funcional local

### 7. **[3d-pipeline-roblox](https://github.com/Charcraft/3d-pipeline-roblox)** — Image → Game‑Ready Asset
- **Stack**: TripoSR, Blender (MCP/bpy), Material Maker, Roblox Open Cloud API
- **Flujo**: Imagen → TripoSR (mesh+tex) → Blender (retopo, UV, bake PBR, LODs) → Material Maker (procedural textures) → Roblox (upload + config)
- **Docs**: `GUIA-3D-ROBLOX.md` en `tools/`

### 8. **[design-lab](https://github.com/Charcraft/design-lab)** — Design System with Versioned DESIGN.md
- **Stack**: Next.js, Tailwind, TypeScript, `DESIGN.md` as source of truth
- **Features**: Tokens, componentes auditados, anti‑slop patterns, render‑and‑look loop

### 9. **[cms-core-api](https://github.com/Charcraft/cms-core-api)** — Headless CMS Core
- **Stack**: FastAPI, SQLAlchemy 2.0, Alembic, Pydantic v2, JWT auth, pytest
- **Features**: Content models, versioning, media handling, search‑ready

---

## 🤖 Cómo trabajo con agentes (mi metodología única)

### Orquestador → Subagentes especializados
```
Diagnostico → Plan (todowrite) → Delego a subagentes (máx 3 en paralelo)
  → Integro → Reviso (code-reviewer + especialista dominio) → Entrego
```

### Memoria persistente cross‑session
| Ubicación | Qué guarda |
|-----------|------------|
| `AGENT_CONTEXT` (por proyecto) | Decisiones, arquitectura, estado actual, próximos pasos |
| `niava/memory/` | Facts markdown + scheduled JSON para contexto cross‑session |
| `AGENTS.md` (proveit) | Contratos de capacidad = ground‑truth del entorno |

### Subagentes que uso diario (vía OpenCode/Claude Code)
- **Arquitectura**: `backend-architect`, `frontend-developer`, `database-optimizer`, `devops-automator`
- **IA/ML**: `ai-engineer`, `rag-pipeline-engineer`, `prompt-engineer`
- **Calidad**: `code-reviewer`, `security/privacy-engineer`, `payments-billing-engineer`
- **Docs & Velocidad**: `technical-writer`, `rapid-prototyper`, `minimal-change-engineer`
- **Especialistas**: `roblox-*`, `unity-*`, `shader-programming`, `game-feel`, `audio-design`

### Herramientas de verificación obligatorias
- `proveit probe` **antes** de asumir limitaciones del entorno
- `code-reviewer` + especialista de dominio en cada PR/cambio importante
- Tests **ejecutables** (no mocks) para validar cambios
- `browser-act` / Playwright para verificación visual real

### MCPs activos en mi workflow
`context7` (docs oficiales) · `github` (issues/PRs) · `chrome-devtools` (performance) · `figma` (design) · `supabase` (DB) · `robloxstudio` (live testing) · `blender` (3D)

---

## 🛠️ Skills de OpenCode creadas

| Skill | Descripción | Instalación |
|-------|-------------|-------------|
| **[proveit](https://github.com/Charcraft/proveit)** | Capability attestation toolkit para agentes (probes + claim gating) | `npx github:Charcraft/proveit` |
| **[tech-stack-advisor](https://github.com/Charcraft/tech-stack-advisor)** | Tech stack decision engine: heurísticas + entrevista → stack + ADR + plantillas | `npx skills add Charcraft/tech-stack-advisor` |

> Ambas publicadas, MIT license, zero‑dependency donde aplica, CI verde.

---

## 📂 Repos públicos vivos

| Repo | Descripción | Stack |
|------|-------------|-------|
| [proveit](https://github.com/Charcraft/proveit) | Capability attestation for AI agents | Node.js, zero deps |
| [tech-stack-advisor](https://github.com/Charcraft/tech-stack-advisor) | OpenCode skill: stack decision engine | Python, Bash, OpenCode |
| [CXRLOSMP-LANDING](https://github.com/Charcraft/CXRLOSMP-LANDING) | Landing page personal (Astro + Tailwind + GSAP) | Astro, TypeScript |
| [mvvm_c](https://github.com/Charcraft/mvvm_c) | Android app MVVM + Jetpack Compose | Kotlin |
| [DPPHapp](https://github.com/Charcraft/DPPHapp) | Probabilidad / estadística | Python |
| [faceless-factory-app](https://github.com/Charcraft/faceless-factory-app) | Base YT automation | Python, Playwright |

---

## 📬 Contacto

| Canal | Enlace |
|-------|--------|
| **GitHub** | [github.com/Charcraft](https://github.com/Charcraft) |
| **Email** | `charcraftycarlos@gmail.com` |
| **YouTube** | [@charcraftt](https://youtube.com/@charcraftt) |
| **Instagram** | [@cjezp](https://instagram.com/cjezp) |
| **LinkedIn** | *(por añadir)* |

---

## 📄 Licencia

MIT © 2025 Carlos de Jesús Martínez Pineda — Libre para usar, modificar y distribuir.

---

<details>
<summary>📌 Notas para mantenedores / colaboradores</summary>

- Cada repo público incluye `AGENTS.md` con contratos `proveit` actualizados
- Los subagentes siguen el protocolo de OpenCode: `AGENT_CONTEXT` obligatorio en cada sesión
- PRs requieren: `proveit probe` verde + `code-reviewer` + tests ejecutables
- Issues etiquetados `good-first-issue` están diseñados para onboarding rápido

</details>

---

*README generado con datos reales de proyectos locales y landing. Última actualización: 2025‑10‑27.*