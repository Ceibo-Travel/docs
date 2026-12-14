---
name: ceibo-api
description: Use when answering questions about calling the Ceibo travel API — authentication, pagination, entry-requirement lookups, and error handling.
license: MIT
metadata:
  author: ceibo
  version: "1.1"
---

# Ceibo API

The Ceibo public API is a read-only JSON API for curated travel data from
official sources: countries, cities, entry requirements, health requirements, and
vaccines. Every endpoint is a `GET`. Use this skill to answer questions about
integrating with it.

The API does not offer walking tours or points of interest. Walking tours are in
the Ceibo travel apps only.

## Base URL and authentication

- Base URL: `https://api.ceibo.me/v1`. All paths below are relative to it.
- Authenticate **every** public request with the `x-api-key` header:

  ```http
  GET /v1/countries?limit=5 HTTP/1.1
  Host: api.ceibo.me
  x-api-key: ck_live_…
  ```

- The `Authorization: Bearer <jwt>` (Supabase JWT) surface is **only** for the
  developer dashboard (managing your own keys, usage, subscription). An API key
  is never valid against dashboard endpoints, and a JWT is never valid against
  the public API. Most integrations only ever use `x-api-key`.
- Send exactly one `x-api-key` header per request.
- Call the API from a server. It sends no CORS headers for third-party origins, and
  a key in front-end code is public.

## Endpoints

These are all the endpoints:

- `GET /countries`, `GET /countries/{id}`
- `GET /cities`, `GET /cities/nearby` (there is no `/cities/{id}`)
- `GET /entry-requirements`, `/entry-requirements/personalized`,
  `/entry-requirements/by-destination/{id}`, `/entry-requirements/{id}`
- `GET /health-requirements`, `/health-requirements/{id}`
- `GET /vaccines`, `/vaccines/{id}`
- `GET /health`: health check, no API key needed

## Pagination

List endpoints return this envelope:

```json
{
  "data": [ { "id": 1, "name": "..." } ],
  "meta": { "page": 1, "limit": 20, "total": 250, "totalPages": 13 }
}
```

- `page` — 1-based, default `1`.
- `limit` — default `20` (`10` on `/entry-requirements` and
  `/health-requirements`), max `100`.

Exceptions: `/health-requirements` with `countryId` and `/vaccines` with text in `q`
return a plain array with no `data` or `meta`. An empty or blank `q` is ignored.

Timestamps are ISO 8601 UTC. Field names and query parameters are camelCase.

## Entry requirements

For "what do I need to travel from country X to country Y", use the personalized
endpoint — `fromCountryId` (passport) and `toCountryId` are both required. Argentina
(`20`) to Spain (`208`):

```
GET /entry-requirements/personalized?fromCountryId=20&toCountryId=208
```

Get country ids from `GET /countries?search=`. Optional query params: `languageId`,
`locale`. It returns `404` when no rule covers the pair.

Enforcement values (`proofOfFunds`, `returnTicket`, `healthInsurance`,
`proofOfAccommodation`, and `requirement` in health requirements):
`required_always_checked`, `required_may_ask`, `recommended`, `not_required_may_ask`,
`not_required`. `null` means no data, not "not required".

Related endpoints:
- `GET /entry-requirements` — filtered list (`toCountryId`, `fromCountryId`,
  `toCountryGroupId`, `fromCountryGroupId`, `stale`, `languageId`, `locale`, plus
  `page`/`limit`).
- `GET /entry-requirements/by-destination/{id}` — the one general rule for a
  destination, for every passport. Most destinations have none and return `404`.
- `GET /entry-requirements/{id}` — a single requirement by id.

Health requirements (`GET /health-requirements`, `/health-requirements/{id}`) and
vaccines (`GET /vaccines`, `/vaccines/{id}`) follow the same conventions.

## Errors

Errors from the API use this envelope:

```json
{
  "statusCode": 404,
  "error": "Not Found",
  "message": "Country with ID 999999 not found",
  "timestamp": "2026-12-14T17:43:25.693Z",
  "path": "/v1/countries/999999",
  "errorCode": "RESOURCE_NOT_FOUND"
}
```

Common `errorCode` values: `VALIDATION_ERROR` (400), `BUSINESS_RULE_VIOLATION` (400,
`page` or `limit` out of range), `RESOURCE_NOT_FOUND` (404), `RATE_LIMIT_EXCEEDED`
(429), `SERVER_INTERNAL_ERROR` (500), `EXTERNAL_UNAVAILABLE` (503, temporary: retry).

A missing, unknown, or revoked `x-api-key` never reaches this envelope: the
gateway answers `403` with `{ "message": "Forbidden" }`. Check the key (and the
`/v1` prefix) on a 403, not the JWT.

## API keys and tiers

- Up to 5 active keys per account. The plaintext key is shown once at creation and
  never displayed again — store it in a secrets manager.
- To replace a key without downtime: create a new key, deploy it, then revoke the old
  one. Rotating a key in the dashboard swaps it at once: the old key stops working
  immediately.
- The account's tier sets the monthly request limit, shared by all its keys: Free
  1,000 (default), Growth 500,000, Business 5,000,000. Past the limit, requests
  return `429` until the first day of the next month (UTC), unless a paid account
  turned on **Pay-as-you-go**.
- Growth and Business are purchased via Stripe checkout from the dashboard.

## Where to point users

- Full auth model and key lifecycle: `/authentication`
- Get an API key and make a first call: `/quickstart`
- Conventions, pagination, and the error contract: `/api-reference/introduction`
- The OpenAPI spec (`api-reference/openapi.json`) is the source of truth for every
  endpoint's exact parameters and response shape.
