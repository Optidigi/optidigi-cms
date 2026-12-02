# Deploy Optidigi CMS

[Optidigi/infra](https://github.com/Optidigi/infra) runs the CMS on the prod server, from its own `apps/optidigi-cms/compose.yaml`. Nobody pulls, pins or runs Compose by hand: this repo decides what is released and the server keeps it running (see infra's README, "Release channels").

| Environment | Host | Follows |
| --- | --- | --- |
| staging | `cms-staging.optidigi.nl` | `:main` |
| prod | `cms.optidigi.nl` | `:stable` |

## How a commit reaches prod

1. GitHub Actions tests and builds the standalone Next.js image, checks that it upgrades a database created by the `:stable` image, and runs the admin journeys against it (see [Testing and CI](../docs/how-it-works.md#testing-and-ci)).
2. A green `main` commit publishes `ghcr.io/optidigi/optidigi-cms:sha-<commit>` and moves `:main`. Staging runs it within about 5 minutes.
3. **Actions → release** (or pushing a `v*` tag) moves `:stable` to an image CI already built; it never rebuilds. Prod follows within about 5 minutes. On weekdays at 10:00 the release workflow also releases `main` by itself when every commit since the last release came from Renovate and CI is green.

Before a prod deploy, infra dumps the Postgres database (`infra.snapshot=postgres`). The app runs `payload migrate` from the new image before starting Next.js, so a failed migration keeps it from becoming healthy; infra then rolls back to the last good deploy and emails.

## Roll back

Run **Actions → release** with the previous commit. Migrations must only add things (columns, tables) so the previous image still works on the newer schema; remove or rename in a later release.

## Check a release

- `/api/health` and `/admin/login` answer 200;
- signed out, `POST /api/assistant/models` answers 401 and `/api/globals/platform` 403;
- anonymous `GET /api/pages?where[tenant.slug][equals]=…` returns published documents only.

## Configuration and secrets

Secrets live encrypted (sops) in infra under `secrets/optidigi-cms/<env>.env` and `<env>.files/`:

- `POSTGRES_PASSWORD` and `PAYLOAD_SECRET`. Use hex values (`openssl rand -hex 32`) so the password is safe in the Postgres URL.
- Optional `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` and `SMTP_FROM_ADDRESS` for password-reset email. Without them, reset links appear in the app logs.
- `preview_signing_key`, mounted as a file and read through `PREVIEW_SIGNING_KEY_FILE`. The app runs as UID 1000, which must own it (`owners`).

Requests reach the app only through the Cloudflare tunnel. Postgres sits on an internal network; uploads and database files are under `/srv/data/optidigi-cms/<env>/`.

To create the first operator on an empty database, run the `bootstrap-operator` command with `OPS_BOOTSTRAP_EMAIL` and `OPS_BOOTSTRAP_PASSWORD_FILE` (see the [README](../README.md)).

[compose.yaml](compose.yaml) is a standalone reference stack. It needs `IMAGE` set to a pinned image (`ghcr.io/optidigi/optidigi-cms@sha256:…`); infra does not use it.

## Websites

- The assistant (`/api/assistant/chat`) streams through Cloudflare; keep that route free of Traefik buffering and shared caching.
- Each website's AI connection is set up under Settings → AI by a platform admin.
- Websites read published content, and drafts with a preview grant, through Payload's REST API (e.g. optidigi.nl: `/api/site-settings` and `/api/pages`).
