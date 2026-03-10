# PresentacionMisa — Sunday Liturgy Presentation Preparer

> **Entirely built with [Claude Sonnet](https://www.anthropic.com/claude) (claude-sonnet-4-6) using AI agents and skills technology through the Warp development environment (Oz platform).**

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [How It Was Built — AI-First Development](#how-it-was-built--ai-first-development)
3. [AI Agents](#ai-agents)
4. [Skills](#skills)
5. [Agent Memory System](#agent-memory-system)
6. [Tech Stack](#tech-stack)
7. [Features](#features)
8. [Project Structure](#project-structure)
9. [Getting Started](#getting-started)

---

## Project Overview

**PresentacionMisa** is a full-stack web application that automates the creation of PowerPoint presentations for Catholic Sunday liturgies. The app allows a liturgy coordinator to:

- Load PDF songbooks and extract their lyrics
- Organize songs and readings using drag & drop into the correct sections of the Mass (Introductory Rites, Liturgy of the Word, Liturgy of the Eucharist, Concluding Rites)
- Automatically scrape the Sunday Gospel text from [dominicos.org](https://www.dominicos.org)
- Generate a fully formatted `.pptx` presentation with a single click

The application lives in the `proyecto-misa/` subdirectory and is built with **Next.js 16 (App Router)** and **TypeScript**.

---

## How It Was Built — AI-First Development

This project is an example of **AI-first software development**. Every component, API route, hook, type definition, and configuration file was designed and written by **Claude Sonnet (claude-sonnet-4-6)**, Anthropic's frontier AI model, operating inside **Warp's Oz agent platform**.

Rather than a developer writing code and occasionally asking an AI for help, the development process was inverted:

1. A detailed system prompt (`Markdown.md`) defined the full product specification — layout, behavior, data flows, libraries, and coding principles (SOLID, Factory Pattern, strict separation of concerns).
2. Specialized **AI agents** were created for each technical domain (frontend, PDF processing, PowerPoint generation).
3. Each agent was equipped with a **skill** providing deep, curated knowledge of the tools involved.
4. Agents were given **persistent memory** so they could build institutional knowledge across multiple conversations.

The result is a production-quality Next.js application built entirely through human–AI collaboration, with zero manual code authoring.

---

## AI Agents

Three custom sub-agents were created for this project inside `.claude/agents/`. Each agent is a specialized AI persona with its own model, system prompt, and persistent memory.

### 1. `frontend-material-expert` (model: `claude-opus`)
**Color:** Cyan

This agent acts as a senior frontend developer with 10+ years of experience in:
- **Angular** (v14+): components, services, directives, signals, standalone components
- **TypeScript**: strict typing, decorators, generics, advanced patterns
- **Tailwind CSS**: utility-first design, responsive breakpoints, dark mode
- **Google Material Design / Angular Material**: Material 3 (Material You), theming, 8dp grid
- **CSS/SCSS**: Flexbox, CSS Grid, animations, BEM methodology
- **Accessibility (WCAG 2.1 AA)** and performance (OnPush, code splitting)

This agent was responsible for all UI components in this project: the header, PDF loader modal, drag & drop liturgy board, Gospel modal, and the overall responsive layout using Tailwind CSS and MUI.

### 2. `pdf-reader` (model: `claude-sonnet`)
**Color:** Orange

A specialist in PDF processing within modern web applications, focused on:
- **pdfjs-dist**: page-by-page text extraction, `TextContent` items, Y-position-based line detection
- **Next.js / React**: dynamic imports for heavy libraries, client-side `FileReader` and `ArrayBuffer` handling
- **Text normalization**: collapsing whitespace, re-joining hyphenated words, removing page numbers and repeated headers, preserving Spanish characters (á, é, í, ó, ú, ñ)
- **Error handling**: protecting batch processing so a single corrupted PDF doesn't stop the entire queue
- **OCR awareness**: detecting image-based PDFs (no extractable text) and flagging them

This agent built and maintained `src/components/PdfLoader.tsx`, the core browser-side component that reads songbook PDFs and produces clean song lyrics ready for the liturgy board.

### 3. `pptx-analyzer-generator` (model: `claude-opus`)
**Color:** Red

An expert in analyzing and generating PowerPoint (`.pptx`) files, combining deep knowledge of:
- **Office Open XML (OOXML)** internal structure: XML slide files, themes, layouts, slide masters
- **pptxgenjs** (v4): programmatic slide creation, text boxes, images, color fills
- **Style extraction**: font family, font size (pt), font color (hex), background fills, gradients, theme palettes
- **Template replication**: reading an existing `.pptx` design and faithfully reproducing it for new content

This agent was responsible for `src/app/api/generate-pptx/route.ts`, the Next.js API route that takes the assembled liturgy data and outputs a ready-to-project `Presentacion-DD-MM-YYYY.pptx` file.

---

## Skills

Skills are curated knowledge modules that give agents specialized, deep expertise beyond their base training. This project uses one skill:

### `pptx` Skill
**Location:** `.claude/skills/pptx/SKILL.md`

This skill provides a complete workflow for working with `.pptx` files, covering:

- **Text extraction** via `markitdown` for reading presentation content
- **Raw OOXML editing**: unpacking `.pptx` ZIP archives, reading and writing `ppt/slides/slide{N}.xml`, slide masters, themes, and notes
- **html2pptx workflow**: converting HTML slide designs to PowerPoint with pixel-accurate positioning using `html2pptx.js` and `pptxgenjs`
- **Template-based generation**: duplicating slides, inventorying text shapes as JSON, batch-replacing content while preserving formatting
- **Visual validation**: generating thumbnail grids with `thumbnail.py` to catch layout issues (text cutoff, overlaps, contrast problems)
- **Typography and color extraction**: reading `ppt/theme/theme1.xml` for color schemes and font schemes, sampling slides for actual usage patterns
- **A curated palette of 18 ready-to-use color combinations** for slide design
- **Layout guidelines**: when to use full-bleed, two-column, or stacked layouts; how to style charts, tables, quotes

The skill ensures that both the `pptx-analyzer-generator` agent and the main Oz agent operate with consistent, expert-level knowledge when generating or modifying presentations.

---

## Agent Memory System

Each of the three agents has its own **persistent memory directory** under `.claude/agent-memory/`. This directory survives across conversations and is version-controlled as part of the project.

```
.claude/
└── agent-memory/
    ├── frontend-material-expert/   ← MEMORY.md + topic files
    ├── pdf-reader/                 ← MEMORY.md + topic files
    └── pptx-analyzer-generator/   ← MEMORY.md + topic files
```

Each agent's `MEMORY.md` is automatically loaded into its system prompt at the start of every conversation. Agents save to memory:
- Confirmed patterns and conventions from this project
- Key architectural decisions and important file paths
- Solutions to recurring problems and debugging insights
- User preferences for workflow, tools, and communication style

This means the agents grow smarter about the project over time — each new conversation builds on the institutional knowledge accumulated in previous ones.

---

## Tech Stack

### Frontend (`proyecto-misa/`)
| Technology | Version | Purpose |
|---|---|---|
| **Next.js** | 16.1.6 | React framework with App Router |
| **React** | 19.2.3 | UI library |
| **TypeScript** | ^5 | Static typing |
| **Tailwind CSS** | ^4 | Utility-first styling |
| **MUI (Material UI)** | ^7.3.9 | Component library |
| **@dnd-kit/core** | ^6.3.1 | Drag & drop primitives |
| **@dnd-kit/sortable** | ^10.0.0 | Sortable drag & drop lists |
| **pdfjs-dist** | ^5.5.207 | Browser-side PDF text extraction |
| **pptxgenjs** | ^4.0.1 | PowerPoint file generation |
| **cheerio** | ^1.2.0 | Server-side HTML scraping (API Routes) |

### AI Platform
| Technology | Purpose |
|---|---|
| **Claude claude-sonnet-4-6** | Main coding model (Oz, pdf-reader agent) |
| **Claude Opus** | Complex reasoning (frontend-material-expert, pptx-analyzer-generator agents) |
| **Warp / Oz** | AI agent orchestration platform |
| **Skills (pptx)** | Curated expert knowledge module |
| **Persistent Agent Memory** | Cross-session institutional knowledge |

---

## Features

### Part 1 — PDF Songbook Loader
- Folder selection via `<input type="file" webkitdirectory />`
- Browser-side text extraction using `pdfjs-dist` (no server upload required)
- Line-by-line text preservation using Y-coordinate analysis of PDF text items
- Automatic text cleanup: collapsing whitespace, re-joining broken words, removing headers/footers
- Multi-select modal to choose which songs to include

### Part 2 — Drag & Drop Liturgy Board
- Multi-container drag & drop board built with `@dnd-kit`
- Four liturgy sections mirroring the structure of the Catholic Mass:
  1. **Introductory Rites** (Procesión, Acto Penitencial, Gloria, Colecta)
  2. **Liturgy of the Word** (Lecturas, Salmo, Aleluya, Evangelio, Homilía, Credo)
  3. **Liturgy of the Eucharist** (Ofertorio, Plegaria Eucarística, Comunión)
  4. **Concluding Rites** (Oración, Bendición, Envío)
- Songs can be freely moved between sections and reordered within sections
- An inbox container holds unassigned songs from the PDF loader

### Part 3 — Gospel Scraper
- Automatically calculates the date of the upcoming Sunday
- Fetches the Gospel text by scraping `dominicos.org` via a Next.js API Route using `cheerio`
- Editable Gospel modal for manual corrections
- On acceptance, the Gospel text is automatically assigned to the "Liturgy of the Word" section

### Part 4 — PowerPoint Generator
- One-click generation via `pptxgenjs`
- Strict liturgical order: Cover slide → Introductory Rites → Liturgy of the Word → Liturgy of the Eucharist → Concluding Rites
- Elegant slide designs for each song and reading
- Cover slide with an image of Jesus of Nazareth
- Automatic filename: `Presentacion-DD-MM-YYYY.pptx` (date of the Sunday)
- Button is disabled until both the Gospel has been confirmed and songs have been assigned

---

## Project Structure

```
PresentacionMisa/                  ← Root (AI project workspace)
│
├── Markdown.md                    ← Full product spec used as the AI system prompt
├── README.md                      ← This file
│
├── .claude/                       ← Warp / Oz AI configuration
│   ├── settings.local.json        ← Agent permissions
│   ├── agents/
│   │   ├── frontend-material-expert.md
│   │   ├── pdf-reader.md
│   │   └── pptx-analyzer-generator.md
│   ├── agent-memory/
│   │   ├── frontend-material-expert/
│   │   ├── pdf-reader/
│   │   └── pptx-analyzer-generator/
│   └── skills/
│       └── pptx/
│           └── SKILL.md
│
└── proyecto-misa/                 ← Next.js application
    ├── src/
    │   ├── app/
    │   │   ├── page.tsx           ← Main page (root layout)
    │   │   ├── layout.tsx
    │   │   └── api/
    │   │       ├── gospel/        ← Gospel scraping API route
    │   │       └── generate-pptx/ ← PowerPoint generation API route
    │   ├── components/
    │   │   ├── PdfLoader.tsx      ← PDF reading + song selection modal
    │   │   ├── LiturgyBoard.tsx   ← Drag & drop multi-container board
    │   │   ├── GospelSection.tsx  ← Gospel download + edit modal
    │   │   └── GenerateButton.tsx ← PPTX generation trigger
    │   ├── lib/
    │   │   └── pptxGenerator.ts   ← pptxgenjs presentation builder
    │   └── types/
    │       └── index.ts           ← Shared TypeScript interfaces
    ├── public/                    ← Static assets (cover images, icons)
    ├── package.json
    ├── next.config.ts
    └── tsconfig.json
```

---

## Getting Started

### Prerequisites
- Node.js 18+
- npm

### Installation

```bash
cd proyecto-misa
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production

```bash
npm run build
npm start
```

---

## A Note on AI-Driven Development

This project demonstrates a shift in how software can be built. Instead of using AI as a passive assistant, the workflow here treats AI agents as active developers with:

- **Specialized expertise** (via agent system prompts and skills)
- **Long-term memory** (via persistent agent memory files)
- **Collaborative division of labor** (multiple agents, each responsible for a domain)
- **Self-improving knowledge** (agents write to memory files as they learn)

The human role in this workflow was to write the product specification (`Markdown.md`), configure the agents, orchestrate the work, and review the outputs — not to write code directly.

---

*Built with Claude claude-sonnet-4-6 · Anthropic · Warp Oz Platform*
