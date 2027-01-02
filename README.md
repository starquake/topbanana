# Congratulations! You are the Top Banana!
Top Banana! is a self-hosted quiz service built with Go, focussing on simplicity and easy deployment.

[![Go Report Card](https://goreportcard.com/badge/github.com/starquake/topbanana)](https://goreportcard.com/report/github.com/starquake/topbanana)
![coverage](https://raw.githubusercontent.com/starquake/topbanana/badges/.badges/main/coverage.svg)

This is a personal project. The source is public, but I don't accept outside issues or pull requests.

Found a bug? Post it in [Discussions](https://github.com/starquake/topbanana/discussions).

## Demo

Try it live at **[demo.topbanana.app](https://demo.topbanana.app/)**. One click signs you in to a shared host account (no sign-up), so you can build and host a quiz. Everything resets daily.

### Game

https://github.com/user-attachments/assets/cb8c8f0b-d2e3-40e7-9753-fa029fd1b20a

### Admin interface

![Admin interface](https://github.com/user-attachments/assets/6746a9b3-68db-46c5-8161-5b3d59fd7664)

## Features
- **Quiz authoring**: Create and edit quizzes from the admin UI: title, description, and multi-option questions.
- **Gameplay**: Each player plays at their own pace; the leaderboard updates as they finish.
- **Self-hosted**: Run the published Docker image, or build the Go binary from source.

## Quick start (Docker)

A pre-built image is published to the GitHub Container Registry, so you can run Top Banana! without cloning the repo:

- `ghcr.io/starquake/topbanana:latest`: the newest release (recommended).
- `ghcr.io/starquake/topbanana:2026.7` / `:2026.7.1`: a specific release, pinned to the major.minor or the exact version.
- `ghcr.io/starquake/topbanana:edge`: the latest `main`; may include changes not yet in a release.
- `ghcr.io/starquake/topbanana:sha-<commit>`: an exact build.

```bash
docker run -d --name topbanana \
  -p 8080:8080 \
  -v topbanana_data:/home/nonroot/data \
  -e SESSION_KEY="$(openssl rand -hex 32)" \
  -e REGISTRATION_ENABLED=true \
  -e ADMIN_EMAILS=you@example.com \
  ghcr.io/starquake/topbanana:latest
```

The server listens on `http://localhost:8080`. Verify it's up:

```bash
curl http://localhost:8080/healthz
# {"status":"ok","checks":{"database":"healthy"}}
```

The image runs in production mode, so `SESSION_KEY` is required. Generate one with `openssl rand -hex 32` (rotating it invalidates every active session). The named volume keeps the SQLite database and uploaded media across restarts. With `REGISTRATION_ENABLED=true` and your address in `ADMIN_EMAILS`, sign up at `/register` to create the first admin, then drop `REGISTRATION_ENABLED` and restart to lock the instance down (see [Bootstrapping the first admin](#bootstrapping-the-first-admin)).

### Docker Compose

To run the same image with Compose, save this as `docker-compose.yml`:

```yaml
services:
  app:
    image: ghcr.io/starquake/topbanana:latest
    ports:
      - "8080:8080"
    environment:
      - SESSION_KEY=change-me # openssl rand -hex 32
      - REGISTRATION_ENABLED=true
      - ADMIN_EMAILS=you@example.com
    volumes:
      - topbanana_data:/home/nonroot/data
    restart: unless-stopped

volumes:
  topbanana_data:
```

Then start it and verify it's up:

```bash
docker compose up -d
curl http://localhost:8080/healthz
# {"status":"ok","checks":{"database":"healthy"}}
```

Building the image from source instead (and the bundled Mailpit mail catcher for local development) is covered in [`docs/development.md`](docs/development.md).

## Bootstrapping the first admin

Registration is closed by default, and a registered account cannot sign in until its email is verified. Without SMTP configured no verification mail is sent, so pick the method that matches whether you have email set up.

**No email configured (simplest for a fresh instance).** Both of these create an already-verified admin, so no verification mail is needed:

- Set `INITIAL_ADMIN_EMAIL` and `INITIAL_ADMIN_PASSWORD`, then start the server. It creates a verified admin from them on first boot and skips this step once any admin exists.
- Or run the server once with `-create-admin=you@example.com`. It reads a password on stdin and creates a verified admin.

**Email configured.** Once `SMTP_*` is set so verification mail is delivered:

- Start with `REGISTRATION_ENABLED=true`, open `/register`, and sign up. The first password-bearing registrant becomes admin. Verify the address from the email you receive, then restart with `REGISTRATION_ENABLED` unset.
- Or set `ADMIN_EMAILS` (comma-separated) and keep registration open: anyone who registers with a listed address becomes admin on signup.

Already registered but locked out because mail was not configured? Run the server once with `-verify-email=you@example.com` to mark that account verified.

## Configuration

Top Banana! is configured through environment variables. Sensible defaults apply in development; production deployments must set at least `SESSION_KEY` and `DB_URI` (the Docker image already sets `DB_URI`).

In a Compose `environment:` list, write values **unquoted** (`- BASE_URL=https://quiz.example.com`). The `- KEY="value"` form keeps the quotes as part of the value, which breaks URL-typed settings like `BASE_URL`.

### Server

- **`APP_ENV`**: `development` (default) or `production`. Production mode enforces `SESSION_KEY` and `DB_URI`. The published Docker image defaults to `production`.
- **`HOST`**: interface to bind. Defaults to `localhost`. The Docker image overrides this to `0.0.0.0`; set it explicitly in your own manifest if you run the binary directly.
- **`PORT`**: TCP port. Defaults to `8080`.
- **`DB_URI`**: modernc.org/sqlite connection string. Defaults in development to a local `file:topbanana.sqlite` with WAL, `busy_timeout`, and `foreign_keys` pragmas already applied; **required** in production (the image sets it to a file under the data volume).
- **`MEDIA_DIR`**: filesystem directory for uploaded images and audio. Defaults to `./media`. The Docker image writes it under the data volume (`/home/nonroot/data/media`) so uploads survive restarts; point it at a persistent path in your own deployment.
- **`TRUSTED_PROXY_IPS`**: comma-separated CIDR allow-list of reverse proxies whose `X-Forwarded-For` header the per-IP rate limiters should trust. Empty (default) means no proxy, so limiters bucket on the direct connection address. Set it when running behind a reverse proxy so rate limiting sees the real client IP.

### Database tuning

- **`DB_MAX_OPEN_CONNS`**: `database/sql` max open connections.
- **`DB_MAX_IDLE_CONNS`**: max idle connections held in the pool.
- **`DB_CONN_MAX_LIFETIME`**: Go duration string (e.g. `30m`) after which idle connections are recycled.

### Auth and access

- **`SESSION_KEY`**: secret used to HMAC-sign session cookies. Defaults to a random ephemeral key in development; **required** in production. Treat as a credential; rotating it invalidates every active session.
- **`ADMIN_EMAILS`**: comma-separated list of email addresses. A registrant whose trimmed + lowercased email matches an entry is promoted to `admin` on registration. The very first password-bearing registrant becomes admin regardless of this list. Defaults to empty.
- **`REGISTRATION_ENABLED`**: when `false` (the default), `GET/POST /register` return `404` and the "No account? Register" link is hidden on `/login`. Set to `true` to allow new sign-ups, typically just long enough to bootstrap your first admin, then unset to lock the instance down.

### Email

Outgoing mail (email verification, password reset, invites) is optional. Without `SMTP_HOST` the mailer is a no-op: the server boots and the diagnostics page at `/admin/email` shows a "disabled" badge.

- **`SMTP_HOST`**, **`SMTP_PORT`**, **`SMTP_FROM`**: SMTP server, port (1-65535), and From address (a bare `you@example.com`, or `Name <you@example.com>` for a display name). All three are required to enable mail; `SMTP_USERNAME` / `SMTP_PASSWORD` add optional auth.
- **`SMTP_TLS`**: require STARTTLS on the connection. Defaults to `true`; set `false` only for a plain local catch-all like Mailpit.
- **`BASE_URL`**: public URL of the instance (e.g. `https://quiz.example.com`), used as the prefix for links embedded in outgoing emails. Set it in production so verify/reset/invite links point at your real host.

### Gameplay

- **`REVEAL_DELAY`**: Go duration string (e.g. `1500ms`) for the per-question reveal beat. Defaults to a small value chosen for live play.
- **`SESSION_START_COUNTDOWN`**: Go duration string (e.g. `60s`) for the host's "Start in 60s" last-call countdown in a hosted live session. Defaults to 60 seconds.

## Behind a reverse proxy (HTTPS)

To serve Top Banana! over HTTPS on your own domain, run it behind a reverse proxy that obtains and renews TLS certificates for you, such as [Caddy](https://caddyserver.com/). Publish the container's port on the loopback address only (`-p 127.0.0.1:8080:8080`), so the app is not reachable over plain HTTP from outside, and proxy your name to it. A complete Caddyfile:

```caddyfile
quiz.example.com {
	reverse_proxy 127.0.0.1:8080 {
		flush_interval -1
	}
}
```

`flush_interval -1` sends live updates (server-sent events) out at once. With a containerised proxy such as [SWAG](https://docs.linuxserver.io/general/swag/), put both containers on a Docker network they share and drop the `ports:` mapping, so the proxy reaches the app over that network. The hosted environments' own setup (rootless Podman behind Caddy) is in [`deployments/README.md`](deployments/README.md).

Two settings pair with a proxy:

- **`BASE_URL`**: set it to your public URL (e.g. `https://quiz.example.com`) so links in outgoing emails resolve.
- **`TRUSTED_PROXY_IPS`**: set it to the proxy's address as the app sees it, so the per-IP rate limiters read the real client IP from `X-Forwarded-For` instead of the proxy's. With Docker's port publishing, a proxy on the same host usually arrives from the gateway of the container's Docker network. With rootless Podman's `pasta:--host-lo-to-ns-lo` network it arrives from `127.0.0.1/32`. For a proxy on a shared Docker network, use that network's subnet, which you can look up with `docker network inspect <network> --format '{{range .IPAM.Config}}{{.Subnet}}{{end}}'`. If the proxy is on several networks, use the one it shares with Top Banana!; a subnet from another network silently falls back to bucketing every request on the proxy's address.

## Troubleshooting

- **`address already in use` on `:8080`**: another process holds the port. Publish a different host port (`-p 8081:8080`) or, when running the binary directly, set `PORT` to a free one.
- **`SESSION_KEY must be set in production`**: the instance is in production mode with no `SESSION_KEY`. Generate one (`openssl rand -hex 32`), set it, and restart.
- **`database is locked` under load**: SQLite serialises writes. The default connection string enables WAL mode, a `busy_timeout`, and immediate transactions; if you set a custom `DB_URI`, add the same `?_pragma=foreign_keys(1)&_pragma=journal_mode(WAL)&_pragma=busy_timeout(5000)&_txlock=immediate`. The server refuses to start without `foreign_keys`, a non-zero `busy_timeout`, and `_txlock=immediate`.

## Development

Building from source, the project layout, the dev server, and the test suite are covered in [`docs/development.md`](docs/development.md). The working rules are in [`CONTRIBUTING.md`](CONTRIBUTING.md).

## AI use

I use AI extensively while writing this codebase. Every single line of code is reviewed and signed off before it lands. Media (sounds, images, videos) is not AI-generated.

See [`AI_POLICY.md`](AI_POLICY.md) for the full policy, including how AI-assisted contributions are handled.
