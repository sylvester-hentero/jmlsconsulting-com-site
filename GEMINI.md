# JMLS Consulting Website (`jmlsconsulting-com-site`) — Antigravity Instructions (`GEMINI.md`)

- **Repository:** `https://github.com/sylvester-hentero/jmlsconsulting-com-site.git`
- **Stack:** Cloudflare Pages / Workers static site + Functions (`wrangler.toml`, `functions/`, `index.html`, `app.js`, `styles.css`).

## GitHub Sync & Antigravity Web Edition Handoff
1. **Start Every Session Synced:** Pull latest `origin/main` (`git pull --ff-only`) and read `GEMINI.md`, `AGENTS.md`, `README.md`, and `CHANGELOG.md` (if present) before making edits.
2. **Persist State on Disk:** Record code, config, build, and deployment changes in `CHANGELOG.md` with explicit status (`IN_PROGRESS`, `BUILT_LOCALLY_NOT_DEPLOYED`, or `DEPLOYED`) and deployment targets — never rely solely on chat history.
3. **Always Push Completed Work to GitHub:** Because this project is managed across both local machines and **Antigravity Web Edition**, every completed task or milestone MUST leave `origin/main` clean and up to date (`git status` clean, all verified changes + `CHANGELOG.md` committed and pushed via `git push origin main`) so Antigravity Web Edition can take over seamlessly.
4. **Never Commit Secrets or Ignored Artifacts:** Never commit `.env`, `.dev.vars`, `.wrangler/`, or private keys.