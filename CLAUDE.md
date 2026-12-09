# CLAUDE.md

Personal portfolio site (felipegaravelli.com), Jekyll. Started from al-folio but
diverged. This repo is the source of truth, not al-folio's docs. Cleanup work is
usually _removal_.

## Local dev

A container is always running: `pepogaragithubio-jekyll-1` from
`docker-compose.yml` (image `amirpourmand/al-folio:v0.14.6`), serving
http://localhost:8080 with live reload. It auto-restarts on `_config.yml` edits.
Don't start or rebuild containers; there's no usable local Ruby (system 2.6).

```bash
docker logs --tail 60 pepogaragithubio-jekyll-1   # build result / errors
npx prettier . --check                            # CI gate; --write to fix
```

The container only mounts the main checkout. Changes in `.claude/worktrees/`
aren't served; ask before working there.

## Verifying changes

No test suite. Verified = the container log shows a clean rebuild **and** the
page in `_site/` (or :8080) looks right. A build can succeed while producing an
empty page. Show me the log output, don't just assert. Run prettier before
saying a change is ready.

## Deployment

Push to `main` → "Deploy site" (`deploy.yml`, path-filtered) builds with
`JEKYLL_ENV=production`, runs purgecss on `_site/`, and pushes `_site/` to
`gh-pages`, which GitHub Pages serves. Purgecss doesn't run locally, so
dynamically added CSS classes can vanish in production.

Also on push: Prettier, Update TOCs (fails on GitHub rate limits, not real bugs),
lychee on the live site after deploy. Axe is manual only. To debug:
`gh run list --limit 5`, then `gh run view <id> --log-failed`; find the first
real error, explain it, propose a fix.

## Hard rules

- **Never commit or push.** I review, commit and push.
- **Never run `bin/deploy` or touch `gh-pages`** unless I ask by name.
- **Never hand-edit `_site/`.**
- Don't remove or rename `CNAME` or `robots.txt`.
- Don't reintroduce deleted al-folio files. If something seems missing, ask.
- Design/layout changes: propose first. Reuse existing styles. Don't invent
  facts about my experience or projects.

## Deleting files

al-folio wiring is often dynamic (`_config.yml` toggles, computed `include`
names, `layout:` lookups), so static analysis gives false positives. Split
candidates into **definitely unreferenced** and **referenced only dynamically**;
never delete the second group without asking. Small batches, check the build
after each, then stop so I can review and commit.

## Gotchas

- `.git-blame-ignore-revs` hides reformat commits; don't judge liveness by blame.
- `.prettierignore` covers minified/vendored files and `_scripts/*`; don't
  reformat those.
