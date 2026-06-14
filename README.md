# Neighbourly API

A JSON REST API for a hyperlocal community platform. Neighbourly connects people to their neighborhood: they discover local **service providers**, read and write neighborhood **posts**, and **book** services. Built with Elixir and Phoenix.

- **Stack:** Elixir 1.15+, Phoenix 1.8, Ecto, PostgreSQL
- **Auth:** JWT (Guardian) with Bcrypt-hashed passwords
- **Server:** Bandit, CORS enabled, JSON-only
- **Keys:** UUID (`binary_id`) primary keys throughout
- **Geo:** Latitude/longitude on users, neighborhoods, and providers

---

## Table of contents

- [Domain model](#domain-model)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Authentication](#authentication)
- [API reference](#api-reference)
- [Response format](#response-format)
- [Testing](#testing)
- [Deployment](#deployment)
- [Project layout](#project-layout)

---

## Domain model

Five resources, organized into Phoenix contexts under `lib/neighbourly_api/`.

| Resource | Context | Key fields |
|----------|---------|-----------|
| **User** | `Accounts` | `name`, `email`, `phone`, `hashed_password`, `neighborhood_id`, `latitude`, `longitude` |
| **Neighborhood** | `Locations` | `name`, `city`, `description`, `latitude`, `longitude` |
| **Post** | `Content` | `title`, `body`, `category`, `user_id`, `neighborhood_id` |
| **ServiceProvider** | `Providers` | `name`, `service_type`, `description`, `contact_info`, `neighborhood_id`, `latitude`, `longitude` |
| **Booking** | `Bookings` | `status`, `scheduled_at`, `notes`, `price`, `user_id`, `service_provider_id` |

Relationships:

- A **Neighborhood** has many users, posts, and service providers.
- A **User** belongs to a neighborhood and has many posts and bookings.
- A **Post** belongs to a user and a neighborhood.
- A **ServiceProvider** belongs to a neighborhood and has many bookings.
- A **Booking** belongs to a user and a service provider.

Bookings move through a fixed status lifecycle: `pending` → `confirmed` → `completed`, or `cancelled`. `scheduled_at` must be in the future.

---

## Requirements

- **Elixir** ~> 1.15 and a compatible Erlang/OTP
- **PostgreSQL** running locally (or reachable via `DATABASE_URL`)

---

## Quick start

```bash
# 1. Install deps, create + migrate the database, seed it, build assets
mix setup

# 2. Start the server
mix phx.server
# or inside IEx:
iex -S mix phx.server
```

The API is served at `http://localhost:4000`. All endpoints live under `/api`.

Smoke test:

```bash
curl http://localhost:4000/api/neighborhoods
```

---

## Configuration

Local development defaults (`config/dev.exs`):

| Setting | Default |
|---------|---------|
| Database | `neighbourly_api_dev` on `localhost` |
| DB user / pass | `postgres` / `postgres` |
| HTTP port | `4000` |

Override the Postgres connection by editing `config/dev.exs`, or set `DATABASE_URL` in production (`config/runtime.exs`).

**JWT secret.** Guardian signs tokens with `GUARDIAN_SECRET`. A development fallback is used if the env var is unset:

```bash
export GUARDIAN_SECRET="your-strong-secret"
```

Set a real secret in every non-dev environment.

---

## Authentication

Auth is JWT-based via [Guardian](https://hexdocs.pm/guardian). Register or log in to receive a token, then send it on protected requests:

```
Authorization: Bearer <token>
```

The verification pipeline lives in `lib/neighbourly_api_web/plugs/auth_pipeline.ex` (`VerifyHeader` + `LoadResource`, `Bearer` realm). Failures are rendered by `AuthErrorHandler`.

### Register

`POST /api/auth/register`

```json
{
  "name": "Ada Lovelace",
  "email": "ada@example.com",
  "phone": "+2348012345678",
  "password": "secret123",
  "neighborhood_id": "<uuid>",
  "latitude": 6.5244,
  "longitude": 3.3792
}
```

Validations: `name`, `email`, and `neighborhood_id` are required; email must contain `@` and be unique; password is at least 6 characters; coordinates must be within valid lat/long ranges.

Returns `201 Created` with a token and the user:

```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "token": "eyJhbGci...",
    "user": { "id": "...", "name": "Ada Lovelace", "email": "ada@example.com" }
  }
}
```

### Log in

`POST /api/auth/login`

```json
{
  "emailOrPhone": "ada@example.com",
  "password": "secret123"
}
```

Returns `200 OK` with a fresh token, or `401 Unauthorized` on bad credentials.

---

## API reference

All routes are prefixed with `/api` and exchange JSON.

### Auth

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/auth/register` | Create a user, return a JWT |
| `POST` | `/auth/login` | Authenticate by email **or** phone, return a JWT |

### Neighborhoods

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/neighborhoods` | List neighborhoods |
| `GET` | `/neighborhoods/:id` | Get one |
| `POST` | `/neighborhoods` | Create |
| `PUT/PATCH` | `/neighborhoods/:id` | Update |
| `DELETE` | `/neighborhoods/:id` | Delete |

### Posts

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/posts` | List posts |
| `GET` | `/posts/:id` | Get one |
| `POST` | `/posts` | Create |
| `PUT/PATCH` | `/posts/:id` | Update |
| `DELETE` | `/posts/:id` | Delete |

### Service providers

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/providers` | List providers |
| `GET` | `/providers/:id` | Get one |
| `POST` | `/providers` | Create |
| `PUT/PATCH` | `/providers/:id` | Update |
| `DELETE` | `/providers/:id` | Delete |
| `GET` | `/providers/:provider_id/bookings` | List a provider's bookings |

### Bookings

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/bookings` | List bookings |
| `GET` | `/bookings/:id` | Get one |
| `POST` | `/bookings` | Create a booking |
| `PUT/PATCH` | `/bookings/:id` | Update |
| `DELETE` | `/bookings/:id` | Delete |
| `GET` | `/my-bookings` | Current user's bookings |
| `PATCH` | `/bookings/:id/status` | Update booking status |

Create a booking:

```bash
curl -X POST http://localhost:4000/api/bookings \
  -H "Content-Type: application/json" \
  -d '{
    "booking": {
      "user_id": "<uuid>",
      "service_provider_id": "<uuid>",
      "scheduled_at": "2026-07-01T10:00:00Z",
      "notes": "Front gate needs welding",
      "price": "150.00"
    }
  }'
```

Update status:

```bash
curl -X PATCH http://localhost:4000/api/bookings/<uuid>/status \
  -H "Content-Type: application/json" \
  -d '{ "status": "confirmed" }'
```

Allowed statuses: `pending`, `confirmed`, `completed`, `cancelled`.

---

## Response format

Auth endpoints return a consistent envelope:

```json
{ "success": true, "message": "...", "data": { ... } }
```

On validation failure:

```json
{
  "success": false,
  "message": "Registration failed",
  "errors": { "email": ["has already been taken"] }
}
```

Resource endpoints render through their JSON views (`*_json.ex`) and the shared `FallbackController`, which maps `{:error, changeset}` to `422` and not-found to `404`.

---

## Testing

```bash
mix test
```

The `test` alias creates and migrates the test database first. See [`TESTING_GUIDE.md`](TESTING_GUIDE.md) and [`API_TESTING.md`](API_TESTING.md) for manual flows. Two Postman collections are included for exploratory testing:

- `NeighbourlyAPI.postman_collection.json`
- `NeighbourlyAPI_CRUD.postman_collection.json`

Run the full pre-commit gate (compile with warnings as errors, unused-dep check, format, tests):

```bash
mix precommit
```

---

## Deployment

The project ships with a `Dockerfile` and `fly.toml` for [Fly.io](https://fly.io). Releases are configured in `mix.exs` (`mix release neighbourly_api`).

Required production environment:

| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` | Postgres connection string |
| `SECRET_KEY_BASE` | Phoenix session/signing secret |
| `GUARDIAN_SECRET` | JWT signing secret |
| `PHX_HOST` | Public hostname |

Run migrations on release via `NeighbourlyApi.Release` (`lib/neighbourly_api/release.ex`).

---

## Project layout

```
lib/
  neighbourly_api/            # Business logic (contexts + schemas)
    accounts/                 # Users, authentication
    locations/                # Neighborhoods
    content/                  # Posts
    providers/                # Service providers
    bookings/                 # Bookings
    guardian.ex               # JWT token <-> user
  neighbourly_api_web/
    controllers/              # API controllers + JSON views
    plugs/auth_pipeline.ex    # Guardian Bearer-token pipeline
    router.ex                 # Routes
config/                       # dev / test / prod / runtime config
priv/repo/                    # Migrations + seeds
test/                         # Test suite
```

See [`AGENTS.md`](AGENTS.md) for contributor and tooling notes.
