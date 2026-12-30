# CLAUDE.md

tebo.dev — a static resume page. Plain HTML, no JavaScript. `css/site.css` is
compiled from `scss/site.scss` and **committed**, so there is no build step at
deploy time. To recompile:
`bunx sass --no-source-map scss/site.scss css/site.css`

## Read DEPLOYMENT.md before touching anything that ships

[`DEPLOYMENT.md`](DEPLOYMENT.md) has the target URL, the trigger and the rules.
The short version:

- Production is https://tebo.dev
- The default branch is **`master`**, not `main`
- `push to master` -> **production, immediately**. One environment, deliberately.
- `css/`, `img/` and `writing/` ship; `scss/` does not.

## Hard rules

- **This repository is public.** Nothing secret goes in it.
- **Never SSH as root to deploy**, never `git pull` on the server, never edit
  files on the box — the next deploy erases them.
- **If you regenerate `css/`, commit the output.** The server does not build.
