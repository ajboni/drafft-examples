# Drafft API — Agent Guide

The canonical, always-updated guide lives in the Drafft documentation:

**https://drafft.dev/docs/reference/api-agents**

OpenAPI document (when the app is running):

**http://127.0.0.1:9001/v1/openapi.json**

This repository intentionally does not duplicate the guide. Update the docs page and the OpenAPI description instead, so agents and humans have one source of truth.

Quick checklist:

- The app must be running with a project open.
- Check `GET /v1/ready` before searching.
- Use `x-api-key` or `Authorization: Bearer <key>`.
- Lists are summaries; use `include=content` only when needed.
- For scene questions, search `scope=nodes`, then read the dialogue with `/nodes?include=script`.
- For script ownership, use `/references`: `dialogue-owner` is `ownedBy`; `dialogue-node-script` is `linkedBy`.
- Writes use the separate write key and need `writesReady: true`. This preview supports `POST /v1/documents`, bundle import in `create`/`update`/`upsert` mode, and content `PATCH` for `Script`/`Gdd`; run imports and edits with `dryRun=true` first.
