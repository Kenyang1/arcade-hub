<p align="center">
  <img src="docs/assets/banner.jpg" alt="Kiko, the Arcade Hub mascot, waving next to the Arcade Hub title" width="100%">
</p>

<h1 align="center">Arcade Hub</h1>

<p align="center">
  <b>Play retro homebrew games in your browser. Save, close the tab, and pick up later on any device.</b><br>
  React · Express · MongoDB · Kubernetes · EmulatorJS
</p>

<p align="center">
  CS 370, Fall 2026 · Kenyang Lual, Soham Deshmukh, Khoi Ho
</p>

---

<img src="docs/assets/kiko.svg" alt="Kiko waving" width="120" align="right">

## Meet Kiko

Kiko is our mascot: a round, coral arcade fan with a joystick antenna and a
game pad on its belly. Kiko stars in our demo walkthrough and shows up in the
slides. Whenever you see Kiko, someone is about to beat a high score.

## What it is

Arcade Hub is a web arcade for free homebrew retro games. Games run inside the
player's own browser through [EmulatorJS](https://emulatorjs.org), so there is
no streaming lag. The backend manages every play session: it serves the game
files, stores each save, takes autosaves, spots idle players and restores
progress on any device. Everything runs on Kubernetes.

Every game in the catalog is freely distributable homebrew or public domain.
The list, with each license, is in [docs/games.md](docs/games.md).

## Features

### Browse and play

<img src="docs/screenshots/library.jpg" alt="The Arcade Hub library: a Recent games row and the full library with search, sort and a grid or list view">

- **Library** with search, sort by title, a grid or list view, and a Recent
  games row once you've played.
- **A page for every game** with its description, a Play button, Edit, and your
  saves for that game.
- **Browse without an account, sign in to play.** EmulatorJS starts the game
  right in the tab, served from our own server rather than a public CDN.
- **Add, edit and delete games** from the browser.
- **Keyboard shortcuts** everywhere, shown in the hint bar at the bottom.

<p>
  <img src="docs/screenshots/game-page.jpg" alt="Brick Breaker's game page with Play and Edit buttons and two saves" width="64%">
  <img src="docs/screenshots/mobile.jpg" alt="The library on a phone" width="22%">
</p>

### Save, close the tab, resume anywhere

<img src="docs/screenshots/my-saves.jpg" alt="My Saves: autosaves and manual saves grouped by day, two manual saves showing AI labels">

- **Sign in** with a username and password. Passwords are hashed with
  `scrypt` and a salt per user; the API hands back a JWT.
- **Save** any time, and **autosave** runs every minute while you play.
- **Closing the tab** sends one last autosave, so you lose at most a minute.
- **AI save labels.** A manual save also sends a screenshot of the game, and
  Gemini writes a short label such as *Level 1 · score 1120*. If the AI is off,
  fails or isn't sure, the save still works and shows its time instead.
- **My Saves** lists every save, newest first. **Resume** loads that exact spot.

### Managed by Kubernetes

<img src="docs/screenshots/demo-save.jpg" alt="Scene from the demo: Kiko saves a game while the API, MongoDB and Gemini light up">

- **Two API pods** behind one Service. If one goes down, saves keep landing on
  the other; a readiness probe on `/api/health` holds traffic until a new pod
  is ready.
- **MongoDB** runs as a StatefulSet on a persistent volume, with game and save
  files in GridFS.
- **CronJobs:** `idle-sweep` runs every 5 minutes and marks a session idle after
  10 minutes with no heartbeat; `prune-autosaves` runs Sundays at midnight and
  keeps the latest five autosaves per game. Manual saves are never touched.
- **CI on every pull request:** install, test and build, Docker images, an API
  health check and a web check, plus one teammate's approval.

## How it fits together

```
Browser ── React app + EmulatorJS
   │
   ▼
Kubernetes namespace "arcade"
   ├─ web pod (nginx) ........ serves the React app and EmulatorJS
   ├─ API Service ─► 2 API pods (Express + TypeScript) ──► Gemini (save labels)
   ├─ MongoDB StatefulSet .... games and saves in GridFS
   └─ CronJobs ............... idle-sweep, prune-autosaves
```

| Part | Choice |
| --- | --- |
| Web app | React and TypeScript on Vite, React Router, EmulatorJS served from our own origin |
| API | Express 5 and TypeScript on Node 22 |
| Contract | `packages/contracts`: zod schemas for every request and response, shared by the web app and the API |
| Database | MongoDB 8, with game and save files in GridFS |
| Auth | `scrypt` password hashes and JWT sign-in |
| AI | Gemini reads the game screen of a manual save and labels it |
| Infrastructure | Docker, Kubernetes, CronJobs, GitHub Actions |

## Run it locally

You need Node 22 or newer, pnpm 10, and Docker Desktop with Kubernetes turned
on (or kind) and kubectl.

```bash
cp .env.example .env                 # PowerShell: Copy-Item .env.example .env
docker compose up -d mongo           # local MongoDB
pnpm install
pnpm --dir web emulator:fetch        # the pinned EmulatorJS build

pnpm --dir api dev                   # API on http://localhost:5080, Swagger at /swagger
pnpm --dir web dev                   # web app on http://localhost:5173
```

Load games with `pnpm --dir api jobs import-games <folder> --apply`. The game
files and the `games.json` that describes them stay outside the repo; the
format is in [docs/games.md](docs/games.md).

On Kubernetes, `kubectl apply -R -f infra/k8s/` brings up the whole stack in
the `arcade` namespace, and the web app is on the web Service's NodePort
(http://localhost:30081 on Docker Desktop).

The full command list, the repo layout and the working rules are in
[CLAUDE.md](CLAUDE.md).

## Team

| Player | Workstream |
| --- | --- |
| Kenyang Lual | Frontend and integration: React pages, the player page with EmulatorJS, sign-in, the demo |
| Soham Deshmukh | Backend API: Express, MongoDB and GridFS, accounts and JWT, sessions and saves |
| Khoi Ho | Infrastructure: Docker, Kubernetes, the CronJobs, CI and fault tests |

## Docs

- [docs/spec.md](docs/spec.md): what we're building and the milestones
- [docs/plans/](docs/plans/): one plan per large piece of work
- [docs/games.md](docs/games.md): every game and its license
- [CLAUDE.md](CLAUDE.md): working rules, commands and layout
