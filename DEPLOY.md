# Deploying THE LUMINARIES

## Why the GitHub Pages link is blank

GitHub Pages is enabled on this repository (branch `main`, folder `/`). It publishes `index.html`
as-is, and that file loads the Vite dev entry `/src/main.tsx`, which only exists while the Vite dev
server is running. On Pages that request 404s, so the page stays blank.

This is not a static site: `server.ts` is an Express server that owns the API, the login sessions and
a SQLite database. **GitHub Pages cannot run it** — the public website, the `/admin` workspace and
every sign-in need the Node server. Deploy it to a Node host instead, and turn Pages off.

## What the app needs

- Node.js 24+
- A writable directory for the SQLite database (and uploaded media), mounted as a persistent disk
- HTTPS in front of it — in production the session cookie is marked `Secure`

## Build and run

```sh
npm ci
npm run build          # writes dist/
NODE_ENV=production npm start   # = tsx server.ts --production, serves dist/ + /api on $PORT
```

The server listens on `0.0.0.0:$PORT` (default 3000). Verify with:

```sh
curl -sI http://localhost:3000/            # 200 HTML
curl -s  http://localhost:3000/api/auth/session   # {"user":null,"profile":null}
```

## Environment variables

| Name | Purpose |
| --- | --- |
| `PORT` | Port to listen on. Most hosts set this for you. |
| `ADMIN_USERNAME` | Administrator username for `/admin`. |
| `ADMIN_PASSWORD` | Administrator password, 12+ characters. The account is (re)provisioned on start. |
| `DATABASE_PATH` | SQLite file path. Point it inside the persistent disk, e.g. `/data/luminaries.sqlite`. |

Keep `ADMIN_USERNAME` / `ADMIN_PASSWORD` in the host's secret settings, never in the repository.

## Option A — Render (free tier works)

1. Create a **Web Service** from this repository.
2. Build command: `npm ci && npm run build`
3. Start command: `npm start`
4. Add the environment variables above, plus `NODE_ENV=production`.
5. Add a **Disk** mounted at `/data` and set `DATABASE_PATH=/data/luminaries.sqlite`
   (without a disk the database resets on every deploy/restart).
6. Deploy, then open the service URL. `/admin` is the administrator portal.

## Option B — Railway / Fly.io / any Node host

Same build and start commands, same environment variables. Mount a volume for the SQLite file and
set `DATABASE_PATH` to a path inside it.

## Option C — Your own server with Docker

```dockerfile
FROM node:24-bookworm-slim
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
ENV NODE_ENV=production PORT=3000 DATABASE_PATH=/data/luminaries.sqlite
VOLUME /data
EXPOSE 3000
CMD ["npm", "start"]
```

```sh
docker build -t luminaries .
docker run -d -p 3000:3000 --env-file .env.production -v luminaries-data:/data luminaries
```

Put a TLS-terminating reverse proxy (Caddy, nginx, or your host's load balancer) in front of it.
