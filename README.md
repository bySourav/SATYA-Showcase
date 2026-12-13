# SATYA — Personal AI Companion

**Quiet Intelligence — A Local-First Personal AI Companion for Desktop**

SATYA is a desktop AI companion built with **Electron**, **React**, **TypeScript**, and **Ollama**. Designed around on-device inference, contextual memory continuity, and strict privacy boundaries, SATYA brings conversational intelligence, local document/image understanding, and personal productivity tools together in a calm **Quiet Intelligence** interface.

> This repository is the public architectural and visual showcase for SATYA. The application source code is maintained privately.

---

## Vision

Most AI desktop tools treat every interaction as a stateless cloud request. SATYA takes a local-first approach: primary reasoning and visual understanding run on your own machine, personal context is only persisted with explicit user approval, and any external cloud routing is strictly opt-in and filtered.

---

## Product Capabilities

- **Local-First Conversational AI**: Streams responses locally through Ollama (`qwen2.5:3b`) with support for `Local`, `Auto`, and explicit `Cloud` mode selection.
- **Persistent Workspace & Cold-Start Continuity**: Launches directly into a clean Home stage featuring the Three.js Living Core while preserving prior conversations in a collapsible Liquid Glass sidebar.
- **Structured & Episodic Memory**: Proposes candidate memories for explicit user review before saving, tracks superseded facts, and maintains local-only cross-session continuity.
- **Conversation Attachments & Local Vision**: Attach images (`PNG`, `JPG`, `JPEG`, `WebP`) and documents (`PDF`, `DOCX`, `TXT`, `MD`, `JSON`, `CSV`, `LOG`) directly in chat. Visual questions are routed locally to `moondream:1.8b`, text-reading requests use Windows WinRT OCR, and documents are extracted ephemerally for the conversation.
- **Source-Grounded Research & Companion Workflows**: Distinguishes ordinary conversation from genuine external lookups, enforces citation verification, and integrates voice interaction, Projects, Goals, Tasks, and Health & Fitness tracking.

---

## Screenshots

| Home (Quiet Intelligence Core) | Expanded Navigation Sidebar |
| :---: | :---: |
| ![SATYA Home](assets/screenshots/home.png) | ![SATYA Expanded Sidebar](assets/screenshots/sidebar-expanded.png) |

| Local-First Conversation | Conversation Attachments & Local Vision |
| :---: | :---: |
| ![SATYA Conversation](assets/screenshots/conversation.png) | ![SATYA Attachments](assets/screenshots/attachments.png) |

| Structured Memory Vault | Privacy & Cloud Boundaries |
| :---: | :---: |
| ![SATYA Memory Vault](assets/screenshots/memory-vault.png) | ![SATYA Settings](assets/screenshots/settings.png) |

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Desktop Shell** | Electron, electron-vite |
| **Frontend** | React 18, TypeScript, Vite, Three.js |
| **Local AI** | Ollama (`qwen2.5:3b` for chat/reasoning, `moondream:1.8b` for local vision) |
| **Local Storage & OCR** | On-device JSON stores, SQLite, Windows WinRT OCR & Speech bridges |

---

## High-Level Architecture

SATYA separates untrusted UI rendering from privileged desktop capabilities using Electron's sandboxed process model, a typed preload bridge, an orchestration layer for intent and memory selection, and local model inference.

See the public architecture overview and diagram in [docs/architecture.md](docs/architecture.md).

---

## Privacy-First Philosophy

- **On-Device by Default**: Chat inference and image understanding run locally without sending conversation history or files to external servers.
- **Explicit Memory Approval**: Candidate memories require user confirmation before being stored, and remain local-only unless individually authorized.
- **Controlled Cloud Boundaries**: Session history, episodic summaries, and attached files are excluded from outbound cloud payloads; only explicitly authorized memories are eligible when Cloud mode is selected.

---

## Current Development Status & Roadmap

- **Current Status**: Active desktop development (`Adaptive Personal Intelligence` milestone) with local chat, persistent collapsible sidebar, cold-start session lifecycle, memory vault, conversation attachments, adaptive local vision, and UI polish implemented and verified locally.
- **Planned Roadmap**:
  - Desktop installer packaging and automated release distribution.
  - Configurable external Cloud provider integration behind the existing outbound privacy boundary.
  - Expanded cross-device companion synchronization.

---

## Author

Built by **Sourav** — [GitHub Profile (@bySourav)](https://github.com/bySourav)
