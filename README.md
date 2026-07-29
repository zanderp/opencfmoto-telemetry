# OpenCfMoto telemetry (Cloudflare Worker)

Anonymous **install heartbeats** + **crash/error reports** for [OpenCfMoto](https://github.com/zanderp/open-cfmoto).

- Client sends a random UUID (not an account, phone number, Google id, or bike SSID).
- Riders can turn this off in **Setup → Privacy**.
- No GPS routes, no Wi‑Fi passwords, no dash video.

## Endpoints

| Method | Path | Body | Notes |
|--------|------|------|--------|
| `POST` | `/v1/ping` | JSON | `uuid`, `type` (`ping`\|`crash`\|`error`), `version`, `versionCode`, `androidSdk`, `locale`, optional `payload` |
| `GET` | `/v1/stats` | — | Aggregates. If `ADMIN_TOKEN` secret is set, requires `Authorization: Bearer …` |
| `GET` | `/health` | — | Liveness |

## Deploy

```bash
npm install
npx wrangler login
npx wrangler d1 create opencfmoto-telemetry
# paste database_id into wrangler.toml
npm run db:init
npx wrangler secret put ADMIN_TOKEN   # optional, for /v1/stats
npm run deploy
```

**Live:** `https://opencfmoto-telemetry.hello-3d9.workers.dev`

Point the Android app at the worker URL via Gradle (already the default in OpenCfMoto):

```properties
# gradle.properties (local) or -PtelemetryUrl=...
telemetryUrl=https://opencfmoto-telemetry.hello-3d9.workers.dev
```

## Stats example

```bash
curl -sH "Authorization: Bearer $ADMIN_TOKEN" \
  https://opencfmoto-telemetry.hello-3d9.workers.dev/v1/stats
```

Returns unique devices, active 24h / 7d, crash/error totals, and version breakdown.
