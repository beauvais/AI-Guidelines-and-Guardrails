# Antigravity Rules Pack

Version: v4

## Files and Target Locations

| File | Target path | Scope |
| --- | --- | --- |
| [GEMINI.md](./GEMINI.md) | `~/.gemini/GEMINI.md` | Global, applies to every project. No frontmatter. |
| [business-research.md](./business-research.md) | `~/.gemini/config/rules/business-research.md` | Global modular rule. Frontmatter is REQUIRED or the file is silently discarded. |
| [astro.md](./astro.md) | `~/.gemini/config/rules/astro.md` | Global modular rule (applies to any Astro repo on this machine). Frontmatter is REQUIRED or the file is silently discarded. |
| [AGENTS.md](./AGENTS.md) | `<any-repo>/AGENTS.md` | One per repo (including Astro repos, since generic Astro rules live globally). Always active. No frontmatter. If a repo already has an `AGENTS.md`, merge missing fields rather than overwriting. |

## Changelog
- v1: original pack (four files, ChatGPT/user draft).
- v2: consolidated to one doc, scoped by Antigravity file location, generic style rules cut, frontmatter added to modular rule.
- v3: failure handling made conditional with a retry stop; verification may infer commands from project config (flagged as inferred); evidence labeling applies when it affects a decision and always flags inferences; added "no retyped numbers" rule; project-facts template generalized.
- v4: scoped "Done means verified" to code, config, and file-modification tasks (kept "Numbers" strict and unchanged); extracted generic Astro rules into a global glob-triggered modular rule (`~/.gemini/config/rules/astro.md`); unified the per-repo `AGENTS.md` template and documented the `### Commands` merge for `zach-beauvais-photography-astro/AGENTS.md`.

## Notes on v4 changes
- `~/.gemini/GEMINI.md`: Added one scoping bullet at the top of `## Done means verified` so pure Q&A or advisory turns aren't forced into a diff/command summary footer. `## Numbers` is unchanged (no mental arithmetic under any circumstances).
- `~/.gemini/config/rules/business-research.md`: Unchanged from v3.
- `~/.gemini/config/rules/astro.md`: New global modular rule. Moved the 5 `# Astro rules` bullets out of v3's `<astro-repo>/AGENTS.md` into a glob-triggered global rule (`globs: "**/*.astro, astro.config.*"`) so they load automatically across all Astro projects on this machine without spending context in non-Astro repos.
- `<any-repo>/AGENTS.md`: Replaced the separate `<astro-repo>/AGENTS.md` and `<any-other-repo>/AGENTS.md` templates with one unified per-repo template, since generic Astro rules now live globally.
- Existing repo merge note (`zach-beauvais-photography-astro/AGENTS.md`): Do not overwrite the existing file (it already holds the project brief, voice, copydeck workflow, Astro 6 gotchas, and a `GEMINI.md -> AGENTS.md` symlink). When applying, merge only this `### Commands` block (from `package.json`) under `## Architecture & Key Gotchas`:
  - Install: `npm install`
  - Development: `npm run dev`
  - Build: `npm run build`
  - Preview: `npm run preview`
  - Tests: N/A
  - Lint / type check: N/A
