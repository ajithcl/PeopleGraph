# PeopleGraph architecture

PeopleGraph is a private, invite-only kinship graph. Each family is a **space**. Relatives join a space by invite, **claim** which person on the tree they are, and explore how everyone is connected.

```
Browser (React SPA)
   │  Bearer token, JSON
   ▼
Flask app (peoplegraph/) ── gunicorn in production, behind Caddy HTTPS
   │  one shared neo4j driver, inline Cypher
   ├──► Neo4j            (all app data)
   ├──► Local disk / S3  (person photos)
   └──► SMTP / console   (invite and claim emails)
```

The same Flask process serves the API (`/api/...`), `/health`, photos (`/uploads/photos/...`), and the built SPA (`frontend/dist`) on one port.

## Backend layout

| Module | Responsibility |
|--------|----------------|
| `app.py` | Dev entrypoint: `create_app()` and `app.run()` on `PORT` |
| `peoplegraph/__init__.py` | Lazy `create_app()` / `shutdown()` so scripts can import the package cheaply |
| `peoplegraph/factory.py` | Validates secrets, starts the Neo4j driver, ensures the schema, registers blueprints, serves the SPA, `/health`, `/api` index |
| `peoplegraph/config.py` | Every setting comes from `.env`, via `python-dotenv`. Holds the weak-secret checks and built-in relationship types |
| `peoplegraph/db.py` | A single module-level `neo4j` driver (`get_driver()`) |
| `peoplegraph/schema.py` | Idempotent constraints and indexes, run at startup |
| `peoplegraph/tenancy.py` | `require_space_access(min_role)`, `get_membership()`, `person_in_space()` |
| `peoplegraph/auth/` | Bootstrap, register, login, `me`; token signing; password hashing; the `require_auth` decorator |
| `peoplegraph/spaces/` | List, create and rename spaces; space detail with members |
| `peoplegraph/invites/` | Owner invite CRUD and revoke, plus a public `GET /api/invites/<token>` preview |
| `peoplegraph/profile/` | The claim flow: which `Person` the current user is |
| `peoplegraph/graph/persons.py` | Person CRUD, search, photo upload and delete |
| `peoplegraph/graph/relationships.py` | Link and unlink, path finding, stats, one person's relationships |
| `peoplegraph/graph/rel_tags.py` | The space's catalog of relationship types, built-in and custom |
| `peoplegraph/graph/path_explain.py` | Turns a path into English phrases |
| `peoplegraph/activity.py` | `record_activity()`, owner contacts, `GET /activity` feed |
| `peoplegraph/storage.py` | `LocalStorage` / S3 backend picked by `get_storage()` |
| `peoplegraph/email_service.py` | SMTP send, or a console-log fallback; invite, invite-accepted and claim emails |
| `peoplegraph/serializers.py` | Node → JSON (`format_person`, `format_user`, `format_invite`, …). Turns stored social handles into `facebookUrl`, `instagramUrl` and `linkedinUrl`. Computes invite status |

Conventions:

- **No ORM or service layer.** Route handlers open `get_driver().session()` and run Cypher inline.
- **Response shape** is always `{"success": true, "data": ...}` or `{"success": false, "error": "..."}` with a suitable HTTP status.
- **IDs** are UUID strings in an `id` property on each node. Neo4j's internal IDs are never exposed.
- **Timestamps** are ISO-8601 UTC strings.

## Data model (Neo4j)

```
(:User {id, email, name, passwordHash, createdAt})
   -[:MEMBER_OF {role, joinedAt}]->(:Space {id, name})
(:User)-[:REPRESENTS]->(:Person)                     # the "claim"
(:Space)-[:HAS_REL_TAG]->(:RelTag {id, spaceId, key, label, builtIn, phraseForward, phraseReverse})
(:Person {id, spaceId, name, nickName, gender, dateOfBirth, photoUrl, phone, email, facebookId, instagram, linkedin, notes})
   -[:<TAG_KEY>]->(:Person {spaceId})                # e.g. SPOUSE_OF, HAS_CHILD, COUSIN
(:User)-[:CREATED_INVITE]->(:Invite {id, token, spaceId, role, email, expiresAt, usedAt, revoked})
   -[:FOR_SPACE]->(:Space)
(:Activity {id, spaceId, actorUserId, verb, summary, createdAt})
```

Constraints and indexes (`schema.py`):
- Uniqueness on `User.id`, `User.email`, `Space.id`, `Person.id`, `Invite.token` and `RelTag.id`.
- Indexes on `spaceId` for `Person`, `Invite`, `Activity` and `RelTag`.

### Tenancy

Space isolation comes from **a `spaceId` property**, not from edges to `Space`.

- **Every** graph route is mounted under `/api/spaces/<space_id>/...` and stacks two decorators:

  ```python
  @require_auth                     # sets g.user from the Bearer token
  @require_space_access('editor')   # checks MEMBER_OF role; sets g.space_id, g.space_role
  ```

- **Role ranks** are `viewer` (read) < `editor` (write the graph) < `owner` (invites, space settings). `Config.WRITE_ROLES = ('owner', 'editor')`.
- **Every Cypher `MATCH` on Person, Invite, RelTag or Activity must include `spaceId`.** Link endpoints must call `person_in_space()` on both ends first.
- Tests in `tests/test_api_rules.py::test_space_isolation_and_claim_rules` enforce this. Keep them passing.

### Relationship types are dynamic

Kinship edges use the tag **key** as the Neo4j relationship type. Cypher can't take a relationship type as a parameter, so `relationships.py` writes it into the query with an f-string. Two checks make that safe, and both are required:

1. `is_safe_rel_key(key)`: matches `^[A-Z][A-Z0-9_]{0,30}$` and is not a Cypher reserved word.
2. `key in catalog_keys(session, space_id)`: the tag exists in this space's catalog.

How the tag catalog behaves:
- **Built-in tags** come from `Config.VALID_RELATIONSHIP_TYPES`: `SPOUSE_OF`, `HAS_CHILD`, `CHILD_OF`, `SIBLING_OF`, `PARENT_OF`, `FRIEND_OF`. `ensure_built_in_tags()` creates them for each space on demand. They can't be deleted.
- **Custom tags** get their key from the label (`label_to_key`). A key can't change, and a tag can't be deleted, while links still use it.
- **Edge direction:** each link is stored as **one directed edge** (from → to). Nothing creates the reverse edge automatically. Path finding and the tree layout treat edges as undirected and read the direction from each hop.

### Path finding and explanations

`GET /api/spaces/<id>/path/<a>/<b>`:

1. Runs `shortestPath((p1)-[*]-(p2))` and requires every node on the path to be a `Person` in the same space. That stops the path from shortcutting through `User`, `Space` or `RelTag` nodes.
2. Builds `steps[]` with `{fromId, toId, fromName, toName, type, outgoing}`. `outgoing` records whether the stored edge points the same way as the walk.
3. `build_path_explanation(steps, phrases)` uses each tag's `phraseForward`, or `phraseReverse` when the hop goes against the edge. These are templates with `{a}`, `{b}` and `{label}`. The result is `explanation.summary`, `explanation.hops[]` and `explanation.degree`.
4. Legacy types without the `_OF` suffix (`SIBLING`, `SPOUSE`, `FRIEND`) are explained the same way as the `*_OF` types.

## Auth, invites and claims

**Tokens**
- `auth/jwt_utils.py` signs `{sub, email}` with `itsdangerous.URLSafeTimedSerializer(JWT_SECRET)` and checks a max age of `JWT_EXPIRES_HOURS`. The settings are called `JWT_*`, but these are not standard JWTs.
- The client sends `Authorization: Bearer <token>`. `require_auth` reloads the user on every request.

**Secrets at startup**
- With `FLASK_DEBUG=false`, `Config.validate_secrets()` refuses to start when `SECRET_KEY` or `JWT_SECRET` is missing, shorter than 32 characters, a known dummy value, or the same as the other.
- In debug mode it only logs a warning.

**Lifecycle**

1. **Bootstrap.** `POST /api/auth/bootstrap` only works while there are no users. It creates the first User, a Space where that user is `owner`, and a Person that the user automatically claims.
2. **Invite** (owner only). `POST /spaces/<id>/invites` with role `editor` or `viewer`; nobody can be invited as owner.
   - It creates a single-use token that expires after `INVITE_EXPIRES_DAYS`, and returns `inviteUrl = APP_PUBLIC_URL + /?invite=<token>`.
   - If an email address is given, `email_service` sends the link.
   - Status (`serializers.invite_status`) is one of `pending`, `used`, `expired` or `revoked`. An invite can be revoked until it's used.
3. **Register.** `POST /api/auth/register` with `inviteToken`.
   - It rejects tokens that are used, revoked or expired, and email addresses that don't match an email-restricted invite.
   - It creates the User and the `MEMBER_OF` link, sets `usedAt` on the invite, and emails the inviter.
4. **Claim.** `GET /api/auth/me?spaceId=` reports `needsClaim` until the user has a `REPRESENTS` link to a Person in that space. The SPA blocks the explorer until the claim is done.
   - `profile/claim`: claim an existing Person. That Person must not be claimed by someone else, or the request fails with 409.
   - `profile/claim/new`: create a Person and claim it.
   - **One user per Person, and one Person per user in each space.** Claiming again replaces the previous claim.
   - `DELETE profile/claim` releases the claim and keeps the Person.
   - Each claim adds an Activity entry and emails the space owners.
5. **Account.** `PATCH /api/auth/me` changes the sign-in name, email or password, and needs the current password. That's separate from the claimed Person's details.

**Photos:** editors, owners, or the user who claimed that Person can upload and delete them (`_can_edit_person_photo`).

## Side services

- **Storage** (`storage.py`):
  - With no S3 settings, `LocalStorage` writes to `uploads/photos/`, and Flask serves those files at `/uploads/photos/<file>`.
  - When every `S3_*` value is set (Cloudflare R2, AWS S3, MinIO, B2), photos go to the bucket, and `photoUrl` uses `S3_PUBLIC_BASE_URL`.
  - Deleting a Person also deletes their photo.
- **Email** (`email_service.py`):
  - Sends only when `smtp_configured()` is true: a real `SMTP_HOST` plus a non-`example.com` from-address.
  - Otherwise the message body goes to the server log. Invite creation never fails because email couldn't be sent.
- **Activity** (`activity.py`):
  - `record_activity()` runs after a write succeeds (links, claims, …). It is best-effort and not transactional with the write.
  - The feed is `GET /spaces/<id>/activity`.

## API map

All routes under `/api/spaces/<id>/` require `Bearer` auth plus the minimum role shown.

| Method | Path | Role | Notes |
|--------|------|------|-------|
| POST | `/api/auth/bootstrap` | none | Only while there are no users |
| POST | `/api/auth/register` | invite token | |
| POST | `/api/auth/login` | none | Returns `token` |
| GET / PATCH | `/api/auth/me` | auth | `?spaceId=` adds `needsClaim`, `personName` |
| GET / POST | `/api/spaces` | auth | Your spaces / create one (you become owner) |
| GET / PATCH | `/api/spaces/<id>` | viewer / owner | Detail + members / rename |
| GET / POST | `/spaces/<id>/invites` | owner | |
| POST | `/spaces/<id>/invites/<inviteId>/revoke` | owner | |
| GET | `/api/invites/<token>` | none | Public preview for the join screen |
| GET | `/spaces/<id>/profile/me` | viewer | Claimed Person or `needsClaim` |
| GET | `/spaces/<id>/profile/claimable?query=` | viewer | Unclaimed people |
| POST / DELETE | `/spaces/<id>/profile/claim` | viewer | Claim existing / release |
| POST | `/spaces/<id>/profile/claim/new` | viewer | Create + claim |
| GET / POST | `/spaces/<id>/persons` | viewer / editor | Also `GET /persons/search?query=` |
| GET / PUT / DELETE | `/spaces/<id>/persons/<pid>` | viewer / editor | |
| POST / DELETE | `/spaces/<id>/persons/<pid>/upload-photo`, `/delete-photo` | editor or claimant | |
| GET | `/spaces/<id>/persons/<pid>/relationships` | viewer | |
| GET / POST / DELETE | `/spaces/<id>/relationships` | viewer / editor | Body `{fromId, toId, type}` |
| GET / POST | `/spaces/<id>/relationship-tags` | viewer / editor | |
| PATCH / DELETE | `/spaces/<id>/relationship-tags/<tagId>` | editor | |
| GET | `/spaces/<id>/path/<a>/<b>` | viewer | `data: null` when no path |
| GET | `/spaces/<id>/stats` | viewer | |
| GET | `/spaces/<id>/activity` | viewer | |

## Frontend (`frontend/`)

Vite + React 18 + Tailwind + D3. There's no router, state library or TypeScript.

- **`src/api.js`:** a singleton `ApiService` that holds the token and the current `spaceId`.
  - `setAuth()` sets both. `spacePath()` prefixes every space call.
  - A 401 response throws an error with `status = 401`, which the app turns into a logout.
  - The session (token, user, spaceId, personId) is stored in `localStorage` under `peoplegraph_session`.
  - `VITE_API_BASE` is only needed when the API is on another origin.
- **`src/App.jsx`:** the boot gate.
  - Not signed in → `LoginForm`, `RegisterForm` (picked automatically when `?invite=` is in the URL), or `BootstrapForm` (only when bootstrap is allowed).
  - Signed in with `needsClaim` → `ClaimOnboarding`.
  - Otherwise → `KinshipApp`.
- **`KinshipApp.jsx`:** the explorer shell.
  - It holds the persons, relationships, tags, selection, path result and root person, and all the modals: add or edit person, add link, invite, account, profile.
  - Header actions are **Add**, **Invite** and **Link**, plus a **More** menu for switching family (space), Who I am (release the claim, after a confirmation), Relationship tags and Account.
- **`FamilyTree.jsx`:** a radial D3 tree centred on the root person.
  - It does a breadth-first search over undirected relationships for up to 4 generations (rings), capped at `MAX_PER_RING` people per ring.
  - People on a highlighted path are added even when they're outside the rings.
  - It supports d3-zoom pan and zoom, including touch.
- **`PathFinder.jsx` + `PersonTypeahead.jsx`:** From and To pickers. "How am I related?" on a profile fills them in.
- **Visual style:** a calm slate canvas, one indigo accent, and no colours coded pink or blue by gender. `utils/relColors.js` maps relationship types to colours.

In development, Vite (:5173) proxies `/api`, `/uploads` and `/health` to Flask (:8010). In production, `npm run build` writes `frontend/dist`. Flask serves it and falls back to `index.html` for client-side routes. Without a build, `/` returns 503.

## Deployment

See [DEPLOY.md](../DEPLOY.md). In short:
- `Dockerfile` builds the SPA and runs `gunicorn -c gunicorn.conf.py "peoplegraph:create_app()"`.
- `docker-compose.yml` adds Caddy for HTTPS (`deploy/Caddyfile`) and an optional Mailpit (`--profile mail`).
- Photos live on the `photo_data` volume. Neo4j stays private and runs outside Compose (Desktop, Aura or a private network).
- `TRUST_PROXY=true` turns on `ProxyFix` behind Caddy.

## Product decisions worth keeping

- This is not a social network: no public profiles, feeds or discovery. Everything belongs to a space and is visible only to its members.
- Only owners can create invites, not editors. Keep it that way unless a family needs otherwise.
- Gender is male or female only for now. Revisit it in a later profile-fields story if families ask.
- The bootstrap owner is auto-claimed. Everyone else must claim, so nobody gets a duplicate Person.
- The archived Babel-in-browser UI is kept only for reference (`legacy/`). `/legacy` returns 410.
