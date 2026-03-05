# Contributing to MotionLy 🧠🎮

Thank you for your interest in contributing to MotionLy!  
This project combines modern AI tooling with research-based gamified tasks for neurodegenerative disease monitoring. Thoughtful contributions—code, documentation, design, or research insights—are all welcome.

---

## How to Get Started

### 1. Ask first (recommended)

Before starting major work, please open an issue to:

- Propose a **new feature** or improvement.
- Discuss a **breaking change** or significant refactor.
- Clarify **research/clinical assumptions** that may affect design.

This helps avoid duplicate work and aligns changes with MotionLy’s goals.

### 2. Fork and branch

1. Fork the repository to your own GitHub account.
2. Create a feature branch from `main`:

```bash
git checkout main
git pull origin main
git checkout -b feature/my-meaningful-branch-name
```

Use descriptive branch names (e.g., `feature/patient-timeline`, `fix/sandbox-timeout`, `docs/expand-architecture`).

---

## Development Workflow

### 1. Setup

Follow the steps in [`README.md`](README.md) to:

- Install dependencies (`pnpm install` or `npm install`).
- Configure `.env.local` with your AI, sandbox, and scraping keys.
- Run the dev server:

```bash
pnpm dev
# or
npm run dev
```

### 2. Code style & linting

MotionLy uses:

- **TypeScript** for type safety.
- **Next.js 15** App Router.
- **ESLint** with `eslint.config.mjs`.
- **Tailwind CSS** and custom CSS for styling.

Before opening a PR, please run:

```bash
npm run lint
```

or the equivalent `pnpm` command:

```bash
pnpm lint
```

Fix any reported issues where possible.

### 3. Testing

The repository includes basic test commands for API endpoints and code execution:

```bash
npm run test:api
npm run test:code
npm run test:all
```

When adding or changing functionality:

- Prefer to add or extend tests that cover your change.
- Ensure all existing tests continue to pass.

---

## Pull Request Guidelines

- **Small, focused PRs** are easier to review and merge.
- Keep your PR description clear and structured:
  - **What** you changed.
  - **Why** you changed it (including any research/clinical rationale, if applicable).
  - **How to test** the change (steps + expected outcome).
- Link to relevant issues using GitHub keywords (e.g., `Fixes #123`, `Closes #45`).
- If your change touches UX, consider adding a screenshot or short description of the new flows.

### Commit messages

Use clear, conventional-style messages when possible:

- `feat: add patient timeline view`
- `fix: handle sandbox timeout edge cases`
- `docs: expand architecture overview`

---

## Issue Reporting

If you run into a problem:

1. **Search existing issues** to see if it’s already reported.
2. If not, open a new issue and include:
   - Steps to reproduce.
   - Expected vs actual behavior.
   - Environment details (OS, Node version, browser, etc.).
   - Screenshots or logs if relevant.

Please avoid sharing **any real patient data** or sensitive information in issues or PRs.

---

## Research & Clinical Contributions

If you have expertise in neurology, neuropsychology, physiotherapy, or digital health:

- You can help refine **task designs**, **outcome metrics**, and **protocol templates**.
- Suggest new task paradigms or improvements to longitudinal tracking.
- Flag any assumptions that are clinically unrealistic or potentially harmful.

Open a discussion or issue tagged as `research` or `clinical` to start the conversation.

---

## Code of Conduct

By participating in this project, you agree to uphold our [Code of Conduct](CODE_OF_CONDUCT.md).  
We are committed to fostering a friendly, inclusive, and respectful community.

---

## Security & Privacy

- Do **not** commit real patient or participant data.
- Do **not** publish private keys, API tokens, or secrets in PRs.
- If you believe you have found a security issue, please follow the process in [`SECURITY.md`](SECURITY.md) rather than opening a public issue.

---

## Thank You

Your contributions—whether in code, design, research insight, or documentation—help push MotionLy closer to being a meaningful tool for people living with neurodegenerative diseases and the clinicians who support them. 💙

