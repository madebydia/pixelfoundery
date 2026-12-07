# AGENTS.md — orientation for agents working in this repo

Pixel Foundery ([madebydia.com/pixelfoundery](https://madebydia.com/pixelfoundery/))
turns a kid's age + interest + project type into a ready-to-paste AI prompt
that produces a single-file HTML app. Single `index.html`, zero dependencies,
no build step. This repo is the static/forkable version AND the live site.

## Working here

- One page: `index.html`; `llms.txt` is the machine summary; `og-image.png`
  is the social image (1200x630 band).
- Test by serving the folder: age/interest/type pickers, prompt generation,
  copy, custom interest, validation, empty states; desktop + mobile; zero
  console errors.
- After pushing, verify the live page reflects the change (Pages builds can
  fail silently).

## Deploy

- Branch-based GitHub Pages from `main`; no workflow file, no CNAME.
- **Naming gotcha:** repo was formerly `pixelfoundery.com`; the Pages path
  follows the repo name, so the site lives at `/pixelfoundery/` (old URLs
  redirect via GitHub). Canonical/og:url/README/llms.txt all use
  `madebydia.com/pixelfoundery` — keep them there.

## Conventions and gotchas

- **Fully static, no AI calls.** The original AI-backed generation (dead
  endpoint + a hardcoded API key in page source) was removed in Nov 2026. The
  key was exposed and should be rotated regardless — never put keys or
  endpoints back into page source.
- Plausible is the only analytics (added Nov 2026).
- Template content: every generated prompt must yield a touch-friendly,
  single-file HTML project with Web Audio sound effects and no reading
  required. Template count claims ("25+", category table) must match the
  actual templates in `index.html`.
- No robots/sitemap — single page (moot).
