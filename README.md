# Astron Admin — frontend (admin panel)

The Astron admin panel as its own app on its own URL: **http://localhost:5174**.
Same look as the Astron website (same stylesheets, theme, logo, sign-in screen and dashboard cards).
It talks only to `code/admin-backend` (Vite proxies `/api` → `http://127.0.0.1:4100`).

```powershell
cd code/admin-frontend
npm install
npm run dev
```

Sections: Overview · Job management · Applications (with **Hire as employee** for shortlisted
candidates) · **Employees** · Messages · Activities · Site content · People · Subscribers ·
**Audit log** (every action on the site and panel) · **My account** (change password).

Production: `npm run build`, serve `dist/` on its own domain (e.g. `admin.yourdomain.com`), and
reverse-proxy `/api` to the admin backend — or set `VITE_API_BASE_URL`. Set `VITE_WEBSITE_URL`
for the "View website" button. The public site's `/admin` redirects to `VITE_ADMIN_URL`.
