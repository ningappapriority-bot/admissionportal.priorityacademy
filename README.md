# Priority Academy — Student Admission Portal

Admissions, students (SSLC / PUC / Degree / PG), fees and receipts, enquiries, documents, exams, expenses,
cash & bank, approvals, employees and Google Sheet backup — React front end + Node.js (Express) backend + MySQL.

Live: https://admissionportal.priorityacademy.in

## Deploy on Hostinger (Business web hosting → Node.js web app)
1. hPanel › Websites › Create site › **Web App** › **Import your Git repository** › this repository, branch `main`.
2. Framework **Express** (or Other) · Node **20.x** · Root directory `/` · Build `npm run build` · Entry file `server.js`.
3. hPanel › Databases › **MySQL Databases**: create a database + user.
4. Environment Variables: `DB_HOST=localhost`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` (full `u…_` names),
   `FIRST_OWNER_PASSWORD`, `FIRST_EMPLOYEE_PASSWORD` → **Deploy**. The first start creates the table, starting lists and logins.
5. Check `https://admissionportal.priorityacademy.in/api/health` → `{"ok":true,"database":"mysql"}`.
   Until the database is connected, the site shows a set-up page that says exactly what is missing (it is never a blank 403/503).

Every push to `main` redeploys automatically. Records stay in MySQL; backups and the sign-in secret stay in
`/home/<user>/domains/<domain>/portal-data` (outside the build and `public_html`).

More: `README-HOSTINGER.md` (also VPS steps) · `CHANGES.md` (every change, UI and logic unchanged).

## Layout
```
server.js       entry file (starts backend/server.js)
package.json    one package for everything: npm install · npm run build · npm start
frontend/       React + Vite app (npm run build → frontend/dist, ready-built copy included)
backend/        Express API: sign-in, rules, records, backups, Google Sheets proxy
connectivity/   config (env), database (MySQL schema, setup), google-sheets, api-client, deploy (VPS)
```
Never commit `.env`, a Google service-account key, database dumps or backups (`.gitignore` blocks them).
