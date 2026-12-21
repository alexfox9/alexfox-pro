# Portfolio redesign: local review

This branch reworks Alex’s homepage, Work index, About page, and the EasyPaste case study. Existing EasyPaste product, support, and privacy URLs remain in place. The redesigned site is for local review only. Search indexing remains disabled; no public release or availability is implied.

## Run it locally

From this worktree:

```sh
npm ci
npm run check
npm run build
npm run preview -- --host 127.0.0.1 --port 4328
```

Open http://127.0.0.1:4328/ on the same Mac. The portfolio and case study are at / and /work/easypaste/. If the preview is already running, open the URL without starting another process. To stop the preview, use `npm run preview -- stop`. For live editing, stop the preview and use `npm run dev -- --host 127.0.0.1 --port 4328`.

## Evidence and assets

- EasyPaste design decisions come from the app’s `CHANGELOG.md`, `docs/UX-PORTFOLIO-REFERENCE.md`, and `docs/product-rules.md`. The case study distinguishes Alex’s hands-on testing and product decisions from Codex-assisted implementation and automated tests. It does not present participant counts, time savings, or usability metrics.
- The app images use the approved EasyPaste capture set and its source captures with fictional text. The Text Select .click card uses an illustration of a hyphenated term, not a simulated app screenshot or an unverified claim about store availability.
- No recruiter email address or résumé is listed because no public version was approved. Add those only once Alex supplies the intended public details.

## Review

The production-style static preview keeps the same nested product routes and Help anchors. Chrome desktop and narrow widths were checked. The branch is saved locally; it is not connected to a new deployment.
