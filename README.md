# Small Business Manager

A single-file web app for managing customers, sales and expenses, with monthly profit reports and an interactive dashboard. No build step, no dependencies, no server.

## Features

- **Customers**: add, edit, delete, search; total spent per customer
- **Sales** and **Expenses**: record, search, delete; expenses grouped by category
- **Dashboard**: pick a month to see revenue, expenses, profit, top customers and a 6-month chart (click a bar group to jump to that month)
- **Reports**: profit and margin by month, with CSV download
- **Backup**: export and import all data as JSON
- Light and dark mode follow your system setting

## Run it

Open `index.html` in any browser. Data is saved in your browser's localStorage, so use **Export backup** regularly.

## Deploy with GitHub Pages

Repository **Settings → Pages → Deploy from a branch → `main` / root**. Your app will be live at `https://<your-username>.github.io/<repo-name>/`.

## Ideas for next steps

- Move storage to a backend (Supabase, Firebase or a small Node and SQLite API) for multi-device use
- Add invoices, tax rates, or recurring expenses
- Split `index.html` into `style.css` and `app.js` as the project grows
