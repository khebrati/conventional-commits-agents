# Conventional Commits

This project follows the [Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) specification.

## Commit structure

```
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

## Allowed types

| Type | Usage |
|---|---|
| `feat` | A new feature (MINOR SemVer bump) |
| `fix` | A bug fix (PATCH SemVer bump) |
| `build` | Changes to the build system or dependencies |
| `chore` | Other changes that don't modify src or test files |
| `ci` | Changes to CI configuration and scripts |
| `docs` | Documentation only changes |
| `perf` | A code change that improves performance |
| `refactor` | A code change that neither fixes a bug nor adds a feature |
| `style` | Changes that do not affect the meaning of the code |
| `test` | Adding missing tests or correcting existing tests |

## Breaking changes

Indicate breaking changes with either:

1. A `!` before the colon: `feat(api)!: remove deprecated endpoint`
2. A `BREAKING CHANGE:` footer in the commit body

Breaking changes correlate with a MAJOR SemVer bump regardless of the commit type.

## Rules

- Commits MUST be prefixed with a type (noun), followed by optional scope, optional `!`, and REQUIRED colon and space.
- `feat` MUST be used for new features, `fix` MUST be used for bug fixes.
- A scope is a noun in parentheses, e.g., `fix(parser):`.
- The description MUST immediately follow the colon and space after the type/scope prefix.
- A longer body MAY be provided one blank line after the description.
- Footers follow git trailer format: `token: value` or `token #value`.
- `BREAKING CHANGE` MUST be uppercase. `BREAKING-CHANGE` is synonymous.

## Examples

```
feat: add email notification on login

fix(parser): handle empty input gracefully

feat(api)!: remove deprecated v1 endpoints

docs: fix broken link in README

BREAKING CHANGE: the response format has changed from XML to JSON
```

## Why

Consistent commit messages enable automatic changelog generation, semantic version bumps, and clearer project history for all contributors.
