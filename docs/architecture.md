# SATYA — Public Architecture Overview

SATYA is designed as a **local-first desktop AI companion** that separates user interface rendering from privileged host capabilities, local model inference, and personal context storage.

---

## Conceptual Architecture

```mermaid
flowchart TD
    User["User (Text, Voice, Attachments)"] --> Renderer["React Renderer (Quiet Intelligence UI + Three.js Core)"]
    Renderer -->|"Typed Context Bridge"| IPC["Sandboxed Preload / IPC Boundary"]
    IPC --> Main["Electron Main Process"]

    Main --> Session["Session & Conversation Lifecycle"]
    Session --> Attachments["Attachment & Adaptive Vision Router"]
    Attachments -->|"Visual Questions"| Vision["Local Vision (Ollama moondream:1.8b)"]
    Attachments -->|"Text Extraction"| OCR["Local Windows OCR"]
    Attachments -->|"Documents"| DocExtract["Ephemeral Document Extraction"]

    Session --> Orchestrator["Intent & Context Orchestrator"]
    Orchestrator --> Memory["Structured & Episodic Memory"]
    Orchestrator --> Knowledge["Document Library & Research Grounding"]

    Orchestrator -->|"Local / Auto Mode (Default)"| LocalAI["Local LLM Inference (Ollama qwen2.5:3b)"]
    LocalAI --> Response["Grounded Response & Streaming Output"]
    Response --> Renderer

    Orchestrator -->|"Opt-In Cloud Mode"| CloudGate["Outbound Privacy Filter (Default-Deny)"]
    CloudGate -.->|"Authorized Memories Only"| Cloud["External Cloud Model"]
    CloudGate -.->|"Blocked: Sessions, Episodic History, Attachments"| LocalData[("On-Device User Data")]

    Session -.-> LocalData
    Memory -.-> LocalData
```

---

## Architectural Layers

### 1. Electron Desktop Shell & Sandboxed IPC Boundary
SATYA runs on Electron with strict process separation. The React renderer executes in an isolated browser context without direct Node.js or unrestricted filesystem access. All privileged operations—session management, local model streaming, file selection, and Windows perception/speech bridges—pass through a narrow, typed preload bridge.

### 2. React Renderer & Quiet Intelligence UI
The frontend is built with React 18, TypeScript, Vite, and Three.js. It provides a calm workspace featuring the interactive Living Core on Home, smooth transitions into active conversations, a persistent collapsible Liquid Glass sidebar, attachment chips in the composer, and dedicated views for Memory Vault, Settings, Projects, Goals, Tasks, and Health & Fitness.

### 3. Local AI Inference (Ollama)
Conversational reasoning runs locally against an on-device Ollama instance (`qwen2.5:3b`), streaming tokens incrementally back to the UI (and optional speech synthesis). Because inference executes locally, ordinary conversations, personal context, and document discussions require zero external network calls.

### 4. Memory & Conversation Continuity
- **Cold-Start Lifecycle**: Genuine application launches start in a clean Home session while preserving previous conversations in sidebar history.
- **Explicit Approval**: Potential long-term memories are surfaced as suggestions and stored only after user confirmation.
- **Local-Only Continuity**: Cross-session episodic summaries help maintain project continuity across conversations while remaining strictly on-device.

### 5. Local Document & Image Understanding
- **Adaptive Image Routing**: Visual questions are routed to the local `moondream:1.8b` vision model, text-reading questions use local Windows OCR, and combined requests use both. Cached general and focused observations prevent unnecessary repeated vision inference across follow-up turns.
- **Ephemeral Document Processing**: Files attached to a conversation are validated and extracted in memory for that conversation without polluting the persistent Document Library, and only opaque attachment references are stored in conversation metadata.

### 6. Privacy & Controlled Cloud Authorization
SATYA enforces a default-deny privacy boundary for any optional Cloud mode:
- Personal memories default to **Local-only** and require explicit per-memory authorization before they can be included in outbound Cloud prompts.
- Session transcripts, episodic summaries, and user-attached files/images are never eligible for Cloud transmission and are stripped at the outbound boundary.
