# AI-Guidelines-and-Guardrails

Reusable scope, guidelines, and guardrails for AI coding and research assistants, organized by tool.

## Repository Contents

Currently includes a rules pack for **Antigravity** (v4). Additional tools can be added as separate top-level folders.

### [Antigravity](./Antigravity/README.md) (v4)

| File | Scope | Target location | Summary |
| --- | --- | --- | --- |
| [README.md](./Antigravity/README.md) | Documentation | — | Pack overview, target paths, changelog (v1–v4), and repo merge notes. |
| [GEMINI.md](./Antigravity/GEMINI.md) | Global (always active) | `~/.gemini/GEMINI.md` | Core operating rules: communication, evidence and accuracy, numeric calculation via code, working method, safety, Git hygiene, and verification before completion. |
| [business-research.md](./Antigravity/business-research.md) | Global modular (`model_decision`) | `~/.gemini/config/rules/business-research.md` | Rules for vendor, pricing, tax, purchase, and financial decision research (primary sources, total cost, scenarios, jurisdiction flags, alternatives). |
| [astro.md](./Antigravity/astro.md) | Global modular (`glob`) | `~/.gemini/config/rules/astro.md` | Rules triggered on `**/*.astro` and `astro.config.*`: static-first output, SEO/URL preservation, accessibility, and `npm run build` verification. |
| [AGENTS.md](./Antigravity/AGENTS.md) | Per-repository (always active) | `<repo>/AGENTS.md` | Project-facts template covering purpose, stack, commands, deployment, directory layout, and known gotchas. |

## Usage

1. Copy the global files from [`Antigravity/`](./Antigravity/) into the target locations listed in [`Antigravity/README.md`](./Antigravity/README.md).
   - Keep the YAML frontmatter in modular rules (`business-research.md`, `astro.md`) — Antigravity silently discards modular rules without it.
   - Do not add frontmatter to `GEMINI.md` or `AGENTS.md`.
2. Copy [`Antigravity/AGENTS.md`](./Antigravity/AGENTS.md) into individual repositories and fill in the project facts. If a repository already has an `AGENTS.md`, merge missing fields rather than overwriting it.

See [`Antigravity/README.md`](./Antigravity/README.md) for version history and repository-specific merge notes.

## License

Licensed under [Creative Commons Attribution 4.0 International (CC-BY-4.0)](./LICENSE).
