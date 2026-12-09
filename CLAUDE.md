# CLAUDE.md

## Overview

Personal academic/portfolio site (felipegaravelli.com), Jekyll, built on the
al-folio theme. I've been stripping out theme features I don't use. Work in
this repo is usually _removal_, not addition.

## Commands

```bash
bundle exec jekyll serve                          # local, live reload, :4000
bundle exec jekyll build                          # build into _site/
JEKYLL_ENV=production bundle exec jekyll build    # matches CI/deploy
npx prettier . --check                            # CI formatting gate
npx prettier . --write                            # fix formatting
docker compose -f docker-compose-slim.yml up      # no local Ruby, serves on :8080
```

## Verifying changes

There is no test suite. A change is verified by `bundle exec jekyll build`
succeeding **and** by checking the resulting `_site/` output — a build can
succeed while silently producing an empty or broken page. Always show me the
build result, not an assertion that it worked.

CI additionally runs prettier, lychee link checking, axe accessibility, and
CodeQL. Run prettier before proposing a commit.

## Hard rules

- **Never push.** Not to `main`, not anywhere. I push, after review.
- **Never run `bin/deploy` or touch `gh-pages`** unless I explicitly ask by
  name. It force-pushes and rewrites that branch.
- **Never hand-edit `_site/`** — generated output.
- Don't remove or rename `CNAME` or `robots.txt`. They're live DNS / SEO
  dependencies, not clutter.
- Don't reintroduce al-folio theme files I've deleted. If something appears
  missing, it was probably removed on purpose — ask.

## Deleting files

Most of what I'm removing is unused upstream theme code. Static reference
analysis produces false positives here, because a lot of al-folio's wiring is
dynamic: `_config.yml` toggles, Liquid `include` with computed names, and
front-matter `layout:` lookups.

So: sort deletion candidates into **definitely unreferenced** and **referenced
only dynamically**, and never delete from the second group without asking.
Delete in small batches, build after each batch, commit each batch separately.

## Gotchas

- Several `_plugins/` hit the network at build time (Google Scholar and
  InspireHEP citation counts, external RSS posts, third-party asset
  vendoring). Builds can be slow or fail offline; that's usually not a code
  bug.
- `.git-blame-ignore-revs` exists. Reformatting commits are excluded from
  blame — don't use `git blame` output alone to judge whether code is live.
- `.prettierignore` covers generated/minified assets, `_scripts/*`, and
  vendored files like the distill template. Don't reformat those.
