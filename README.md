# Claude Kit

A small web app to build the `CLAUDE.md` and the `.claude/` folder of any project: commands, skills, subagents, hooks, MCP servers, session notes and
your own folders. You put the project together in the browser, it saves itself, and you download it as a ZIP or TAR to drop into your code.

The interface is available in Spanish and English. Everything generated for Claude is written in English.

## Documentation

- **[User guide](docs/USER_GUIDE.md)**: how to use every part of the app, with screenshots ([en español](docs/USER_GUIDE.es.md)). It is also inside the app (the **?** button).

## Run it

You only need [Docker](https://docs.docker.com/get-docker/).

```bash
docker run -d --name claude-kit --restart unless-stopped \
  -p 127.0.0.1:8765:8765 -v claude-kit-data:/data \
  jezuu/claude-kit:latest
```

Then open <http://localhost:8765> and create your account. Or, with Docker Compose, download [`docker-compose.yml`](docker-compose.yml) and run `docker compose up -d`.

- Your projects live in the `claude-kit-data` volume. Back it up like any Docker volume, or use **Backup** inside the app.
- To update: `docker pull jezuu/claude-kit:latest`, then remove and start the container again (the volume keeps your data). Pin a version such as `jezuu/claude-kit:1.0.0` to avoid surprise updates.
- The port is only published on `127.0.0.1`. The container runs without root, with a read-only filesystem and no extra capabilities.

## Configuration

Environment variables (see [`.env.example`](.env.example)); all are optional:

| Variable | Meaning |
|---|---|
| `KIT_PORT` | Port (default 8765). |
| `KIT_AUTH` | `on` (default, sign-in required) or `off` (single local person, no sign-in). |
| `KIT_REGISTRATION` | `open` (default) or `closed` (nobody new can create an account). |
| `KIT_PUBLIC_URL` | The address you open the app with, for example `https://kit.example.com`. Set it when you put the app behind a reverse proxy (Nginx Proxy Manager, Traefik, Caddy…): the app then accepts requests for that address. The proxy must forward to the container port (8765). |
| `KIT_GOOGLE_CLIENT_ID/SECRET`, `KIT_GITHUB_CLIENT_ID/SECRET` | Optional sign-in with Google and GitHub. The buttons only appear when configured. Callback URL: `<KIT_PUBLIC_URL>/api/auth/oauth/<google or github>/callback`. |

Not included: email verification and password reset or change (they need an email service). Until then, use `KIT_REGISTRATION=closed` once the people you want have signed up.

## License

[MIT](LICENSE)
