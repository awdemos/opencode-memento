# opencode-memento

<!-- product-intro-video -->
<a href="https://github.com/awdemos/opencode-memento/releases/download/intro-video/awdemos-opencode-memento-intro.mp4?v=3"><img src="https://github.com/awdemos/opencode-memento/releases/download/intro-video/awdemos-opencode-memento-preview.gif?v=3" alt="OpenCode Memento intro video preview (click for full video with sound)" width="100%"></a>

<p align="center"><a href="https://github.com/awdemos/opencode-memento/releases/download/intro-video/awdemos-opencode-memento-intro.mp4?v=3">Watch or download the intro video with sound (MP4)</a> | <a href="https://github.com/awdemos/opencode-memento/releases/download/intro-video/awdemos-opencode-memento-poster.jpg?v=3">Poster image</a></p>
<!-- /product-intro-video -->


An OpenCode plugin that keeps project context alive across sessions. It reads your local OpenCode database and injects a summary of prior work into compaction, which is OpenCode's step of summarizing and shrinking a long session's history so it fits in the model's context window.

This plugin is not affiliated with, endorsed by, or officially supported by OpenCode. It is a third-party community plugin.

## What it does

- Detects projects with meaningful session history and injects relevant prior context when a session is compacted.
- Searches your local OpenCode SQLite database (an embedded local database) for recent sessions, errors, TODO/FIXME comments, decisions, and file changes.
- Optionally delegates search to an external vector retrieval service for conceptually related matches, falling back to SQLite when that service is unreachable.
- Surfaces recurring commands, conventions, boundaries, and anti-patterns found in prior work.
- Experimental skill memory: proposes reusable project skills from session history, lets you seed them by hand, and can promote stable ones into your instruction files.
- Injects static project notes from `.opencode/session-context.json`.

## Why

Long sessions lose detail when they are compacted, especially on projects with a lot of prior work. This plugin:

1. Detects high-activity projects.
2. Searches prior sessions for material that matches the current context.
3. Injects it into the compaction step so the knowledge survives.

The plugin uses the `experimental.session.compacting` hook. That hook may change in future OpenCode versions, and the plugin logs a warning on startup.

## How it works

```
Session created
      |
      v
Count prior sessions for this project
      |
      +-- below minSessions --> no injection
      |
      +-- at or above minSessions
              |
              v
          Search prior sessions (SQLite LIKE, or vector search if enabled)
              |
              v
          On compaction: inject recent sessions, errors, TODOs,
          decisions, file changes, patterns, custom context
```

With vector search enabled, the first compaction after you turn it on extracts message parts, TODOs, errors, decisions, and file changes from the OpenCode database and indexes them into the retrieval service. Later compactions query that service instead of running `LIKE` queries. If the service is unavailable, the plugin falls back to SQLite.

The reason to use vector search is matching: a query about an "authentication problem" can surface a session about a "JWT (JSON Web Token) failure" even when the words do not overlap.

## Installation

The package is not published to npm yet, so install from a local checkout.

```bash
git clone https://github.com/awdemos/opencode-memento.git
cd opencode-memento
bun install
bun run build
```

Then point OpenCode at the checkout with an absolute path in your OpenCode config:

```json
{
  "plugin": ["/absolute/path/to/opencode-memento"]
}
```

A `file://` URL works too:

```json
{
  "plugin": ["file:///absolute/path/to/opencode-memento"]
}
```

Use an absolute path. Relative paths resolve from the config file location (`~/.config/opencode/`), not from your home directory.

## Verifying installation

Restart OpenCode and check the logs:

```bash
cat ~/.local/share/opencode/log/*.log | grep -i memento
```

You should see lines similar to:

```
service=plugin path=opencode-memento loading plugin
service=opencode-memento hook=experimental.session.compacting Using experimental session.compacting hook
```

If you see `Cannot find module`, check the plugin entry in your config:

```bash
cat ~/.config/opencode/opencode.json | grep -A2 plugin
```

## Configuration

Create `.opencode/session-context.json` in your project root. The sample below lists only a few common options; the table afterwards is the full reference.

```json
{
  "minSessions": 5,
  "searchLimit": 3,
  "customContext": [
    "## Project-Specific Notes",
    "- Always follow existing patterns in src/",
    "- Never commit .env files"
  ],
  "dbPath": "~/.local/share/opencode/opencode.db"
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `minSessions` | `5` | Minimum sessions before context injection activates |
| `searchLimit` | `3` | Max prior sessions to reference |
| `maxPatterns` | `12` | Max AGENTS.md patterns to inject (token budget) |
| `maxCustomContextLines` | `20` | Max custom context lines to inject |
| `customContext` | `[]` | Static context lines to always include |
| `dbPath` | `~/.local/share/opencode/opencode.db` | Path to the OpenCode SQLite database |
| `enableErrorPatterns` | `true` | Extract error and failure patterns from session messages |
| `enableTodos` | `true` | Extract TODO/FIXME items from session messages |
| `enableDecisions` | `true` | Extract architectural decisions from session messages |
| `enableFileChanges` | `true` | Show recent file change summaries |
| `maxErrors` | `5` | Max error patterns to include |
| `maxTodos` | `5` | Max TODO items to include |
| `maxDecisions` | `5` | Max decisions to include |
| `maxFileChanges` | `3` | Max file change summaries to include |
| `enableVectorSearch` | `false` | Use an external vector retrieval service for search |
| `vectorSearchUrl` | `http://localhost:8001` | URL of that service |
| `enableSkillMemory` | `false` | Enable the skill-memory subsystem |
| `maxSkills` | `5` | Max skills to inject into compaction |
| `skillConfidenceThreshold` | `0.3` | Minimum relevance score for a skill to be injected |
| `autoPromoteSkills` | `false` | Append high-confidence skills to instruction files automatically |
| `skills` | `[]` | Manually seeded skills |
| `maxReflectionCandidates` | `3` | Max unapproved reflection candidates per session |

`dbPath` supports `~` expansion, so adjust it for your operating system or a custom OpenCode config location.

## Vector search setup

Vector search is handled by [rag-params-finder](https://github.com/neomatrix369/rag-params-finder), an external retrieval service that stores session chunks and answers semantic queries. This repository does not install or run it for you, and the setup steps live in that project's own documentation, so follow it there rather than commands copied into this README. You will need whatever it requires (a Python environment, a container runtime, and a MongoDB instance with vector search support) before it can serve requests.

Once it is running, point the plugin at it:

```json
{
  "enableVectorSearch": true,
  "vectorSearchUrl": "http://localhost:8001"
}
```

The plugin indexes sessions through `POST /sessions/index` and tracks which sessions are already indexed so it does not re-index them. Each later compaction queries the service for errors, TODOs, and decisions, deduplicates the results, and ranks them by relevance score. If the request fails, it falls back to SQLite `LIKE` queries.

| | SQLite (default) | Vector search |
|---|---|---|
| Matching | Exact keyword (`LIKE '%error%'`) | Semantic |
| Query "auth bug" | Matches only "auth" or "bug" | Can match "JWT failure", "login issue", "token problem" |
| Cost | Local database read | Network round trip per query |
| Requires | Nothing extra | A running retrieval service |
| Fallback | Not applicable | Falls back to SQLite on failure |

## Skill memory (experimental)

With `enableSkillMemory` set to true, the plugin keeps a registry of reusable project skills in `.opencode/memento-skills.json`. It can:

- Propose skills by reflecting on recent sessions for repeated TODOs, recurring errors, and normative statements such as "always", "never", or "should".
- Accept manually seeded skills from the `skills` array in `.opencode/session-context.json`.
- Inject relevant skills into compaction under a `### Memento Skills` heading.
- Promote stable skills into your project instruction file (`AGENTS.md`, `CLAUDE.md`, and similar) once they reach high confidence and repeated use.

```json
{
  "enableSkillMemory": true,
  "maxSkills": 5,
  "autoPromoteSkills": false
}
```

Proposed skills are marked `[Proposed]` until you approve them by editing the registry.

## Example output

Illustrative only; the exact wording and ordering are not a stable contract.

```markdown
## Session Context (from opencode-memento)

### Recent Sessions
- ses_abc123 (Feb 22): Implemented JWT auth middleware
- ses_def456 (Feb 21): Refactored API error handling
- ses_ghi789 (Feb 20): Added rate limiting to endpoints

### Known Issues & Errors
- Type error in auth.ts: Argument of type 'string' is not assignable to parameter of type 'number' [JWT Auth] (Feb 22)

### Outstanding TODOs
- TODO: Add refresh token rotation strategy [JWT Auth] (Feb 22)

### Recent Decisions
- Decided to use httpOnly cookies instead of localStorage for token storage [JWT Auth] (Feb 22)

### Recent File Changes
- +450/-120 in 8 files [JWT Auth] (Feb 22)

### Key Patterns from Prior Work
- [Command] Test all: `npm test`
- [Convention] Use TypeScript for all new files
- [Boundary: Never] Commit secrets or `.env` files
- [Anti-Pattern] Using `any` instead of proper types

### Project-Specific Notes
- Always follow existing patterns in src/
- Never commit .env files
```

## Source layout

- `src/index.ts` and `src/plugin.ts`: plugin entry point and hook wiring.
- `src/db.ts`: SQLite queries against the OpenCode database.
- `src/indexer.ts` and `src/vector-client.ts`: chunking, indexing, and vector search client.
- `src/patterns.ts`: command, convention, boundary, and anti-pattern extraction.
- `src/config.ts`: reads `.opencode/session-context.json`.
- `src/skills/`: registry, reflection, injection, and types for skill memory.

## Design docs

- [Design spec](docs/superpowers/specs/2026-07-07-leela-agent-memory-design.md)
- [Implementation plan](docs/superpowers/plans/2026-07-07-leela-agent-memory-implementation-plan.md)

## Development

Prerequisites: Bun, and an OpenCode install to test against. The repository does not pin a minimum OpenCode version, so expect to adjust if the `experimental.session.compacting` hook has changed.

```bash
bun install
bun run build
bun run typecheck
bun test
```

`bun run dev` runs the plugin in watch mode.

## Publishing

Publishing requires npm credentials and publish rights for the package name. It is not done from this README's audience's perspective yet:

```bash
bun run build
npm publish
```

## Contributing

Open an issue or submit a pull request.

## License

MIT
