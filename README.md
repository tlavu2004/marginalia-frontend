# Marginalia Frontend

Marginalia is a book discovery and review project. This repository contains the React web app. The API and database setup live in [marginalia-backend](https://github.com/tlavu2004/marginalia-backend).

## Project status

The app has a welcome page, registration and login forms, and a dashboard route. The current milestone is to verify registration and login against the backend. Book browsing and reviews are planned.

The frontend uses React 19, TypeScript, Vite 6, Tailwind CSS 4, and React Router. Auth pages live in `src/features/auth`, route definitions in `src/router`, and shared code in `src/shared`.

## Local setup

Use Node.js 22 LTS and npm. Install dependencies from the lockfile and copy the example environment file.

```powershell
git clone https://github.com/tlavu2004/marginalia-frontend.git
Set-Location marginalia-frontend
npm ci
Copy-Item .env.example .env
```

Set these values in `.env` to match the API. The example file uses port `4040`. Use `8080` when running the backend on its default port.

| Variable | Example |
| --- | --- |
| `VITE_API_HOST` | `http://localhost` |
| `VITE_API_PORT` | `8080` |
| `VITE_API_BASE_PATH` | `/api` |

Vite exposes `VITE_*` values to the browser. Keep secrets and tokens out of those variables.

```powershell
npm run dev
```

Open the URL printed by Vite, usually `http://localhost:5173`. For auth testing, start the backend and add the frontend URL to its `ALLOWED_ORIGINS`. Restart Vite after changing `.env`.

## Check registration and login

1. Open `/register` and submit a new account.
2. Open `/login` and sign in with that account. The client expects `data.accessToken` from `POST /api/auth/login`.
3. If requests fail to reach the API, check the backend URL and CORS settings. If the backend is unavailable, see its README for the current recovery status.

## Development commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run lint` | Run ESLint |
| `npm run build` | Type-check and build to `dist/` |
| `npm run preview` | Preview an existing production build locally |

## Roadmap

| Stage | Planned work |
| --- | --- |
| Authentication | Verify registration and login against the API, complete JWT session handling and logout, and guard protected routes. |
| Book catalog | Browse books, open a detail page, search by title, filter by genre or author, and paginate results. |
| Reviews and ratings | Read reviews, submit a review with a star rating, and edit or delete your own review. |
| Reading shelf | Bookmark books and update reading status. |

### Ideas under evaluation

- Review voting and reporting.
- Admin and moderator screens once the corresponding API and permissions are available.

See the [backend roadmap](https://github.com/tlavu2004/marginalia-backend#roadmap) for API milestones.

## Contributing

See the [contributing guide](CONTRIBUTING.md) for branch names, scoped commits, and PR titles.
