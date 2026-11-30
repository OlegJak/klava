# Instructions for Claude

- The site is published with GitHub Pages from the `main` branch (folder `/`): https://olegjak.github.io/klava/
- Work happens locally: after a change, open `index.html` in the browser
  so the user can check the result (`start index.html` on Windows, `open index.html` on macOS).
- After changing `style.css`, `data.js` or `app.js`, increase the `?v=` number on their links in `index.html`,
  otherwise the browser shows the old cached version.
- Once the user has checked the change, push it to `main` (`git push origin HEAD:main`)
  so it appears on the site. If git is not available, the user uploads the files to `main` through the GitHub website.

## Agent skills

### Issue tracker

Issues live in GitHub Issues for `OlegJak/klava` (via the `gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-role vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
