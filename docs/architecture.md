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

Presentation tier decision: Use React for the presentation tier. It will display users, teams, activities, leaderboards, and workout suggestions. It will communicate with the backend through API requests and will not directly access MongoDB.
Logic tier decision: Use Express and Node.js for the logic tier. It will expose REST API endpoints, validate incoming requests, handle application logic, and communicate with MongoDB.
Data tier decision: Use MongoDB with Mongoose models for storing application data. User, Team, Activity, and Workout models will enforce required fields and data relationships.
Activity tracking approach: Implement activity tracking through API endpoints that allow users to create and retrieve activities. Activities will connect users, teams, activity types, minutes, points, and dates. Invalid activity data will be rejected with an appropriate HTTP 400 response.
Team management approach: Implement team creation and member management through backend API endpoints. Teams will have a required name, mascot, and members array. Invalid team creation requests will return HTTP 400.
Leaderboard approach: Generate leaderboard entries using activity points associated with teams. Calculate each team's total points and return teams in descending order, including their rank, team name, and total points.
Workout suggestions approach: Provide workout suggestions based on each user's activity patterns. Suggestions will include a title, focus, duration, difficulty, and a meaningful reason explaining why the workout is recommended.

## Test plan

Record the commands you run and what each failure means.

Data-tier command: npm run test:data --prefix octofit-tracker/backend
Baseline: 4 failed, 1 passed.
User model does not enforce required name, email, and fitnessGoal fields.
Team model does not enforce required name and mascot fields.
Activity model does not enforce required fields and relationships.
Workout model does not enforce focus, minutes, and difficulty.
Seed data test passed, confirming representative data can be seeded idempotently.
API command: npm run test:api --prefix octofit-tracker/backend
Baseline: 4 failed.
Activity API returns HTTP 501 instead of HTTP 400 for invalid input.
Team API returns HTTP 501 instead of HTTP 400 for invalid input.
Leaderboard API returns an empty array instead of correctly ranked teams.
Workout suggestions are missing the expected meaningful reason.
Frontend command: npm test --prefix octofit-tracker/frontend
Baseline: 15 failed.
The frontend pages currently display "Implementation pending" instead of actual application content.
Activities, teams, leaderboard, and workout suggestions need meaningful empty states when no records are available.
API failures must be displayed through accessible error messages using role="alert".
Frontend components need to handle API responses and errors correctly.
Backend build command: npm run build --prefix octofit-tracker/backend
Baseline: PASSED.
TypeScript compilation completed successfully with no errors.
Frontend build command: npm run build --prefix octofit-tracker/frontend
Baseline: PASSED.
TypeScript compilation and Vite production build completed successfully.
Overall baseline: 23 failing tests and 1 passing test across the three test suites. Both backend and frontend builds passed. These results will be compared against the final test results after implementation.
Implementation order:
Fix MongoDB models and required field validation.
Implement activity tracking API functionality.
Implement team creation and membership functionality.
Implement leaderboard calculations and rankings.
Implement workout suggestions with meaningful reasons.
Implement React pages, API integration, empty states, and accessible error messages.
Run all tests and both build commands again to verify the implementation.
