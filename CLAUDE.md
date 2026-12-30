# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

PeopleGraph is a private, invite-only kinship graph: relatives join a family "space" and see how they're connected. It is not a social network or public feed, so keep the copy and UX family-oriented.

## Commands

Use `.venv/bin/python` / `.venv/bin/pip`. The system Python may not have the dependencies installed.

```bash
.venv/bin/pip install -r requirements.txt
.venv/bin/python app.py                 # API + built SPA on :8010 (PORT in .env)
cd frontend && npm install && npm run dev   # Vite on :5173, proxies /api, /uploads, /health to :8010
cd frontend && npm run build            # writes frontend/dist, which Flask serves
docker compose up --build -d            # gunicorn + Caddy HTTPS at https://localhost (see DEPLOY.md)

.venv/bin/pytest                                   # all tests
.venv/bin/pytest tests/test_unit.py                # unit only (no Neo4j needed)
.venv/bin/pytest tests/test_api_rules.py::test_relationship_tag_catalog   # single test
```

There is no linter or JS test setup.

- **Unit tests** (`tests/test_unit.py`) run without Neo4j.
- **API tests** (`tests/test_api_rules.py`) run against the **live Neo4j in `.env`**. They:
  - log in as `owner@peoplegraph.local` / `password123` (override with `PEOPLEGRAPH_TEST_OWNER_EMAIL` / `_PASSWORD`), and skip if that account is missing;
  - create a throwaway `SCRUM26-test-*` space and delete it afterwards.

Health check: `GET /health` reports `neo4j_connected`, `frontend: spa` (when `frontend/dist` exists), storage, and SMTP status.

## After changing code

`.env` normally runs with `FLASK_DEBUG=false`, so Flask does **not** auto-reload. After API or SPA work:

1. Rebuild the SPA if `frontend/src` changed: `cd frontend && npm run build`.
2. Stop the old process on :8010 and restart `.venv/bin/python app.py`.
3. Hit `GET /health` and exercise the changed flow, not just a screenshot.

When `FLASK_DEBUG=false`, startup refuses missing, short, dummy, or identical `SECRET_KEY` / `JWT_SECRET` (`Config.validate_secrets`). Rotating `JWT_SECRET` logs everyone out.

## Architecture

**Read [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) before changing behaviour.** It covers the module map, the Neo4j data model, the auth, invite and claim lifecycle, path explanations, the API map and the frontend structure. Keep it up to date when any of those change.

The shape of the system:
- A Flask app factory (`peoplegraph/factory.py`) registers one blueprint per domain: `auth`, `spaces`, `invites`, `profile` (claims), `graph` (persons, relationships, rel_tags) and `activity`.
- The same Flask process serves the built SPA from `frontend/dist`.
- Neo4j is the only datastore. Route handlers run Cypher inline through `get_driver().session()`; there is no ORM or service layer.
- Responses always look like `{"success": bool, "data" | "error": ...}`.
- The frontend is Vite + React 18 + Tailwind + D3. `App.jsx` routes between the auth screens, `ClaimOnboarding` and `KinshipApp`. `api.js` has one `ApiService` that holds the token and the current spaceId.

Invariants that are easy to break:
- **Tenancy is a `spaceId` property, not an edge.** Graph routes live under `/api/spaces/<space_id>/` and stack `@require_auth` and then `@require_space_access('<min_role>')`. Every Cypher match on `Person`, `Invite`, `RelTag` or `Activity` must filter on `spaceId`. Call `person_in_space()` on both ends before linking.
- **Relationship types are written into Cypher with f-strings**, because Cypher can't parameterize them. A type must pass `is_safe_rel_key()` **and** be in `catalog_keys(session, space_id)` before it touches a query.
- **Each link is one directed edge.** Path finding (`shortestPath` limited to same-space `Person` nodes) and the tree layout treat links as undirected. `path_explain.py` picks a forward or reverse phrase for each hop.
- **Claims:** one User per Person, and one Person per User in each space (`(User)-[:REPRESENTS]->(Person)`). Users who joined by invite have `needsClaim` until they claim; the bootstrap owner is auto-claimed.
- **Tokens** are signed with `itsdangerous` (`auth/jwt_utils.py`). They aren't real JWTs, despite the `JWT_*` setting names.
- **Product:** a private family product, not a social network. Only owners invite. The UI uses one indigo accent and no colours coded pink or blue by gender.

**Do not extend** `legacy/` (archived HTML; `/legacy` returns 410) or `archive/`, which is gitignored. The root scripts (`migrate_legacy_persons.py`, `export_data.py`, `inspect_database.py`) and `scripts/backup.py` / `restore.py` are operations tools.

## Project workflow (from `.cursor/rules/peoplegraph.mdc`)

- `STATUS.md` holds current focus and Jira tracking: project `SCRUM`, label `peoplegraph`, at https://ajith.atlassian.net. `DEPLOY.md` covers Docker, Caddy, SMTP, S3/R2, backups and legacy migration. Phase history lives in git, not in the docs.
- **Before any commit that will be pushed, update `STATUS.md` in the same commit:**
  - set **Last updated** to today;
  - refresh **Current focus**;
  - bring **What's done** up to date with the changes;
  - mark shipped Jira stories Done, both in the file and in Jira.
- Never commit `.env`. Only `.env.example`, with dummy values, is tracked.
