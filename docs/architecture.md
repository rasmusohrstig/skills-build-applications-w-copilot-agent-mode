# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

Record your plan here before editing code.

- Presentation tier decision:
- Presentation tier decision: Keep route components responsible for rendering each capability and use `octofit-tracker/frontend/src/api/client.ts` for every API URL and fetch. Add accessible loading, empty, success, and error states for all four routes, using relative `/api` paths.
- Logic tier decision: Keep Express routes thin and put validation, model lookups, aggregation, and recommendation behavior in `octofit-tracker/backend/src/services/octofitService.ts`. Invalid input will return deliberate 4xx responses.
- Data tier decision: Define required fields and references in Mongoose schemas under `octofit-tracker/backend/src/models`, and preserve user data when seeding through stable upserts plus explicit team-membership reconciliation.
- Activity tracking approach: Validate `userId`, `teamId`, `type`, and `minutes` before model creation; confirm both IDs are well formed and reference existing records; compute positive `points` and set `occurredAt` in the service.
- Team management approach: Require a non-empty `name` and `mascot`, default `members` to an empty array, expose referenced member IDs in team responses, and return `400` for a missing name.
- Leaderboard approach: Aggregate activity `points` by team, sum totals, sort descending, then assign a 1-based rank to each team entry.
- Workout suggestions approach: Look up the user by the requested email, match its fitness goal or recent activity type to a workout focus, and return a matching workout with a plain-language reason. Return a 4xx response when no user exists.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - **Current result:** 4 of 5 tests fail. The passing seed test is intact; failures show that required fields are missing from the User, Team, Activity, and Workout Mongoose schemas.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - **Current result:** 4 of 4 tests fail. They expose the unimplemented activity/team service behavior, empty leaderboard, and first-workout-only suggestion behavior.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - **Current result:** 15 of 15 tests fail. The placeholder card does not load, render, or report API data and does not yet implement the required accessible loading, empty, and error states.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - **Run after implementation.** A passing build verifies the Express routes, services, and Mongoose types compile.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - **Run after implementation.** A passing build verifies the React routes, API client usage, and presentation components compile and bundle.
