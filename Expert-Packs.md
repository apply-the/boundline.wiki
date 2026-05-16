# Expert Packs

Expert packs are reusable expertise surfaces for delivery work. They help Boundline select appropriate guidance, guardian expectations, review roles, and stack conventions.

## What Expert Packs Are For

Use expert packs to answer:

- which language or framework conventions apply?
- which review lenses are relevant?
- which testing expectations should shape the plan?
- which migration, security, observability, or operations rules matter?
- which domain standards should the runtime consider?

## Built-In And Bundled Packs

Boundline ships with bundled assistant packs under the main repository's `assistant/packs/` directory. These include shared engineering guidance plus delivery bindings for supported technology families such as Rust, JavaScript or TypeScript, Python, JVM, .NET, Go, PHP or Ruby, mobile, systems, shell automation, and others.

Catalog-aware packs can include:

- `pack.toml`
- `catalog/guidance-index.toml`
- `catalog/guardian-index.toml`
- guidance Markdown files
- guardian Markdown files

## External Packs

External packs can be introduced when an organization has reusable standards outside the repository. They should preserve inspectable metadata, compatibility expectations, and source identity so the runtime can report where guidance came from.

## Workspace-Local Packs And Overrides

Workspace-local content is useful when a project has conventions that should win over generic defaults:

```text
.boundline/guidance/
.boundline/guardians/
```

Keep local overrides specific. A repository rule such as "all API changes require contract tests in `tests/contract/`" is useful. A generic essay on good engineering is better kept in a shared pack.

## Precedence And Overrides

Boundline should make precedence visible. A practical order is:

1. workspace overrides
2. compatible Canon-governed standards
3. bundled or external packs
4. built-in fallback guidance

The exact loaded and skipped source story should be visible through `plan`, `status`, or `inspect` output.

## Inspection

Use:

```bash
boundline plan --workspace .
boundline status --workspace . --json
boundline inspect --workspace . --json
```

Look for:

- selected expert packs
- rejected or skipped candidates
- loaded guidance sources
- loaded guardian sources
- catalog validation findings
- source provenance

## Troubleshooting Pack Selection

If the wrong pack appears to be active:

1. Confirm the workspace evidence really points at the intended stack.
2. Inspect `loaded_packs` and `skipped_packs`.
3. Check catalog validation findings for malformed pack metadata.
4. Add a focused workspace override if the repository has local standards.
5. Use Canon-governed standards only when the standard is intentionally governed.

## Example

For a TypeScript API change:

```bash
boundline capture --workspace . --goal "Add contract validation to the public billing endpoint"
boundline plan --workspace .
boundline inspect --workspace .
```

The inspect output should explain which context and expert guidance were selected before implementation proceeds.
