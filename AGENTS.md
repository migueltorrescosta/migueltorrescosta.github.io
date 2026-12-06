# blog

Jekyll 4 site, live at https://blog.mptc.uk. `README.md` covers the deploy (merging to `main` deploys), the local build, the Goodreads fallback and the React recompile command: read it first.

## Quality gates

Run the Jekyll build before pushing. On fugaku Ruby is not installed, so run it in Docker from the checkout:

```bash
docker run --rm -u "$(id -u):$(id -g)" -e HOME=/tmp -e BUNDLE_PATH=/site/vendor/bundle -v "$PWD":/site -w /site ruby:3.3 bash -c 'bundle install && bundle exec jekyll build'
```

In a worktree without network, mount the main checkout's `vendor/` (add `-v <main checkout>/vendor:/site/vendor`) so bundle install runs offline.

CI (`ci.yml`) runs on every pull request, drafts included, and on every push: the Jekyll build and a check that `assets/react_components` matches what Babel generates from `_react_src`. Its `ci` job is the check the ruleset requires. Push only once the local build passes.

## Conventions

- Theme written for this site (no theme gem); the whole stylesheet is `css/style.scss`. No external font or icon requests: fonts live in `fonts/`, icons are inline SVG.
- Post front matter: `category:` is one of `topics:` in `_config.yml`; `description:` is a one-line summary.
- Never edit `assets/react_components/*.js`: edit `_react_src/*.jsx`, recompile (README) and commit both.
- Goodreads: don't spoof browser user agents to probe the widget. If the widget dies, the alternatives are Hardcover (token as a GitHub secret) or Open Library.
- Work tracking: beads, as described in ~/projects/CLAUDE.md (PR bodies name the bead ids).
