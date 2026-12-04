# Contributing to OvertCMS Documentation

Thank you for helping improve the official documentation for **OvertCMS**!

## Code of Conduct

All contributors and community members are expected to abide by our [Code of Conduct](./CODE_OF_CONDUCT.md).

## How to Contribute

1. **Fork & branch:** Create a focused branch from `main` for your edits.
2. **Edit MDX pages or OpenAPI specs:**
   - Every `.mdx` page must include YAML frontmatter with `title` and `description`.
   - If you add, remove, or rename a page, update `docs.json` so navigation stays in sync.
   - Keep examples accurate against [OvertCMS/overt-cms-core](https://github.com/OvertCMS/overt-cms-core) and never commit real credentials, tokens, or secrets.
3. **Sign off commits (DCO 1.1):** All commits must include a `Signed-off-by` line (`git commit -s`):
   ```text
   Signed-off-by: Your Name <your.email@example.com>
   ```
4. **Open a Pull Request:** CI automatically validates `docs.json` navigation integrity, `.mdx` frontmatter, and `openapi/*.json` validity.

## Licensing

OvertCMS Documentation is licensed under the [Apache License, Version 2.0](./LICENSE). Under Section 5 of Apache 2.0, any contribution intentionally submitted for inclusion is licensed under Apache 2.0.

## Security Issues

Never open a public issue or pull request for security vulnerabilities. Follow [SECURITY.md](./SECURITY.md) instead.
