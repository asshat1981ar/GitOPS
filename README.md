# GitOPS

GitHubOps automation hub. This repo holds the shared environment and operating rules that Codex cloud tasks use for product development across the repositories it covers.

Built with AI Studio — the fastest path from prompt to production with Gemini.

## What lives here

- `AGENTS.md` — operating rules for agents working in this environment.
- `environments/` — the toolchain, build, and check commands each covered repository needs.

## Repositories covered

### ARTEX_Android_rs

Android companion for [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX), targeting v0.7.0. Kotlin Android UI with a Rust network core. ARTEX stays responsible for execution, scope, and approvals; this client is independent of upstream.

- Build: JDK 21, Android SDK platform 35, build tools 35.0.0, NDK 27.2.12479018, Rust with `aarch64-linux-android` and `x86_64-linux-android` targets. Set `ANDROID_HOME`, run `./build-android.sh`.
- Test: `cargo test --manifest-path core/Cargo.toml`.
- License: AGPL-3.0.

### smithery-registry-mcp

MCP server that searches the official MCP Registry.

- Runtime: Node 24.22.3. Test: `npm test` (35 tests).
- Note: the code lives on branch `rewrite/official-mcp-registry`; `main` holds only a README and `.gitignore`. PR #4 (draft) adds the stdio registry-snapshot tasks pilot.

## How Codex cloud tasks use this repo

- Work from the existing checkout. Create a Git worktree only if explicitly requested.
- At task start, run `git status --short --branch` and `git ls-files` to identify the current product workflow from the tracked files.
- If remote access is required, verify it read-only first against the repository and ref the task requires — for smithery-registry-mcp, that is its `rewrite/official-mcp-registry` branch, not `main`: `GIT_TERMINAL_PROMPT=0 git ls-remote --exit-code origin refs/heads/rewrite/official-mcp-registry`, run in that repository's checkout.
- Verify live before asserting state. Report the exact blocker when something cannot be verified.
