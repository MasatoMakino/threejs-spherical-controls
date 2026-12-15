# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.

## Runtime environment

The library runs in browsers, bundled with Three.js. Node.js execution is out of scope. When you add a dependency for development or testing, add it as a development dependency (`pnpm add -D`).

## DevContainer

Run `pnpm` and `node` only inside the DevContainer, through `devcontainer exec --workspace-folder .`. Do not run them on the host. The container has no Git, so run Git on the host.

Each worktree has its own DevContainer. In a new worktree, run `devcontainer up --workspace-folder .` once before the other commands.

The pre-commit hook fixes and lints staged files with Biome in the container and stages them again. A lint error stops the commit. For a partially staged file, the hook stages the whole file, including unstaged changes.
