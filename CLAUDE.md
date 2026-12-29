# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

Public MERN travel journal: a React client in `client/` and an Express and MongoDB API in `server/`. Only a static demo is live, at `https://sagargupta.online/tour-vibes/`: the client with an in-browser mock of the API. The API is not hosted anywhere.

## Run and check

```
npm run install:all
npm run dev                          # API on 8000, client on 3000
npm run format:check                 # CI checks formatting
npm --prefix client run lint
npm --prefix client run build
npm --prefix server test             # in-memory MongoDB, no .env needed
npm --prefix client run dev:demo     # the demo at localhost:3000/tour-vibes/, no server needed
npm --prefix client run build:demo   # the GitHub Pages build
docker compose up --build            # MongoDB, API and built client
```

`server/.env` needs `MONGODB_URI` and `JWT_SECRET`; the server exits without `JWT_SECRET`. Seeding with `npm --prefix server run seed` writes to whatever `MONGODB_URI` points at, and replaces only the demo accounts from `server/seed/data.json`. With `DEMO_PASSWORD` unset the seed picks a random one and does not log it.

## Not visible in the code

- A push to `main` that touches `client/**`, `server/seed/**` or `pages.yml` deploys the demo to GitHub Pages.
- CI also runs a Docker compose smoke test: seed, the demo login and a password login.
- The `.claude/launch.json` entry `demo-preview` serves the last demo build, so run `build:demo` first.

## Gotchas

- The demo's mock API (`client/src/lib/demo/`) mirrors the server's routes, shapes and status codes. A change to an API route or response changes the mock too, or the live demo drifts.
- Components reach the API only through `api` and `imageUrl()` in `lib/api.js`, which is what lets the demo build swap the server out.
- A page animating out already sees the next location. Render-time redirects check `useIsPresent()`, and sign-out wraps `logout()` and `navigate('/')` in one `startTransition`.
- localStorage keys carry the `tour-vibes:` prefix, because the Pages origin is shared with other apps.
- Server tests run with `--test-concurrency=1` because the files share `server/images/`.

## Rules here

- Source files stay under 250 lines; split a file that gets close.
- Function components with hooks, `async`/`await` rather than `.then` chains, 3-space indentation.
- Animation values come from `client/src/lib/motion.js`.
- One blue accent and flat bordered cards in both themes: no glassmorphism, gradient text or glow.