## Triggers

- PR into main: run all checks (lint, tests, build), no deploy
- Push to main: run all checks again, then deploy
- Feature branch push without PR: don't run, the PR will check it (avoids duplicate runs)

## Jobs

- quality: ESLint + Prettier + type check, for frontend and backend
- test-frontend: Jest tests for the React app
- test-backend: Jest tests for the API, needs a PostgreSQL database
- build: compile TypeScript, save the dist folder as an artifact
- deploy: put the new version online (simulated)

## Parallel vs sequential

- Parallel: quality, test-frontend, test-backend and build, because none needs another's result
- Sequential: deploy waits for all of them, so untested code is never deployed

## Deployment

- Same workflow? Why: yes, so "needs" guarantees only code tested in this run is deployed
- Approval needed? Why: yes for production, because the booking site handles customer data and payments
