# Jarvis

Level: Runs for people

Read [AGENTS.workflow.md](AGENTS.workflow.md) before starting. The project rules there apply to every agent.

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/shell.md`, `code/swift.md`, `code/typescript.md`.

## Commands

```bash
swift test --package-path packages/AgentCore && swift test --package-path packages/Bus
```

## Map

`App/` owns macOS integration, `packages/` holds Swift services, `webview/` renders the UI and `mcp-servers/` hosts tools.

## Traps

Test with fixtures. Access to the microphone, camera or clipboard needs explicit user intent.

## Code commenting style

Follow the [commenting guide](.planning/code-commenting-guide.md). Explain the reason for a constraint in plain language. Put plan and audit IDs in parentheses at the end.
Use file headers for context and `///` for public types and methods. Document actor isolation, lifetime and single-writer rules on the type.
Use a diagram or a “Before you edit” block for tricky interactions, short inline comments for surprises and `// MARK: -` for navigation.
Remove stale or redundant comments in the same change. Link each `TODO` and `FIXME` to its issue.

## Differences

Reference the tracking issue in each commit. The forge names `develop` as the default branch. Use it as the base for new work unless the project specifies a different target.
