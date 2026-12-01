---
trigger: glob
globs: "**/*.astro, astro.config.*"
description: "Astro static-first, SEO, accessibility, and build verification rules."
---

# Astro rules
- Follow the installed Astro version and its matching docs. Check `package.json` first.
- Default to static output and zero client JS. Add a `client:*` island only when interactivity requires it.
- Preserve existing SEO metadata, canonical URLs, URL structures, and integrations unless I request changes.
- Keep semantic HTML, a logical heading order, alt text on meaningful images, and keyboard-reachable controls.
- After meaningful changes, run `npm run build` and report errors and warnings as they appear.
