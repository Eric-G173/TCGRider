# TCGRider

A full-stack collection tracker for trading card games (Pokémon, One Piece, Yu-Gi-Oh). Browse sets, view every card with its rarity and image, and build per-set trackers. Runs in the browser or as an Electron desktop app, on a C# / ASP.NET Core API backed by AWS DynamoDB and SQLite.

**Live demo:** https://tcgrider.onrender.com/ (hosted on Render; if it has been idle, the first load can be slow while the server wakes up)

<!-- Keep your three demo videos here -->
https://github.com/user-attachments/assets/b6c0ce2c-c2a6-4318-ac48-99352a6b1e1e

https://github.com/user-attachments/assets/2772eb58-345a-4e0e-9df4-85d46d3b137b

https://github.com/user-attachments/assets/8553a56a-622b-45ff-bf0d-a6602ed41456

## Features

- Browse sets for Pokémon, One Piece and Yu-Gi-Oh, pulled from three external card APIs
- Open a set to see all of its cards with rarity and images
- Add, remove and reorder per-set trackers (stored per anonymous client ID, no account needed)
- Search cards, filter by rarity, filter by collected / uncollected, and open a card detail view
- One-click sync of a set's card data, rate limited so the app stays a good citizen of the third-party APIs
- Electron desktop build alongside the web version

## Architecture

```
React (web or Electron)  ──►  ASP.NET Core minimal API  ──►  AWS DynamoDB   (set catalog + Pokémon / One Piece cards)
                                      │
                                      └────────────────────►  SQLite         (trackers, sync limits, Yu-Gi-Oh cards)
                                      │
                                      └────────────────────►  TCGdex · OPTCG · YGOPRODeck APIs (read on sync)
```

**Why sync instead of querying live.** Card lists, rarities and images rarely change, so calling the card APIs on every page view would be slow and would add an external dependency to every request. A set is synced once, stored, and read locally after that, so browsing is fast and previously synced sets keep working if an upstream API is down.

**Why DynamoDB.** Render's container filesystem is ephemeral, so a SQLite file is wiped on every redeploy and restart. The set catalog and the Pokémon and One Piece cards moved to DynamoDB so they survive redeploys.

- `TCGRiderSetCatalog`: partition key `Game`, sort key `SetID`
- `TCGRiderCards`: partition key `SetID`, sort key `CardID` (a `__EMPTY__` sentinel marks a set that was checked and has zero cards, which is different from never checked)

`GET /api/cards/{setId}` reads DynamoDB first and falls back to SQLite. Pokémon and One Piece sync writes to both stores. Per-client state (trackers, sync-limit windows) and Yu-Gi-Oh cards are still in SQLite.

**Sync limits.** Every sync that would hit a live third-party API counts against a limit of 30 per client per rolling 24 hours, with at most 2 syncs in flight per client. Re-adding a set someone has already synced is a free local read and is not counted. Yu-Gi-Oh card images are downloaded and served from the API's own `/card-images` path, as YGOPRODeck's terms require.

## API

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/ping` | Health check |
| GET | `/api/sets/pokemon`, `/api/sets/onepiece`, `/api/sets/yugioh` | List sets for a game |
| GET | `/api/cards/{setId}` | Cards in a set |
| POST | `/api/sync/{setId}`, `/api/sync/onepiece/{setId}`, `/api/sync/yugioh/{setId}` | Sync a set (`clientId` query parameter) |
| GET | `/api/sync-status` | Remaining syncs for a client |
| GET / POST | `/api/trackers` | List / add a tracker |
| DELETE | `/api/trackers/{setId}` | Remove a tracker |
| PUT | `/api/trackers/reorder` | Reorder trackers |

<!-- Only keep this section once the admin routes actually check the header. -->
Admin routes (`/api/admin/seed-dynamodb-catalog`, `/api/admin/bulk-sync-cards`, `/api/admin/catalog-status`) require an `X-Admin-Key` header matching the `ADMIN_KEY` environment variable.

## Tech stack

- **Backend:** C#, .NET 10, ASP.NET Core minimal APIs, AWS SDK for DynamoDB, SQLite
- **Frontend:** React 19, Electron
- **Data sources:** TCGdex (Pokémon), OPTCG (One Piece), YGOPRODeck (Yu-Gi-Oh)
- **Testing:** xUnit, React Testing Library, Playwright
- **Delivery:** Docker, GitHub Actions, Render, Dependabot, CodeQL

## Testing and CI

- 14 xUnit tests covering the sync limiters, model serialization and set sorting
- 3 React test files for components and hooks
- Playwright end-to-end tests running in Chromium, Firefox and WebKit

GitHub Actions runs three jobs (backend tests, frontend build and tests, Playwright E2E) on pushes to `main` and `dev` and on pull requests to `main`.

## Running locally

**Prerequisites:** .NET 10 SDK, Node 22+, and an AWS account with the two DynamoDB tables above (the API reads AWS credentials at startup).

### Backend

Create `backend/.env`:

```
AWS_ACCESS_KEY_ID=your-key
AWS_SECRET_ACCESS_KEY=your-secret
AWS_REGION=us-east-1
ADMIN_KEY=choose-a-long-random-string
```

Then:

```
cd backend
dotnet run
```

The API listens on http://localhost:5000 (override with `PORT`). Seed the set catalog once:

```
curl -X POST http://localhost:5000/api/admin/seed-dynamodb-catalog -H "X-Admin-Key: <your ADMIN_KEY>"
```

### Frontend

```
cd frontend
npm install
npm start          # web app at http://localhost:3000
npm run dev        # React + Electron + backend together
```

Set `REACT_APP_API_URL` if the API is not on `http://localhost:5000`.

### Tests

```
dotnet test backend-tests
cd frontend && npm test
cd e2e && npm ci && npx playwright install && npx playwright test   # with backend and frontend running
```

## Deployment

The backend ships as a Docker image (`backend/Dockerfile`, multi-stage build) and runs on Render, which supplies `PORT`. Set the AWS variables and `ADMIN_KEY` there, and set `FRONTEND_URL` so CORS allows the deployed frontend.

## Known limitations and roadmap

- Collected-card state currently lives in React state only, so it resets on refresh. Persisting it per client (the SQLite `Collection` table is the planned home) is next.
- Visitors are identified by an anonymous ID in `localStorage`, not an account.
- Yu-Gi-Oh cards and per-client state are still in SQLite, so they reset when the Render container redeploys. Moving them to DynamoDB would finish the migration.
- The API needs AWS credentials to start; a local-only mode would make it easier to run.

## License

See [LICENSE](./LICENSE.md). TCGRider is an independent, fan-made project and is not affiliated with, endorsed by, or sponsored by Pokémon, Topps, One Piece, or any other trading card game publisher.
