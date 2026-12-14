> **First-time setup**: Customize this file for your project. Prompt the user to customize this file for their project.
> For Mintlify product knowledge (components, configuration, writing standards),
> install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Run `mint dev` to preview locally
- Before each pull request, run `mint validate` and `mint broken-links`, and fix what they report
- When a public API change ships, add an `<Update>` to `changelog.mdx` with its release date, including the plain-text `rss` title, description, and date. Leave out internal changes and security details

## Terminology

- Use **API key**, not "token" or "secret", for the public-API credential.
- The public-API auth header is `x-api-key` (lowercase). The developer dashboard uses a
  Supabase **JWT** in `Authorization: Bearer`.
- Say **developer dashboard** for `developer.ceibo.me`.
- Product nouns for the API: **countries**, **cities**, **entry requirements**,
  **health requirements**, **vaccines**.
- The public API has **no walking tours and no points of interest**. Don't say or imply it
  does. You can mention that the Ceibo travel apps have walking tours if it is clear the API
  doesn't.
- The data is **curated from official sources**. Never describe it as AI.
- Subscription tiers are **Free**, **Growth**, and **Business** (capitalized, in that order).

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references
- The public API base URL is `https://api.ceibo.me/v1`; code samples authenticate with `x-api-key`

## Content boundaries

- The OpenAPI spec (`api-reference/openapi.json`) is the source of truth for endpoints. Don't
  hand-author endpoint parameters or response fields — the reference pages render from the spec.
- The public endpoints are the GET routes in `externalApi.publicPathPatterns`
  (`apps/cdk/src/config/prod.ts` in the Ceibo monorepo). Document only those, and check
  parameters and responses against the API code before you change the spec.
- Don't document internal gateway routing or rate-limit enforcement internals beyond the
  tier notes in `authentication.mdx`.
