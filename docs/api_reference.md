# BlastRadius OS — REST API Reference

**v0.9.1** (honestly closer to v0.7 but marketing said no)

Last updated: 2026-05-24 by Nico
TODO: get Priya to review the auth section, she rewrote the token flow in March and I haven't caught up

---

## Base URL

```
https://api.blastradius.io/v1
```

Staging is `https://staging-api.blastradius.io/v1` but don't trust it on Fridays — Kenji keeps deploying half-finished stuff.

---

## Authentication

All requests require a Bearer token in the Authorization header.

```
Authorization: Bearer <your_token>
```

Tokens expire after 24 hours. Refresh endpoint below. There was a whole thing with the JWT secret rotation in February (#CR-2291), don't ask.

### POST /auth/token

Get an access token.

**Request body:**
```json
{
  "client_id": "your_client_id",
  "client_secret": "your_client_secret",
  "grant_type": "client_credentials"
}
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_in": 86400,
  "token_type": "Bearer"
}
```

> NOTE: the `scope` field is still in the response but we stopped using it after JIRA-3341. ignore it.

---

## Blast Zones

The core thing. ATF-compliant distances, finally not in a spreadsheet.

### GET /zones

Returns all blast zones for the authenticated account.

**Query parameters:**

| param | type | required | notes |
|-------|------|----------|-------|
| `facility_id` | string | yes | |
| `standard` | string | no | defaults to `ATF_2023` — there's also `IME_v4` and `DOT_HMR` but DOT_HMR is half broken, see #441 |
| `include_archived` | bool | no | default false |
| `limit` | int | no | max 500, default 50 |

**Example request:**
```
GET /zones?facility_id=fac_88x2k&standard=ATF_2023
```

**Example response:**
```json
{
  "zones": [
    {
      "id": "zone_a9f3c",
      "facility_id": "fac_88x2k",
      "label": "Magazine A",
      "net_explosive_weight": 2500,
      "unit": "lbs",
      "inhabited_building_distance": 1847,
      "public_traffic_route_distance": 924,
      "intraline_distance": 184,
      "standard": "ATF_2023",
      "k_factor": 40,
      "last_verified": "2025-11-03T08:22:00Z"
    }
  ],
  "total": 1,
  "cursor": null
}
```

The `inhabited_building_distance` is in feet. I know, I know. We tried switching to meters in v0.8 and three customers called Rashida personally to complain.

---

### POST /zones

Create a new blast zone.

**Request body:**
```json
{
  "facility_id": "fac_88x2k",
  "label": "Magazine B",
  "net_explosive_weight": 500,
  "unit": "lbs",
  "standard": "ATF_2023",
  "magazine_type": "type_1",
  "barricaded": true
}
```

`magazine_type` valid values: `type_1`, `type_2`, `type_4`. Type 3 doesn't exist per ATF — took me embarrassingly long to figure that out, it's in a footnote on page 47 of the orange book.

**Response:** `201 Created` with the full zone object.

---

### GET /zones/:id

Get a single zone. Nothing fancy here.

---

### PUT /zones/:id

Full replace. We don't do PATCH yet. TODO: add PATCH before v1.0, Dmitri keeps asking

---

### DELETE /zones/:id

Soft delete only. We had a hard delete for like two weeks in staging and someone at the DOE demo almost gave themselves a heart attack. Rashida's orders: soft delete forever.

---

## Distance Tables

This is the whole point of the product, basically.

### GET /tables/distances

Compute distances for a given NEW (net explosive weight).

**Query parameters:**

| param | type | required | notes |
|-------|------|----------|-------|
| `new_lbs` | float | yes | |
| `standard` | string | no | default `ATF_2023` |
| `barricaded` | bool | no | default true |
| `magazine_type` | string | no | default `type_1` |

**Example:**
```
GET /tables/distances?new_lbs=1000&standard=ATF_2023&barricaded=true
```

**Response:**
```json
{
  "new_lbs": 1000,
  "standard": "ATF_2023",
  "barricaded": true,
  "distances": {
    "inhabited_building_distance": 2193,
    "public_traffic_route": 1097,
    "intraline": 219,
    "magazine_to_magazine": 109
  },
  "unit": "ft",
  "k_factors": {
    "inhabited_building_distance": 40,
    "public_traffic_route": 22.4,
    "intraline": 4,
    "magazine_to_magazine": 2
  }
}
```

The K-factor math is `D = K * W^(1/3)` where W is NEW in lbs. Spelled out because I kept getting questions about it. Vraiment pas compliqué mais bon.

---

### GET /tables/compatibility

Explosive compatibility group lookup. Still incomplete — we only have groups A through H right now.

**Query params:** `group_a`, `group_b` (both required, both letter strings)

Returns `{ "compatible": true/false, "notes": "..." }`

⚠️ Do NOT use this in production decisions without cross-referencing Table 12 of NAVSEA OP-5. This is a reference tool, not legal advice. We have that disclaimer in the ToS but I'm putting it here too because people keep ignoring the ToS.

---

## Facilities

### GET /facilities

List facilities. Standard pagination, `limit` and `cursor`.

### POST /facilities

```json
{
  "name": "Site Alpha",
  "address": "...",
  "license_number": "FEL-XXXX-XXXX",
  "license_type": "manufacturer",
  "atf_district": "SE"
}
```

`license_type` options: `manufacturer`, `dealer`, `importer`, `user_permittee`. There used to be a `range` type but it caused confusion and got folded into `user_permittee` in the March schema migration (#JIRA-8827).

### GET /facilities/:id

### PUT /facilities/:id

---

## Audit Log

### GET /audit

Every write operation is logged. Non-negotiable, this is an ATF compliance feature.

**Query params:** `facility_id`, `actor_id`, `action`, `from` (ISO8601), `to` (ISO8601), `limit`

**Response:**
```json
{
  "entries": [
    {
      "id": "audit_c2x9f",
      "actor_id": "usr_nt33f",
      "actor_email": "nico@example.com",
      "action": "zone.update",
      "resource_id": "zone_a9f3c",
      "diff": { "net_explosive_weight": [2000, 2500] },
      "timestamp": "2026-03-15T23:41:00Z",
      "ip": "104.28.x.x"
    }
  ]
}
```

Audit records are immutable. Don't even ask about bulk delete. Non. Nein. いいえ.

---

## Errors

We try to be consistent but honestly some of the older endpoints still return 200 with an `error` field in the body. Fixing that is on the v1.0 list (#444 if you're looking).

| code | meaning |
|------|---------|
| 400 | Bad request, check the `errors` array in response |
| 401 | Token missing or expired |
| 403 | Not authorized for this resource (facility scoping) |
| 404 | Not found |
| 409 | Conflict — usually means duplicate `license_number` |
| 422 | Validation error — NEW exceeds standard limits or invalid K-factor combination |
| 429 | Rate limited — 1000 req/min per client_id, contact us if that's actually a problem for you |
| 500 | Our fault, check status.blastradius.io |

---

## Webhooks

Documented separately because this section is already too long and I wrote the webhook docs at 3am and they need editing before I show anyone.

Draft is here: `docs/webhooks_draft.md` — blocked since April 9

---

## SDK

Python SDK: `pip install blastradius-sdk` — README is current as of v0.4.2, might be slightly behind

JavaScript/Node: exists, barely maintained, Tomás is supposed to take it over but I haven't heard back

---

*Questions → #api-help in Slack or file a GitHub issue. Please don't email me directly, I have 400 unread.*