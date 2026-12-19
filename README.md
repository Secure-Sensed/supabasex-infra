# Self-Hosted Supabase Infrastructure

A standalone, production-oriented self-hosted Supabase deployment packaged with Docker Compose. The stack provides a private API gateway, PostgreSQL, authentication, storage, realtime, edge functions, and an isolated network suitable for a dedicated backend project.

## Overview

This repository contains the complete Docker Compose topology and configuration volumes needed to operate Supabase independently: isolated database storage, dedicated JWT and API keys, prefixed container names, and localhost-only bindings for every service port. It is structured so multiple Supabase instances can run on the same host without sharing containers, projects, ports, or data.

## Services

| Service | Purpose |
|---|---|
| PostgreSQL | Primary database and metadata storage |
| Auth (GoTrue) | User authentication, sessions, and JWT issuance |
| PostgREST | Automatic REST API over the database schema |
| Realtime | WebSocket change subscriptions |
| Storage | Object storage API and file metadata |
| Envoy / API gateway | Public API entry point and key validation |
| Studio | Supabase dashboard |
| Meta | Database metadata and migration service |
| imgproxy | On-the-fly image transformations |
| Pooler | Transaction and session connection pooling |
| Edge Functions | Deno-based serverless functions |

## Requirements

- Docker Engine with Compose v2
- 4 GB RAM minimum
- A reverse proxy with TLS for public API access

## Getting Started

1. Review `docker-compose.yml` and choose host port mappings that do not conflict with other services on the host.
2. Generate fresh secrets and JWT keys for the deployment.
3. Set the required environment values (database password, JWT secrets, anon and service-role keys, ports, and hostnames).
4. Start the stack from the `supabase-docker` directory:

```bash
docker compose up -d
```

5. Verify the gateway and database are healthy before exposing the API through a reverse proxy.

## Configuration Files

- `docker-compose.yml` — full stack definition with prefixed container names.
- `docker-compose.*.yml` — optional add-ons for Caddy, Nginx, Envoy, pooler, S3, logs, and database versions.
- `volumes/api/` — gateway and proxy configuration.
- `volumes/db/` — database initialization SQL.
- `volumes/functions/` — edge function runtime and examples.
- `volumes/pooler/` — connection pooler configuration.
- `utils/` — key generation, API key rotation, password helpers, and upgrade scripts.

## Security Notes

- Bind service ports to `127.0.0.1` and expose only the API gateway through TLS.
- Use unique credentials for each deployment; never reuse keys between stacks.
- Keep environment files and database volumes out of version control.
- Back up database and storage volumes before upgrades.

## Repository Structure

```
supabasex-infra/
└── supabase-docker/
    ├── docker-compose.yml
    ├── docker-compose.*.yml
    ├── volumes/
    ├── utils/
    ├── tests/
    └── README.md
```
