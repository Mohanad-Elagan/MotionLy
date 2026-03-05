# MotionLy Architecture

This document provides a high-level overview of the MotionLy architecture: how the Next.js app, AI generation engine, sandbox runtime, computer‑vision components, and (future) longitudinal data layer fit together.

MotionLy is designed as an AI-assisted task builder and execution environment for **research-based gamified tasks** targeting neurodegenerative diseases, with optional integration of MediaPipe-powered computer vision for movement and motor assessments.

---

## 1. System Overview

At a high level, MotionLy has three main concerns:

1. **Task Builder & UI Layer** – Next.js front-end that clinicians/researchers use to design and run tasks.
2. **AI Generation & Sandbox Layer** – AI routes prompts and code changes into a sandboxed runtime (Vercel Sandbox or E2B) that safely executes generated React apps.
3. **Longitudinal Data Layer (planned)** – A storage and analytics layer for trial-level and session-level data over time.

```mermaid
flowchart TD
    subgraph Frontend["Next.js App (app/*)"]
      Home[Home Page / Landing]
      Builder[AI Builder & Generation UI]
      Preview[Sandboxed Preview IFrame]
    end

    subgraph AI["AI & Orchestration (lib/*, app/api/*)"]
      Prompt[Prompt Construction]
      GenCode[Code Generation / Streaming]
      Apply[File Apply & Edit Intent]
      SandboxAPI[Sandbox Management]
    end

    subgraph Sandbox["Sandbox Runtime"]
      VSandbox[Vercel Sandbox]
      E2B[E2B Sandbox]
    end

    subgraph Data["Data & Analytics (future)"]
      Events[(Task Event Store)]
      Metrics[(Derived Metrics)]
    end

    Home --> Builder
    Builder --> AI
    AI --> Sandbox
    Sandbox --> Preview
    Builder --> Data
    Data --> Builder
```

The current codebase focuses on **Frontend** and **AI & Sandbox**. The **Data & Analytics** pieces are intentionally kept conceptual and should be implemented in a production setting.

---

## 2. Frontend (Next.js 15 App Router)

**Location:** `app/*`, `components/*`, `styles/*`

- **`app/page.tsx`** – Landing page with:
  - URL/search-based entry to clone or discover target interfaces.
  - Model and style selection.
  - Smooth transitions into the generation flow.
- **`app/generation/page.tsx`** – Main builder UI:
  - Integrates with the AI code-generation API (`/api/generate-ai-code-stream`, `/api/apply-ai-code*`, etc.).
  - Renders:
    - AI chat history.
    - File tree and code view.
    - Sandbox preview iframe.
  - Handles session state (e.g., which URL was scraped, chosen style, current AI model).
- **`app/builder/page.tsx`** – Additional flows for building and previewing projects (may be used for future protocol/task UIs).

Supporting modules:

- **`components/shared/*`** – Header, layout, effects, and common building blocks.
- **`components/app/(home)/*`** – Hero section, search/URL input, and marketing-like UI.
- **`styles/*`** – Tailwind plus custom CSS for the design system.

In the context of neurodegenerative disease research:

- These UIs act as the **researcher console** and **prototype lab** for building task interfaces.
- A future patient-facing interface could be a separate Next.js app or a distinct route tree that consumes stable task definitions and data APIs.

---

## 3. Configuration

**Location:** `config/app.config.ts`

Central configuration object for:

- **Sandbox behavior**
  - Vercel dev server port, timeouts, CSS rebuild delays.
  - E2B working directory and startup timing.
- **AI models**
  - Default model (`google/gemini-3-pro-preview` by default).
  - Available models and display names.
  - Provider mapping for each model (e.g., Groq for `moonshotai/kimi-k2-instruct-0905`).
- **UI**
  - Feature flags for model selector, status indicator, and UI animation durations.
- **File management**
  - Excluded paths (e.g., `node_modules`, `.next`).
  - Maximum file sizes and recognized text file extensions.

This configuration is consumed across the app (e.g., in `app/page.tsx`, `app/generation/page.tsx`) to keep AI and sandbox behavior consistent and type-safe.

---

## 4. AI & Sandbox Layer

**Key locations:**

- `lib/sandbox/*` – Sandbox providers and orchestration logic.
- `app/api/*` – Next.js API routes that drive scraping, AI generation, sandbox control, and code application.
- `lib/*` – Generic utilities (file parsing, context selection, edit intent analysis, etc.).

### 4.3 Computer Vision & MediaPipe Integration

Although this repository does not retrain any vision models itself, MotionLy is built to consume the outputs of pre-trained computer-vision systems such as **MediaPipe** for:

- Pose tracking (e.g., upper- and lower-limb movement).
- Hand and gesture tracking (e.g., tapping tasks, fine-motor tests).
- Face/eye landmarks (e.g., saccade or attention-related paradigms).

In a typical setup:

- Raw camera frames are processed by MediaPipe (either in-browser or via a backend service).
- MediaPipe’s models—trained using supervised machine learning on large, annotated video datasets—produce structured landmarks and temporal signals.
- MotionLy ingests these signals as task events (e.g., timing of taps, amplitude of movement, tremor frequency) and maps them onto protocol-specific metrics that clinicians can interpret over time.

You are free to:

- Use official MediaPipe runtimes.
- Wrap MediaPipe in your own microservice.
- Swap in alternative CV/ML pipelines, as long as they expose a similar stream of structured movement features to the MotionLy front-end or backend.

### 4.1 Sandbox Providers

**Files:**

- `lib/sandbox/providers/vercel-provider.ts`
- `lib/sandbox/providers/e2b-provider.ts`
- `lib/sandbox/sandbox-manager.ts`

Responsibilities:

- Create and manage sandbox instances (Vercel or E2B).
- Run dev/build commands inside the sandbox.
- Monitor logs and health (e.g., `/api/sandbox-status`, `/api/sandbox-logs`).
- Apply generated code to the sandbox file system and restart the app when needed.

### 4.2 AI Code Generation & Application

**Representative API routes:**

- `app/api/generate-ai-code-stream/route.ts` – Stream code back to the client as it is generated.
- `app/api/apply-ai-code/route.ts` & `app/api/apply-ai-code-stream/route.ts` – Apply AI-generated changes to files.
- `app/api/analyze-edit-intent/route.ts` – Classify edits as additions, refactors, bug fixes, etc., to provide safer application behavior.

**Supporting utilities:**

- `lib/file-parser.ts` – Parse and traverse project files.
- `lib/file-search-executor.ts` – Search across files for relevant context.
- `lib/context-selector.ts` – Select the most relevant pieces of the codebase to send as context to the AI.
- `lib/edit-intent-analyzer.ts` – Analyze what the AI is trying to do (e.g., new feature vs. modification).

---

## 5. HTTP & API Surface

**Location:** `app/api/*`

Key endpoints include (names may evolve over time):

- **Scraping & discovery**
  - `api/search/route.ts` – Search for websites based on a query string.
  - `api/scrape-website/route.ts`, `api/scrape-url-enhanced/route.ts`, `api/scrape-screenshot/route.ts` – Scrape content and screenshots for cloning/analysis.
- **Sandbox lifecycle**
  - `api/create-ai-sandbox/route.ts`, `api/create-ai-sandbox-v2/route.ts` – Create and initialize sandboxes.
  - `api/sandbox-status/route.ts`, `api/sandbox-logs/route.ts` – Inspect health and logs.
  - `api/run-command/route.ts`, `api/run-command-v2/route.ts` – Execute commands (e.g., installing packages, running builds).
  - `api/install-packages*/route.ts`, `api/detect-and-install-packages/route.ts` – Dependency management inside the sandbox.
- **AI generation & code application**
  - `api/generate-ai-code-stream/route.ts`
  - `api/apply-ai-code/route.ts`
  - `api/apply-ai-code-stream/route.ts`
  - `api/analyze-edit-intent/route.ts`
- **Conversation & state**
  - `api/conversation-state/route.ts` – Persist/clear conversational context between AI interactions.

In a future, patient-facing MotionLy deployment, you would likely add:

- Authenticated APIs for:
  - Task definitions and versioning.
  - Session creation and completion.
  - Trial-level event ingestion (e.g., per-trial accuracy and reaction time).
  - Summary endpoints for clinician dashboards.

---

## 6. Longitudinal Data Layer (Conceptual)

The current open-source codebase does **not** implement a production-grade data layer for patient sessions. That layer should:

- Treat each **session** as a first-class entity (patient, protocol, timestamp, device).
- Track trial-by-trial data (e.g., correct/incorrect, reaction time, movement metrics).
- Produce per-session and longitudinal summaries (slopes, variability, adherence).
- Integrate with:
  - Your authentication and identity layer.
  - Regulatory and data-protection requirements (HIPAA, GDPR, etc.).

```mermaid
erDiagram
    PATIENT ||--o{ SESSION : has
    SESSION ||--o{ TRIAL : contains
    SESSION }o--|| PROTOCOL : "uses"

    PATIENT {
      string id
      string pseudonym
      date   dateOfBirth
      string diagnosis
    }

    SESSION {
      string id
      string patientId
      string protocolId
      datetime startedAt
      datetime completedAt
      string deviceType
    }

    TRIAL {
      string id
      string sessionId
      int    index
      bool   correct
      float  reactionTimeMs
      jsonb  rawMetrics
    }

    PROTOCOL {
      string id
      string name
      jsonb  config
    }
```

You can implement this layer using:

- A relational database (PostgreSQL) for structured data.
- A time-series or columnar store (e.g., ClickHouse) for high-density event data.
- Or a managed analytics solution based on your institution’s requirements.

---

## 7. Deployment Considerations

For a **research/prototype** deployment:

- Host the Next.js app on a platform like Vercel, which integrates well with Vercel Sandbox and AI Gateway.
- Use separate projects/environments for:
  - Internal prototyping (non-patient data).
  - Pilot studies (with proper approvals).
- Lock down access using your institution’s identity provider (SSO, OAuth, etc.).

For a **patient-facing** deployment:

- Introduce robust authentication and authorization.
- Ensure encryption in transit (HTTPS) and at rest.
- Follow local regulatory guidelines for PHI/PII.
- Perform security reviews and penetration testing before production use.

---

## 8. Where to Go Next

- **High-level usage & onboarding:** See [`README.md`](../README.md).
- **Day-to-day development & APIs:** See [`developer-guide.md`](developer-guide.md).
- **Contributing:** See [`CONTRIBUTING.md`](../CONTRIBUTING.md).

