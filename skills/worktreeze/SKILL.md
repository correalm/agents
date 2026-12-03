---
name: worktreeze
description: Create a git worktree that shares installed dependencies (node_modules, gems, venvs) and ignored config/env files with the main checkout, on the host and inside Docker. Use when the user asks to do work "in a worktree", or to remove one.
argument-hint: (branch name, optional)
---

# Worktreeze

Create a worktree that reuses the main checkout's dependencies and config. Never install dependencies or copy env files into it: link them.

`<main>` is the main checkout root (`git rev-parse --show-toplevel` from the main checkout). `<base>` is the default branch (`git symbolic-ref --short refs/remotes/origin/HEAD`, minus `origin/`).

## Create

1. Put the worktree **inside** the main checkout, at `<main>/.claude/worktrees/<slug>`. A Docker bind mount of `<main>` then also covers the worktree, so the running containers can use it.
   - If `git check-ignore -q .claude/worktrees/x` fails, add `.claude/worktrees/` to `.git/info/exclude` (not to `.gitignore`, so the repo does not change).
2. If the branch already has a worktree (`git worktree list`), do not make a new one. Change the existing one to this setup: `git worktree repair --relative-paths <path>` (this changes all worktrees of the repo, which is safe), then do steps 3–6. Replace a copied config with a link only if `diff -q` shows it is the same as the file in `<main>`; if not, ask the user.
   Otherwise, `git fetch origin <base>`, then:
   `git worktree add --relative-paths -b <branch> .claude/worktrees/<slug> origin/<base>`
   `--relative-paths` (git 2.48+) lets git work in the worktree from inside a container too. On older git, omit it and tell the user that git commands in the container will fail for the worktree.
3. Find what to share. In `<main>`, list the ignored paths: `git ls-files --others --ignored --exclude-standard --directory`. Pick:
   - **Dependency dirs** that are installed on disk: `node_modules` (also nested ones, e.g. `frontend/node_modules`), `vendor/bundle`, `.venv`, `Pods`, etc.
   - **Config the app needs to boot**: `.env*` files, and ignored config files (usually the ones with a tracked `.sample` / `.example` sibling, e.g. `config/database.yml`).
   - Skip build output, caches, logs, `tmp/`, coverage, and anything in `.claude/`.
4. Link each picked path from the worktree to `<main>` with a **relative** symlink, made from the link's own directory. Example for `config/database.yml`:
   `cd <worktree>/config && ln -s ../../../../config/database.yml database.yml`
   Relative links resolve the same way on the host and in the container. Absolute host paths do not exist in the container. The number of `../` is the link's depth in the worktree plus 3 (for `.claude/worktrees/<slug>`).
5. Check: `test -L <link> && test -e <link>` for each link, and `git status --short` in the worktree is empty. An ignore pattern with a trailing slash (`node_modules/`) matches only directories, not symlinks. If a link shows as `??`, add its path (e.g. `/fb-frontend/node_modules`) to `<main>/.git/info/exclude`.
6. Compare the dependency manifests with `<main>` (`package.json`, lock files, `Gemfile*`, `requirements*.txt`, etc.). If one differs, tell the user that the shared dependencies can be out of date. Do not install in the worktree.

## Docker

- Dependencies baked into the image (e.g. `bundle install` in the `Dockerfile`) are already shared: the worktree runs in the same container.
- Run commands in the main checkout's running container, from the worktree path inside the mount. Find the mount target in `docker-compose.yml` (`volumes: - .:<mount>`):
  `docker compose -f <main>/docker-compose.yml exec -T <service> bash -c 'cd <mount>/.claude/worktrees/<slug> && <command>'`
- Do not start a second compose project from the worktree. It would start duplicate databases and ports.
- A dependency dir that lives in a named volume (e.g. `- node_modules:/app/node_modules`) is not on the host, so a symlink cannot reach it. Tell the user, and run that part only from the main checkout path.

## Run specs

Run the spec command from the worktree root as usual (on the host, or in the container as above). If the app fails to boot on a missing env var or config file, a link is missing. Go back to Create step 3.

## Remove

1. Remove the symlinks first: `rm <link>` for each one (no trailing slash, no `-r`, so the targets in `<main>` stay safe). Name each link explicitly. Never use `find -type l` to remove them, because the repo can track its own symlinks (e.g. `Gemfile.next`); if one is removed by mistake, `git checkout -- .` restores it.
2. `git worktree remove .claude/worktrees/<slug>` from `<main>`.
3. Delete the branch only if the user asks.
