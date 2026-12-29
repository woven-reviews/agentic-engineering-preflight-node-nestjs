# Environment Preflight — Node.js + NestJS

A tiny app on the **same stack** you'll use for the assessment — Node.js 24 + NestJS + TypeORM +
Postgres backend, React + TypeScript + Vite frontend, all orchestrated with Docker Compose. It
does nothing interesting on purpose: its only job is to confirm your machine can **build and run
the stack** *before* your timer starts, so you don't lose any of your window to setup.

Run this ahead of time. If it comes up green, you're ready.

## Run it

```bash
docker compose up --build
```

First run pulls the base images, runs `npm ci`, installs Playwright's Chromium, and builds the
session-log extractor's image — that's the slow part. The `Dockerfile`, every `package.json` and
`package-lock.json` are exact copies of the assessment's, so those image layers are reused as-is
when the real app builds. Subsequent runs are fast.

Then open:

- **Frontend:** <http://localhost:5174> — should show **✅ Stack is up** with `database: ok`.
- **API health:** <http://localhost:3100/api/v1/health> → `{"status":"ok"}`

Seeing the green check on the frontend means the whole chain works: the frontend built and
served, reached the backend through the same Vite proxy the real app uses, and the backend ran
its TypeORM migration and queried Postgres.

Once the green check shows, the page also gives you your pre-flight key,
`WOVEN-PREFLIGHT-GREEN`, and a **Return to Woven to unlock your assessment** button, which opens
<https://scenarios.woventeams.com/preflight/passed?key=WOVEN-PREFLIGHT-GREEN>. If the link doesn't
unlock your assessment, paste the key into your Woven Getting Started page. The key and the
button only appear on a green check.

The `playwright` and `extractor` services exit immediately with code 0 — they're only there to
warm their image builds.

## Using podman

Podman works in place of Docker for this preflight and the session-log exports, with nothing
Docker-branded installed. Set it up once:

```sh
brew install podman podman-compose            # Linux: your package manager's podman and podman-compose
podman machine init --cpus 4 --memory 8192    # macOS/Windows; the 2 GB default is too small
podman machine start
```

Run `podman machine start` again after every reboot. Then run the preflight with
`podman-compose` in place of `docker compose`:

```sh
podman-compose up --build
```

Everything else above holds: the same URLs and green check, `API_PORT` and `FRONTEND_PORT`
to move the ports, and `podman-compose down` to tear down. The session-log exports below use
Docker when its engine answers and podman otherwise.

## If it doesn't come up

- **Docker not running** — start Docker Desktop (or `podman machine start`) and retry.
- **Port already in use** (5174, 3100) — stop whatever's using it, or set `FRONTEND_PORT` or
  `API_PORT`:

  ```bash
  API_PORT=3101 FRONTEND_PORT=5175 docker compose up --build
  ```

- **Slow first build** — expected. `npm ci` and the Playwright browser download are the long
  poles; let them finish once.
- **The web container waits** — it starts only once the API's health check passes, which waits
  on Postgres, so bring the whole thing up together rather than starting services individually.

- **Windows: a script fails with `bad interpreter`, `$'\r': command not found`, or `no such file
  or directory`.** Your copy was cloned before we fixed line endings, and `git pull` doesn't
  rewrite files you already have. Delete the folder and clone again, or run this from the repo
  root (it discards any local changes):

  ```bash
  git rm -r --cached -q .
  git reset --hard
  ```

Tear down with `docker compose down`. Leave the images in place — keeping them cached is the
point.

## What's inside

Almost nothing, deliberately.

- `apps/api/` — one NestJS app with a single `ping` table, one TypeORM migration (run before the
  server starts, as in the assessment), and two endpoints: `health` (the API is answering) and
  `health/db` (it round-trips to Postgres).
- `apps/web/` — one page that calls `health/db` and renders the result.

The dependency manifests are the interesting part, not the code: they mirror the assessment's so
the caches this primes are the ones you'll actually use. That's also why `apps/*/package.json`
lists scripts and packages this tiny app never uses.

## Session log extraction

Manual exports run in a container under Docker or podman; no host Python installation is
needed. The extractor image installs the pinned `session-log-extractors` v0.1.3 release.
Docker or podman must be running, and the first image build needs network access to install
the library; `up --build` above already warms that build for you.

For a manual export, invoke the Claude command or Codex/Copilot skill from this checkout's
root. They run `scripts/export_session_logs.sh`, which builds `scripts/Dockerfile`, mounts only
the relevant harness session data read-only, and writes exports into the checkout. The
extractors produce JSON only, with images inline; upload only the JSON files to Qualified.
Markdown exports and image-description steps are no longer used.

Manual exports are scoped to sessions belonging to the current repository. Use `--strict`
to restrict selection to sessions started in the checkout root. `--help` lists the
supported options, including `--output`, explicit session selection, and
`--tool-result-bytes`. The wrappers retain the repository's 4,096-byte result cap even
though the library default is larger.
