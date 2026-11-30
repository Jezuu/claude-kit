# Claude Kit

Una pequeña aplicación web para construir el `CLAUDE.md` y la carpeta `.claude/` de cualquier proyecto: comandos, skills, subagentes, hooks, servidores MCP,
notas de sesión y tus propias carpetas. Montas el proyecto en el navegador, se guarda solo y lo descargas en ZIP o TAR para copiarlo a tu código.

La interfaz está en español e inglés. Todo lo que se genera para Claude va en inglés.

## Documentación

- **[Guía de uso](docs/USER_GUIDE.es.md)**: cómo se usa cada parte de la aplicación, con capturas ([in English](docs/USER_GUIDE.md)). También está dentro de la aplicación (botón **?**).

## Ejecutarlo

Solo necesitas [Docker](https://docs.docker.com/get-docker/).

```bash
docker run -d --name claude-kit --restart unless-stopped \
  -p 127.0.0.1:8765:8765 -v claude-kit-data:/data \
  jezuu/claude-kit:latest
```

Abre <http://localhost:8765> y crea tu cuenta. O con Docker Compose: descarga [`docker-compose.yml`](docker-compose.yml) y ejecuta `docker compose up -d`.

- Tus proyectos viven en el volumen `claude-kit-data`. Cópialo como cualquier volumen de Docker, o usa **Copia de seguridad** dentro de la aplicación.
- Para actualizar: `docker pull jezuu/claude-kit:latest`, y borra y vuelve a crear el contenedor (el volumen conserva tus datos). Fija una versión como `jezuu/claude-kit:1.0.0` si no quieres actualizaciones inesperadas.
- El puerto solo se publica en `127.0.0.1`. El contenedor corre sin root, con el sistema de archivos de solo lectura y sin capacidades extra.

## Configuración

Variables de entorno (ver [`.env.example`](.env.example)); todas son opcionales:

| Variable | Qué hace |
|---|---|
| `KIT_PORT` | Puerto (por defecto 8765). |
| `KIT_AUTH` | `on` (por defecto, hay que iniciar sesión) u `off` (una sola persona en local, sin login). |
| `KIT_REGISTRATION` | `open` (por defecto) o `closed` (nadie nuevo puede crear cuenta). |
| `KIT_PUBLIC_URL` | La dirección con la que abres la aplicación, por ejemplo `https://kit.ejemplo.com`. Indícala cuando pongas la aplicación detrás de un proxy inverso (Nginx Proxy Manager, Traefik, Caddy…): así acepta las peticiones de esa dirección. El proxy debe apuntar al puerto del contenedor (8765). |
| `KIT_GOOGLE_CLIENT_ID/SECRET`, `KIT_GITHUB_CLIENT_ID/SECRET` | Inicio de sesión opcional con Google y GitHub. Los botones solo aparecen si se configuran. Callback: `<KIT_PUBLIC_URL>/api/auth/oauth/<google o github>/callback`. |

No incluido: verificación del correo ni recuperar o cambiar la contraseña (necesitan un servicio de correo). Mientras tanto, usa `KIT_REGISTRATION=closed` cuando ya se hayan registrado las personas que quieras.

## Licencia

[MIT](LICENSE)
