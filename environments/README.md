# Environments

Toolchain and check definitions for the repositories GitOPS covers. Versions are pinned to what the repositories themselves document and what has been verified live. When a repository changes its documented toolchain, update this file in the same change.

## Shared notes

- Verify remote access read-only before depending on it.
- Verify live before asserting any version or check result.

## ARTEX_Android_rs

- Language: Kotlin UI, Rust core.
- Requires: JDK 21; Android SDK platform 35; build tools 35.0.0; NDK 27.2.12479018; Rust with `aarch64-linux-android` and `x86_64-linux-android` targets; `ANDROID_HOME` set to the SDK.
- Build: `./build-android.sh` (builds the Rust core for both targets, copies `libartex_core.so` into `app/src/main/jniLibs`, then `./gradlew assembleDebug`). Debug APK: `app/build/outputs/apk/debug/app-debug.apk`.
- Test: `cargo test --manifest-path core/Cargo.toml`.
- Notes: targets ARTEX v0.7.0 (commit `22ae88afabf66e47e73644a0528d8b427c4c80b8`); requires a publicly trusted HTTPS certificate; credentials and bearer tokens are held in memory only. License AGPL-3.0.

## smithery-registry-mcp

- Language: TypeScript/Node.
- Requires: Node 24.22.3; `npm test` (35 tests, one optional live check skipped).
- Note: the implementation lives on branch `rewrite/official-mcp-registry`; `main` holds only a README and `.gitignore`. PR #4 (draft) adds the stdio registry-snapshot tasks pilot. Pinned dev dependencies: `@modelcontextprotocol/client` 2.4.0, `@modelcontextprotocol/ext-tasks` 0.2.3.

## Known gaps

- There is no tested setup script yet. This spec is the source of truth for one; a script should be added only after the pinned versions above are confirmed in a clean environment.
- smithery-registry-mcp has no code on `main`; environment work should target `rewrite/official-mcp-registry` until it merges.
