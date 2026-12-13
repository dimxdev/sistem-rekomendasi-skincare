**English** | [Bahasa Indonesia](README.id.md)

# Skincare Recommendation System

A web application that recommends skincare products based on the user's skin type and skin concerns. Visitors can browse and search products, filter them by country, product type, skin type, and skin concern, open a product page, save favorites, and follow a link to the online store that sells the product. Administrators manage products, reference data, and user accounts from a separate admin panel.

It was built as a university course project and consists of a React frontend, an Express REST API, and a PostgreSQL database accessed through Prisma. The whole stack can be started with one Docker Compose command.

## Screenshots

<p align="center">
  <img src="docs/screenshots/skincare-recommendation-1.webp" width="100%" alt="Skincare Recommendation System" />
</p>
<p align="center">
  <img src="docs/screenshots/skincare-recommendation-2.webp" width="49%" alt="Skincare Recommendation System" />
  <img src="docs/screenshots/skincare-recommendation-3.webp" width="49%" alt="Skincare Recommendation System" />
</p>

## Features

User side:

- Registration, login, and profile management with JWT authentication. Banned accounts cannot log in.
- Product list with search and filters for country, product type, skin type, and skin concern.
- Recommendation page: the user picks skin types, concerns, countries, and product types, and the API returns products with a match score and the list of matched attributes.
- Product detail page, a favorites list (add and remove), and a link to the online store.

Admin side:

- Separate admin login and a dashboard with summary figures (charts use Chart.js).
- Create, edit, activate or deactivate, and delete products, including product image upload.
- Manage reference data: countries, product types, skin types, and skin concerns.
- View, edit, ban, and delete user accounts.

## Tech stack

- Frontend: React 19, React Router, Axios, Tailwind CSS 4, Framer Motion, Chart.js, Vite
- Backend: Node.js, Express 5, Prisma ORM 6, JSON Web Token, bcrypt, Multer (image upload), CORS
- Database: PostgreSQL 16
- Deployment: Docker Compose (database, backend, and frontend served by Nginx)

## How it works

The backend is split into routes, controllers, services, and repositories under `backend/src/modules`. Passwords are stored as bcrypt hashes, and protected routes use an auth middleware (users) or an admin middleware (admins).

The recommendation score is calculated in `recommendation.service.js`. A product earns points for every selected attribute it matches: 10 for each skin concern, 5 for each skin type, 3 for the product type, and 2 for the country. Products with a score of zero are dropped, and the rest are sorted by score, then by newest first.

The database has tables for admins, users, countries, product types, skin types, skin concerns, products, favorites, and two join tables linking products to skin types and concerns.

## Project structure

```
backend/
  prisma/       schema, migrations, seed.js
  src/
    middleware/ auth, admin, and upload middleware
    modules/    routes, controllers, services, repositories
    utils/      JWT helper
frontend/
  src/
    api/        Axios calls per resource
    components/ Navbar, Footer, AdminSidebar
    pages/      user pages and pages/admin
docker-compose.yml
.env.example
docs/screenshots/
```

## Getting started

### With Docker (recommended)

Prerequisite: Docker Desktop. Node.js and PostgreSQL do not need to be installed.

1. Copy the environment file in the project root:

   ```bash
   cp .env.example .env
   ```

   Variables: `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `JWT_SECRET`, `SEED`, `VITE_API_URL`. Change `JWT_SECRET` and the database password for anything other than local use.

2. On the first run, set `SEED=true` in `.env` so the initial data is created (an admin account, sample users, products, and reference data; see `backend/prisma/seed.js` for the account details).

3. Build and start everything:

   ```bash
   docker compose up --build
   ```

   The backend applies the Prisma migrations automatically on start.

4. Open the frontend at http://localhost:5173 (the API is at http://localhost:3000). The admin login page is `/admin/login`.

5. After the first run, set `SEED=false` again. Useful commands:

   ```bash
   docker compose up -d      # start in the background
   docker compose down       # stop, database data is kept
   docker compose logs -f    # follow logs
   ```

   Use `docker compose down -v` only to wipe the database. It is also needed after changing the `POSTGRES_*` values, because they are applied only when the database volume is first created.

### Without Docker

Prerequisites: Node.js and a running PostgreSQL server.

Backend:

```bash
cd backend
npm install
cp .env.example .env     # set DATABASE_URL, JWT_SECRET, PORT
npx prisma generate
npx prisma migrate dev
npx prisma db seed
npm run dev              # http://localhost:3000
```

Frontend:

```bash
cd frontend
npm install
cp .env.example .env     # set VITE_API_URL=http://localhost:3000
npm run dev              # http://localhost:5173
```

## Context

University course project. No automated tests are included.
