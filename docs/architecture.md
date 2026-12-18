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

- Presentation tier decision: Use React 19 with Vite, React Router, Bootstrap, and a shared API client. It will display users, teams, activities, leaderboards, and workout suggestions and will communicate through relative `/api` requests without directly accessing MongoDB.
- Logic tier decision: Use Express and TypeScript for REST endpoints on port `8000`. Routes and services will validate input, implement application behavior, return deliberate 4xx responses for invalid requests, and communicate with MongoDB through Mongoose.
- Data tier decision: Use MongoDB on port `27017` with Mongoose models for User, Team, Activity, and Workout. The models will enforce required fields and relationships, and seed data will remain idempotent.
- Activity tracking approach: Implement `GET` and `POST /api/activities`. POST requests will validate `userId`, `teamId`, `type`, and `minutes`, then create an activity with valid Mongoose references, computed points, and `occurredAt`; invalid input will return `400` rather than a cast error.
- Team management approach: Implement `GET` and `POST /api/teams`. POST requests will require a team name and preserve the submitted name and mascot, with team members stored as Mongoose references; invalid team input will return `400`.
- Leaderboard approach: Implement `GET /api/leaderboard` by summing each team's activity points, sorting highest first, and assigning 1-based ranks with `teamName`, `totalPoints`, and `rank`.
- Workout suggestions approach: Implement `GET /api/workouts/suggestions/:userEmail` by matching the seeded user email, examining recent activity patterns and goals, and returning suggestions with title, focus, duration, difficulty, and a meaningful reason; unknown users will receive a deliberate 4xx response.

## Test plan

- Data-tier command: npm run test:data --prefix octofit-tracker/backend
- Baseline: 4 failed, 1 passed.
- The four failures mean the User, Team, Activity, and Workout Mongoose models do not yet satisfy their required-field and relationship contracts.
- The passing data test means the seed behavior is representative and can be applied idempotently.
- API command: npm run test:api --prefix octofit-tracker/backend
- Baseline: 4 failed.
- The failures mean invalid activity and team requests are not yet returning the required `400` responses, the leaderboard is not yet calculating and ranking team totals, and workout suggestions lack the required meaningful reason.
- Frontend command: npm test --prefix octofit-tracker/frontend
- Baseline: 15 failed.
- The failures mean the frontend does not yet replace the "Implementation pending" placeholders with working pages, API data, meaningful empty states, and accessible `role="alert"` error handling.
- Backend build command: npm run build --prefix octofit-tracker/backend
- Baseline: passed.
- The backend TypeScript build completed successfully with no compilation errors.
- Frontend build command: npm run build --prefix octofit-tracker/frontend
- Baseline: passed.
- The frontend TypeScript check and Vite production build completed successfully.
- Overall baseline: 23 failed, 1 passed. Both builds passed, so the baseline is primarily incomplete implementation rather than a compilation failure.
- Implementation order:
  1. Fix MongoDB models and required-field validation.
  2. Implement activity tracking API functionality.
  3. Implement team creation and membership functionality.
  4. Implement leaderboard calculations and rankings.
  5. Implement workout suggestions with meaningful reasons.
  6. Implement React pages, API integration, empty states, and accessible error messages.
  7. Run all test and build commands again to compare against this baseline.
