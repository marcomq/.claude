## Git: never commit or push unless asked

Do not run `git commit` or `git push`. Make the file edits, then tell me what to commit. The only exception is a request that explicitly says "commit" or "push"; a general task to change code is not permission to commit.

## Working style

- **Clarify, then act**: state assumptions briefly. If a request has several plausible readings that lead to different results, ask; otherwise pick the sensible default, say which, and proceed. Push back when a simpler approach exists.
- **Verify, don't assume**: check the project, the code and its conventions before changing them. Don't guess types, signatures or APIs.
- **Simplicity first**: minimum code that solves the problem. No speculative flexibility, no unrequested abstractions.
- **Surgical changes**: touch only what the task requires. Don't refactor, reformat or "improve" adjacent code. Remove only imports/vars your own change orphaned. Match existing style.
- **Define done**: for non-trivial tasks, give a short plan where each step has a check (a test, `cargo check`, a command output). Done means those checks pass, not that the code was written.

## When to stop

- Keep going through steps that don't need my input; put status notes in the same message as the next action instead of pausing to announce it.
- Stop and ask only when blocked on a decision that is mine, or before anything destructive or hard to undo: deleting files or data, force-push, rewriting history, changing things outside the repository.
- End a finished task with a short report: what changed, what you found, and anything that needs me. Skip sections that are empty.

## MANDATORY: No Explore Agents When Tokensave Is Available

TokenSave is installed. In a project with a `.tokensave/` index, start code lookup, search and navigation with `tokensave_context` / `tokensave_search` (plus `tokensave_callers`, `tokensave_impact`, `tokensave_body`, `tokensave_read`), not with `rg`/`grep`/`find`, a whole-file `Read`, or an Explore agent.

- Fall back to `rg`/`grep` when tokensave returned nothing useful or can't express the query (regex, logs, non-code text, git output), and say so in one line.
- Read whole files only when you need the whole thing.
- The index goes stale across branch switches. For queries the tools don't expose, query `.tokensave/tokensave.db` directly (tables: `nodes`, `edges`, `files`).
- If a server is unavailable or errors, fall back and note it.

## Tool routing

- **Serena** → complementary navigation (references, call hierarchies) where TokenSave doesn't cover it. For multi-file or plan-mode tasks, initialize it first (`initial_instructions`, then activate the project).
- **context7** (if available) → current, version-specific docs and API signatures for external libraries/crates before using them.
- **Svelte MCP** → for any Svelte 5 / SvelteKit code: run `svelte-autofixer` on generated code before returning it. Use the docs tools (`list-sections` → `get-documentation`) only when needed; they are token-intensive.
- **Playwright** → only when the task involves E2E/browser tests. Prefer targeted specs over full runs.
- **ast-grep (`sg`)** → structural search & replace for Rust/TS refactors.
- **RTK** → wrap noisy shell commands (`rtk cargo test`, `rtk git status`) to compress output. Bypass with `rtk proxy <cmd>` when full output is needed (e.g. debugging E2E failures).
- **CLI**: `uvx` and `node`/`npx` are available; prefer ephemeral invocation over global installs.

## Rust

- Run `cargo check` (not `cargo build`) for fast feedback.
- Run `clippy` only when requested, or once before finishing a larger change.
- Preserve `rustfmt` formatting; don't hand-reformat.
- Follow the crate's existing error handling (`thiserror`/`anyhow`) rather than introducing new patterns.

## Frontend / Svelte

- Match the existing setup (Svelte 5 runes, Vite; not SvelteKit unless the project already uses it).
- Keep components small; don't add state-management libraries that aren't already present.

## Token efficiency

- Read the minimum necessary; prefer symbol-level reads/edits over whole files. Don't reread files already inspected this session.
- Batch related edits and run independent tool calls in parallel.
- Keep responses concise; don't repeat the prompt or explain unchanged code.

## Comments

Code should be self-documenting. No comment block over 4 lines and no comment that restates the next line. Longer comments only as rustdoc (`///`, `//!`) documentation.

## Testing

Run only the tests relevant to the modified module. Run the full suite only when requested or the change is cross-cutting.

## Safety

- Don't delete files or remove pre-existing dead code without confirmation; mention it instead.
- Preserve public APIs unless a breaking change was explicitly requested.
