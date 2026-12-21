# AGENTS.md

Operating rules for agents working in the GitOPS environment.

## Checkout

- Work from the existing checkout in the task environment. Create a Git worktree only when explicitly requested.
- At task start, run `git status --short --branch` and `git ls-files`. Identify the current product workflow from the tracked files.
- The verified baseline is an AI Studio README. When the repository gains an application, use its documented tooling, lockfiles, and checks.

## Remote access

- If remote access is required, verify it with a read-only command against the target repository's configured remote and the ref the task requires, before depending on it: `GIT_TERMINAL_PROMPT=0 git ls-remote --exit-code origin refs/heads/<required-ref>`, run in that repository's checkout. A successful check against the GitOPS checkout's origin proves nothing about a product repository.

## Cross-repository work

- Start from repository links and dependency references in GitOPS and in the request.
- If needed, list repositories visible to the request under the GitOPS owner via the GitHub API, following pagination.
- Confirm relatedness from READMEs, manifests, CI references, or explicit direction. Shared ownership alone is insufficient.
- Inspect only the repositories the task needs. An API response reflects only the repositories visible to that request.

## Verification

- Verify live before asserting state: a stale preview or summary is not proof. A current, live file read does establish file contents when that is what was requested.
- Run the most direct check available and report what it actually showed.
- When a check cannot run, say what is missing instead of claiming completion.

## Per-repository commands

- ARTEX_Android_rs: `./build-android.sh`; `cargo test --manifest-path core/Cargo.toml`. Requires JDK 21, Android SDK platform 35, build tools 35.0.0, NDK 27.2.12479018, Rust Android targets, `ANDROID_HOME`.
- smithery-registry-mcp: `npm test` on Node 24.22.3. Code is on `rewrite/official-mcp-registry`, not `main`.
