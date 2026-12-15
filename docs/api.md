---
title: Abstract Technology API
sidebar_position: 99
description: Public read-only API of abstract-technology.de, with the OpenAPI specification, API catalog and llms.txt.
---

# Abstract Technology API

The Abstract Technology website offers a public, read-only API for its content: pages, blog posts, case studies, events, careers, glossary terms, categories, media and search. No API key is needed.

## Machine-readable descriptions

- [OpenAPI specification](https://abstract-technology.de/openapi.json) (OpenAPI 3.1)
- [API catalog](https://abstract-technology.de/.well-known/api-catalog) (RFC 9727)
- [llms.txt](https://abstract-technology.de/llms.txt): index of all pages for AI agents
- [Source code and open-source tools](https://github.com/Abstract-Tech/) on GitHub

## Quick start

```bash
# the 5 newest blog posts
curl "https://abstract-technology.de/api/posts?limit=5&sort=-createdAt"

# one page by slug
curl "https://abstract-technology.de/api/pages?where[slug][equals]=about"
```

Any page of the website also answers `Accept: text/markdown` with a Markdown version:

```bash
curl -H "Accept: text/markdown" https://abstract-technology.de/about
```

## Limits and errors

- Only published content is returned.
- Anonymous requests are capped at `limit=100` and `depth=3`; larger values are lowered to these.
- Errors are JSON with `error`, `code` and `hint`, for example `not_found` with a hint that points to the OpenAPI specification.

## Report a security issue

Write to [security@abstract-technology.de](mailto:security@abstract-technology.de). See [security.txt](https://abstract-technology.de/.well-known/security.txt).
