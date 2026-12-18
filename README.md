# Astron Admin — backend (admin API)

Express 5 + PostgreSQL API that serves **only** the admin panel (`code/admin-frontend`).
It runs on its own port (**4100**) and shares the **same database** as the public website API
(`astron-portal-backend`, port 4000). The public API no longer exposes any `/api/admin/*` route.

## Run (Windows PowerShell)

1. Start the database + public API first (it owns the database):
   `cd astron-portal-backend; npm run start-all`
2. In a new terminal:

```powershell
cd code/admin-backend
npm install
copy .env.example .env     # then paste DATABASE_URL from astron-portal-backend\.env
npm run db:migrate         # creates the employees table (safe to re-run)
npm run dev                # http://127.0.0.1:4100/api
```

## Admin credentials

There is no public sign-up and no public password reset — credentials are managed only from this
folder, by someone with server access. The password is asked for interactively (hidden).

```powershell
npm run admin:create -- you@company.com "First Last"   # create or promote an admin
npm run admin:password -- you@company.com              # set a new password
npm run admin:list                                      # list admin accounts
```

Password rule: 8+ characters with an uppercase letter, a number and a special character.
Signed-in admins can also change their own password under **My account** in the panel.

> The development seed creates a demo admin `admin@gmail.com`. Before going live, create your real
> admin, then suspend or delete the demo account under **People**.

## Endpoints

- `POST /api/admin/auth/signin`, `POST /signout`, `GET /me`, `POST /change-password`
- `/api/admin/{applications, employees, jobs, messages, activities, activity-categories, settings, subscribers, users, log}`
- `GET /api/{jobs, activities, activity-categories, settings}` (admin session required here; include drafts)

Everything except sign-in/sign-out/me requires an admin session (401 otherwise).
