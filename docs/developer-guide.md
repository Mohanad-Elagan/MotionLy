# MotionLy Developer Guide

This guide is for developers who want to work on MotionLy itself, extend its AI-powered builder, or integrate it into broader clinical/research workflows.

If you are looking for a high-level overview or getting started instructions, start with [`README.md`](../README.md).

---

## 1. Local Development

### 1.1 Prerequisites

- Node.js v20+ (recommended).
- `pnpm` or `npm` as your package manager.
- Access to:
  - Firecrawl API key.
  - At least one AI provider (Vercel AI Gateway recommended).
  - A sandbox provider (Vercel Sandbox or E2B).

### 1.2 Install and run

```bash
pnpm install
pnpm dev

# or with npm
npm install
npm run dev
```

Open `http://localhost:3000` in your browser.

---

## 2. Environment Configuration

All environment variables are defined in `.env.example`. To set them locally:

```bash
cp .env.example .env.local
```

Key categories:

### 2.1 Scraping and cloning

- `FIRECRAWL_API_KEY` – Used to scrape and clone content and layout from existing websites.

### 2.2 Sandbox provider

Choose **one** provider:

#### Vercel Sandbox (recommended)

```env
SANDBOX_PROVIDER=vercel
VERCEL_OIDC_TOKEN=auto_generated_by_vercel_env_pull
# or:
# VERCEL_TEAM_ID=...
# VERCEL_PROJECT_ID=...
# VERCEL_TOKEN=...
```

#### E2B

```env
SANDBOX_PROVIDER=e2b
E2B_API_KEY=your_e2b_api_key
```

### 2.3 AI providers

Preferred: **Vercel AI Gateway**

```env
AI_GATEWAY_API_KEY=your_ai_gateway_api_key
```

Fallback individual keys:

```env
OPENAI_API_KEY=your_openai_api_key
ANTHROPIC_API_KEY=your_anthropic_api_key
GEMINI_API_KEY=your_gemini_api_key
GROQ_API_KEY=your_groq_api_key
```

Optional fast-apply:

```env
MORPH_API_KEY=your_fast_apply_key
```

---

## 3. Configuration via `app.config.ts`

**File:** `config/app.config.ts`

Key sections:

- `vercelSandbox` & `e2b` – Timeouts, ports, and working directories for each provider.
- `ai` – Default model, supported models, display names, and provider mapping.
- `codeApplication` – Timings and feature switches for how and when code is applied to the sandbox.
- `ui` – UI flags (e.g., whether to show the model selector).
- `files` – Ignored paths, allowed text file extensions, and max file size.
- `api` – Retry and timeout settings for internal API calls.

Use the exported helpers:

```ts
import { getConfig, getConfigValue } from '@/config/app.config';

const aiConfig = getConfig('ai');
const timeoutMs = getConfigValue('vercelSandbox.timeoutMs');
```

---

## 4. Frontend Structure

### 4.1 Routing

**Key routes:**

- `app/page.tsx` – Landing page with:
  - URL/search input.
  - Style and model selection.
  - Entry point into the generation flow.
- `app/generation/page.tsx` – AI builder and sandbox UI.
- `app/builder/page.tsx` – Additional builder/preview routes.

### 4.2 Components

- `components/shared/*` – Header, layout, visual effects, and shared primitives.
- `components/app/(home)/*` – Hero, badges, inputs, and other home-specific UI.
- `components/ui/*` – Reusable UI elements, often powered by Radix UI and Tailwind.

You can create new patient- or clinician-facing pages by:

1. Adding new routes under `app/` (e.g., `app/patient/session/[id]/page.tsx`).
2. Reusing builder components where appropriate.
3. Integrating with your own backend APIs for tasks and session data.

---

## 5. AI & Sandbox APIs

The client-facing React components interact primarily with Next.js API routes under `app/api/*`. Below is a conceptual overview rather than an exhaustive reference.

### 5.1 Scraping & discovery

```http
POST /api/search
Content-Type: application/json

{
  "query": "stroop reaction time game"
}
```

Returns a list of candidate sites with metadata (URL, title, description, optional screenshot).

```http
POST /api/scrape-website
POST /api/scrape-url-enhanced
POST /api/scrape-screenshot
```

These routes:

- Accept a URL.
- Use Firecrawl and other tooling to:
  - Scrape HTML and assets.
  - Extract markdown and structure.
  - Capture screenshots (where supported).

### 5.2 Sandbox lifecycle

Representative routes:

- `POST /api/create-ai-sandbox`
- `POST /api/create-ai-sandbox-v2`
- `GET /api/sandbox-status`
- `GET /api/sandbox-logs`
- `POST /api/run-command`
- `POST /api/install-packages`

These endpoints:

- Spin up or reuse sandbox environments.
- Execute shell-like commands inside sandboxes.
- Monitor Vite/Next dev server status and logs.

### 5.3 AI code generation & application

#### Generate code

```http
POST /api/generate-ai-code-stream
Content-Type: application/json

{
  "prompt": "Create a 2-minute reaction-time game task suitable for early Parkinson's disease.",
  "context": {
    "files": [...],
    "scrapedContent": {...}
  }
}
```

Behavior:

- Streams AI-generated code changes back to the client.
- Uses `lib/context-selector.ts` and related utilities to keep prompts grounded in the current project.

#### Apply code

```http
POST /api/apply-ai-code
Content-Type: application/json

{
  "changes": [
    {
      "path": "src/components/Task.tsx",
      "content": "<new file content>",
      "type": "update"
    }
  ]
}
```

This:

- Updates files in the sandbox file system.
- Triggers dev server reloads where appropriate.

`/api/apply-ai-code-stream` provides a streaming variant with finer-grained status updates.

---

## 6. Building Task / Protocol-Specific Features

MotionLy, as shipped here, is geared toward **rapid task UI prototyping**. To move toward a full research platform:

1. **Define a protocol schema**
   - Protocol metadata (name, diagnosis focus, duration).
   - Task blocks and trial parameters.
2. **Create typed models in your backend** (or a new internal module) for:
   - Patients/participants.
   - Sessions.
   - Trials.
3. **Expose data APIs**
   - `POST /api/sessions` – create a new session.
   - `POST /api/sessions/:id/events` – log trial-level events.
   - `GET /api/patients/:id/timeline` – retrieve longitudinal metrics.
4. **Connect frontend flows**
   - Render patient session UIs using the AI-generated components as building blocks.
   - Post events to your new APIs as the patient interacts with tasks.

> The `docs/architecture.md` file contains a suggested entity-relationship model you can adopt or adapt.

---

## 7. Testing & Quality

### 7.1 Linting

```bash
npm run lint
# or
pnpm lint
```

### 7.2 Existing tests

From `package.json`:

- `npm run test:api` – API endpoint tests.
- `npm run test:code` – Code execution tests.
- `npm run test:all` – Runs the full suite (integration + API + code tests).

### 7.3 Recommended additions

For a clinically-oriented deployment, consider adding:

- **Unit tests** for:
  - Task logic and scoring.
  - Protocol configuration parsing.
- **Integration tests** for:
  - End-to-end task completion flows.
  - Session creation and event logging.
- **Accessibility audits** for:
  - Color contrast.
  - Keyboard navigation.
  - Screen reader compatibility.

---

## 8. Coding Guidelines

- Prefer **TypeScript** over plain JavaScript for new modules.
- Keep components **presentational vs. stateful** where possible; encapsulate complex state in hooks or container components.
- For new APIs:
  - Use typed request/response payloads (e.g., with `zod` for validation).
  - Avoid leaking implementation details to clients.
- When working with AI prompts:
  - Keep instructions explicit and idempotent where possible.
  - Include source-of-truth references (e.g., task schema definitions) to minimize hallucinations.

---

## 9. Contributing & Support

- See [`CONTRIBUTING.md`](../CONTRIBUTING.md) for contribution flow and expectations.
- See [`SECURITY.md`](../SECURITY.md) for how to report vulnerabilities.
- Use GitHub issues for:
  - Bugs.
  - Feature requests.
  - Discussion of research/clinical extensions (tag with `research` or `clinical` where relevant).

Thank you for helping make MotionLy a stronger tool for patients, clinicians, and researchers. 🧠✨

