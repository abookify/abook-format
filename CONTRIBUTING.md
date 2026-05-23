# Contributing to the Abook Format

The Abook format is intentionally small. We're more likely to say "no, leave it out" than "yes, add it" — the goal is a spec that any developer can implement in a weekend, not a Swiss Army knife.

## Proposing a change

1. **Open an issue** describing the use case before writing a PR. The motivation matters: "I want to do X and the spec doesn't let me" is much easier to evaluate than "let's add Y".
2. **Discuss the shape** of the change in the issue. We'll talk through alternatives, ergonomics, and impact on existing implementations.
3. **Open a PR** once the design is agreed. PRs without a corresponding issue will be redirected.

## What kind of changes we accept

✅ **Likely yes**:
- Clarifications of ambiguous wording
- New optional fields where the use case is clear and the field degrades gracefully
- New sync-format variants (e.g., per-sentence, per-phrase) alongside the existing word-level format
- New audio/text format support (e.g., Opus, AVIF) listed in the acceptable-formats table
- Reference implementations in other languages

⚠️ **Likely no**:
- Required new fields (would break existing files)
- DRM hooks (this is an open format for user-owned content)
- Binary-format alternatives to JSON (defeats the point)
- Format-level dependencies on specific tools or services

## Versioning

The `version` field in `manifest.json` and sync files is a single integer.

- **Additive changes** (new optional fields, new optional file types) → version unchanged
- **Breaking changes** (renaming fields, changing semantics) → version increment, new spec version section

We aim to never break version 1 readers. Breaking changes get a new version number and live alongside.

## Reference implementations

If you want to write a reference implementation in your language of choice, please open an issue first so we can list it in the README. We'd love to see implementations in Python, Rust, Swift, Kotlin, JavaScript, Go, etc.

## Code of conduct

Be kind, be specific, be patient. The format will outlive any of us; let's keep the discussion in a state that future contributors will want to participate in.
