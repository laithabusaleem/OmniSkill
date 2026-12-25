# Changelog

## Unreleased

Security:

- `ffmpeg`/`ffprobe` lookup ignores the current directory (Windows `where` searched it first)
- Skill text can no longer close its untrusted fence in a bundle; skill metadata cannot add lines
- `add`, `sync` and `discover --local` keep quarantined/blocked decisions
- Writes through linked `.omni`, `.cursor` or log paths are refused; local skills must resolve inside the project
- Log redaction covers `Authorization: Bearer`, JSON keys, quoted values and `sk-proj-` keys
- Repository ids containing `.` or `..` segments and job ids that are paths are rejected
- Responses are dropped as soon as they pass the size limit instead of after buffering

Fixed:

- Block-scalar (`>` and `|`) skill descriptions; nested frontmatter keys no longer replace top-level ones
- Blocked skills evaluate as `reject`, not `review`
- Skills with the same length and opening text are no longer skipped as duplicates
- `ffmpeg` is no longer used as `ffprobe`, which reported every render as unverified
- Two attribution tests that failed since the repository URL was added to `package.json`

## 0.1.0 — 2026-10-10

Universal capability platform foundation:

- Capability registry (skills/tools/models/workflows/agents metadata)
- Provider-based `search`, host `tools --probe`, workflow `run`, `artifacts`
- Execution engine with approvals, jobs, artifact manifests
- FFmpeg media adapter (probe + verified synthetic render when installed)
- Adapter contracts and architecture docs under `docs/architecture/`

General-purpose orchestration expansion:

- Deterministic multi-domain task classification (`classify`)
- Local skill discovery + evaluation (`discover`)
- Workflow planner with capability honesty (`plan`)
- Opt-in project context (`context`) and capability registry (`capabilities`)
- Skill trust decisions (`approve`)
- Multi-domain seed catalog placeholders (business, writing, social, research, design)

Initial implementation:

- Project scanner and `.omni/profile.json`
- Seeded skill registry with Zod validation
- GitHub discovery (`add` / `sync`) with caching
- Deterministic offline matcher
- Bundle export and agent adapters (Claude Code, Cursor rule file, portable Markdown)
- Safe instruction installation with markers and backups
- Logging, feedback recommendations (preview only), and `doctor`
- Branding assets and optional attribution for generated bundles
- Unit and integration tests; OSS readiness docs (`ROADMAP`, `CODE_OF_CONDUCT`, third-party notes)

Not claimed: npm publication, executed multi-OS CI on GitHub, or live GitHub skill-count guarantees.
