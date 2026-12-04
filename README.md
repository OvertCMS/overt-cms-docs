<div align="center">
  <a href="https://docs.overtcms.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/logo-wordmark-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./.github/assets/logo-wordmark-light.svg" />
      <img src="./.github/assets/logo-wordmark-light.svg" alt="OvertCMS" width="280" />
    </picture>
  </a>

  <h1>OvertCMS™ Documentation</h1>

  <p>Official documentation and OpenAPI 3.1 specifications for <strong>OvertCMS Core</strong> — the pure-Go, single-binary, headless CMS built for the agentic era.</p>

  <p>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License: Apache 2.0" /></a>
    <a href="https://docs.overtcms.com"><img src="https://img.shields.io/badge/Docs-docs.overtcms.com-18181B" alt="Live Documentation" /></a>
    <a href="https://github.com/OvertCMS/overt-cms-core"><img src="https://img.shields.io/badge/Core-overt--cms--core-00ADD8?logo=go&logoColor=white" alt="OvertCMS Core" /></a>
    <a href="https://x.com/overtcms"><img src="https://img.shields.io/badge/X-%40overtcms-000000?logo=x&logoColor=white" alt="Follow @overtcms on X" /></a>
  </p>

  <p>
    <a href="https://docs.overtcms.com"><strong>Read the Docs</strong></a> ·
    <a href="https://overtcms.com"><strong>Website</strong></a> ·
    <a href="https://github.com/OvertCMS/overt-cms-core"><strong>Core Engine</strong></a> ·
    <a href="https://x.com/overtcms"><strong>X (@overtcms)</strong></a> ·
    <a href="./CONTRIBUTING.md"><strong>Contributing</strong></a>
  </p>
</div>

## Structure

- **`docs.json`** — Site navigation tree and section tabs (`Docs`, `AI Agents & MCP`, `Self-Hosting & Security`, `API Reference`).
- **`introduction.mdx`, `quickstart.mdx`, `migrating-to-overtcms.mdx`** — Overview, 2-minute local quickstart, and CMS migration guide.
- **`concepts/`** — Architecture, schema evolution, entries & lifecycle, canonical rich HTML5 + `<cms-block>`, references & trees, real-time collaboration, and media pipeline.
- **`fields/`** — Reference for all 19 canonical OvertCMS field types.
- **`delivery/`** — Fetching published content, previews, and built-in SEO & AEO visibility (`/robots.txt`, `/sitemap.xml`, `/rss.xml`, `/llms.txt`, `/llms-full.txt`).
- **`agents/`** — Connecting AI agents via Streamable HTTP `/mcp` (14 native tools), discovery documents, system prompts, batches, and idempotency.
- **`self-hosting/`, `configuration.mdx`, `cli-and-portability.mdx`** — Environment variables, CLI flags, Cloudflare R2 / S3 storage, SMTP setup, schema GitOps (`schema pull/diff/apply`), TypeScript `codegen`, and portable NDJSON export/import.
- **`security/` & `operations/`** — Auth, 2FA/Passkeys, OIDC SSO, 5-role RBAC, scoped API keys, kill switch, webhooks, caching/Redis scaling, and audit logs.
- **`api-reference/` & `openapi/`** — OpenAPI 3.1 specifications for the Delivery, Agent, and Admin planes.

## Contributing

Contributions — typo fixes, clearer examples, new guides, and API doc improvements — are welcome! See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines and DCO sign-off instructions.

## Source Repository

Source of truth for all configuration flags, defaults, schemas, and API contracts: [OvertCMS/overt-cms-core](https://github.com/OvertCMS/overt-cms-core).

## License & Governance

- **License:** [Apache License 2.0](./LICENSE) (see also [NOTICE](./NOTICE))
- **Trademarks:** OvertCMS™ brand usage is governed by [TRADEMARK.md](./TRADEMARK.md)
- **Security:** Report vulnerabilities privately per [SECURITY.md](./SECURITY.md)
- **Contributing:** See [CONTRIBUTING.md](./CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md)
