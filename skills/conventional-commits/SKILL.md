---
name: conventional-commits
description: >
  Write and review Git commit messages following the Conventional Commits v1.0.0
  specification. Covers commit structure (<type> <scope> <description>), required
  types (feat, fix), common optional types (build, chore, ci, docs, perf, refactor,
  style, test), breaking change indicators (! and BREAKING CHANGE: footer), scope
  syntax, body/footer conventions (git trailer format), SemVer correlation (PATCH,
  MINOR, MAJOR), and all specification rules. Use when the user asks about commit
  messages, commit conventions, conventional commits, semantic versioning from
  commits, changelogs, or git commit formatting.
license: CC-BY-3.0
metadata:
  source: https://www.conventionalcommits.org/en/v1.0.0/
  specification: v1.0.0
---

# Conventional Commits

The Conventional Commits specification is a lightweight convention on top of Git commit messages. It provides an easy set of rules for creating an explicit commit history, making it easier to write automated tools on top of. This convention pairs with SemVer by describing features, fixes, and breaking changes in commit messages.

## Commit structure

```
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

| Part | Required | Format |
|---|---|---|
| `type` | yes | A noun like `feat` or `fix` |
| `scope` | no | A noun in parentheses, e.g. `(parser)` |
| `!` | no | Marks a breaking change; placed before `:` |
| `description` | yes | Short summary after `<type>: ` |
| `body` | no | One blank line after description |
| `footer(s)` | no | One blank line after body; `token: value` format |

## SemVer correlation

| Characteristic | Version bump |
|---|---|
| `fix` type | PATCH |
| `feat` type | MINOR |
| Any commit with a breaking change | MAJOR |

## Required types

- **`feat`** — a new feature (MINOR)
- **`fix`** — a bug fix (PATCH)

## Common optional types

`build`, `chore`, `ci`, `docs`, `perf`, `refactor`, `style`, `test`

Additional types are permitted. They have no implicit SemVer effect unless they include a breaking change.

## Specification rules

1. Commits MUST be prefixed with a type (noun), followed by optional scope, optional `!`, and REQUIRED colon+space.
2. `feat` MUST be used for new features.
3. `fix` MUST be used for bug fixes.
4. Scope MAY be provided, MUST be a noun in parentheses, e.g. `fix(parser):`
5. Description MUST immediately follow the colon and space after the type/scope prefix.
6. Body MAY be provided, MUST begin one blank line after the description.
7. Body is free-form, MAY have any number of newline-separated paragraphs.
8. One or more footers MAY be provided one blank line after the body.
9. Footer token MUST use `-` instead of whitespace, e.g. `Acked-by`. Exception: `BREAKING CHANGE`.
10. Footer value MAY contain spaces and newlines; parsing terminates at the next valid footer token.
11. Breaking changes MUST be indicated in the type/scope prefix or as a footer entry.
12. If a footer, breaking change MUST be uppercase `BREAKING CHANGE:`, colon, space, description.
13. If in the prefix, `!` MUST appear immediately before `:`. If `!` is used, `BREAKING CHANGE:` MAY be omitted from the footer.
14. Types other than `feat` and `fix` MAY be used.
15. Units of information MUST NOT be treated as case-sensitive, except `BREAKING CHANGE` which MUST be uppercase.
16. `BREAKING-CHANGE` is synonymous with `BREAKING CHANGE` as a footer token.

## Breaking changes

A breaking change is indicated in **one or both** of these ways:

1. **`!` before the colon** in the type/scope prefix:
   ```
   feat(api)!: send an email to the customer when a product is shipped
   ```
   When `!` is used, `BREAKING CHANGE:` MAY be omitted from the footer.
   The description SHALL describe the breaking change.

2. **`BREAKING CHANGE:` footer** (uppercase, colon, space, description):
   ```
   BREAKING CHANGE: `extends` key in config file is now used for extending other config files
   ```

Breaking changes can appear in commits of **any** type, not just `feat` or `fix`.

## Footer format

Footers follow the git trailer convention:

```
token: value
token #value
```

- Token uses `-` instead of whitespace (exception: `BREAKING CHANGE`)
- Common footers: `Reviewed-by:`, `Refs:`, `BREAKING CHANGE:`, `Closes:`

## Examples

```
# Bug fix
fix: correct minor typos in code

# Feature with breaking change
feat: allow provided config object to extend other configs

BREAKING CHANGE: `extends` key in config file is now used for extending other config files

# Breaking change with ! only
feat!: send an email to the customer when a product is shipped

# Breaking change with scope and !
feat(api)!: send an email to the customer when a product is shipped

# Breaking change with both ! and BREAKING CHANGE footer
feat!: drop support for Node 6

BREAKING CHANGE: use JavaScript features not available in Node 6.

# Documentation (no body)
docs: correct spelling of CHANGELOG

# Feature with scope
feat(lang): add Polish language

# Multi-paragraph body with multiple footers
fix: prevent racing of requests

Introduce a request id and a reference to latest request.
Dismiss incoming responses other than from latest request.

Remove timeouts which were used to mitigate the racing issue
but are obsolete now.

Reviewed-by: Z
Refs: #123
```

## Gotchas

- `BREAKING CHANGE` is the **only** case-sensitive element — it MUST be uppercase.
- `BREAKING-CHANGE` (hyphen) is synonymous with `BREAKING CHANGE` when used as a footer token.
- Types are **not** case-sensitive — `FEAT`, `Feat`, and `feat` are all valid, but consistency is recommended.
- A `!` breaking change in the prefix does not require a corresponding `BREAKING CHANGE:` footer.
- If a commit has `BREAKING CHANGE:` regardless of type, it is a MAJOR version bump.
- Revert commits have no explicit spec rule; the recommendation is to use a `revert` type with `Refs:` footers referencing the reverted SHAs.
- Accidental wrong types can be fixed with `git rebase -i` before merging; after release, tools may simply miss the commit.
- Not all contributors need to use the convention — maintainers can squash-merge with a cleaned-up message.

## FAQ

- **Multiple types in one commit?** Split into multiple commits.
- **Initial development phase?** Proceed as if already released.
- **Casing?** Any is fine; be consistent.
- **Wrong type used?** Fix via `git rebase -i` before merge. Post-release, it's not the end of the world — that commit will just be missed by automated tools.
