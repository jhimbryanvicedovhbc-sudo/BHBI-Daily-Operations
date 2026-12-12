# BHBI Construction Daily Reporting System

A lightweight, responsive construction site reporting application for **Bright Hermosa Builders Inc.** It is designed to create one consolidated Daily Construction Report for each project and reporting date.

## Features

- **Dashboard** — quick view of registered projects and daily reporting activity.
- **Project register** — maintain project details used by daily reports.
- **Daily Construction Reports** — record reporting date, weather, site condition, manpower, equipment utilization, work accomplishments, delays, safety observations, instructions, remarks, next-day work plan, preparer/reviewer, and site photos.
- **Resource register** — optional reusable worker, operator, and equipment information.
- **Report history** — search and filter saved reports, view report details, edit records, and export formal PDF reports.
- **Formal PDF output** — choose between a standard A4 report and a phone-friendly narrow portrait report. The phone version uses larger text, stacked information cards, clear project details, readable section headings, site photos, signature lines, and page numbering.
- **Local data storage** — uses the browser's IndexedDB database.
- **JSON backup and restore** — export a backup and restore it in the same or another supported browser.
- **Responsive layout** — usable on desktop, tablet, and mobile screens.

## Run locally

No build process or package installation is required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser, or run a local static server from the repository directory.
3. Add your projects, then create daily reports.

For the most reliable browser storage behavior, use the hosted GitHub Pages URL or a local web server rather than repeatedly opening the file through different file paths.

## Publish with GitHub Pages

1. Create a new GitHub repository. For an organization/company repository, use a suitable name such as `bhbi-construction-reporting`.
2. Upload **all files and folders in this repository** to the repository's root. `index.html` must remain at the root.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. Wait for the Pages deployment to finish. Open the published URL shown in the Pages settings.

Every time you update `index.html` or other repository files and push/commit the changes to the selected branch, GitHub Pages republishes the site.

## Important: how data is stored

GitHub Pages only hosts the application files. **It is not the application's database.** Projects, reports, resources, and locally stored photos are saved in IndexedDB in the browser profile that is using the app.

This means:

- Data does not automatically synchronize between different users, computers, browsers, or phones.
- Clearing browser data, using private/incognito mode, or changing browser profiles can make local records unavailable.
- Anyone with access to the same browser profile may be able to open the locally stored records.
- Export JSON backups regularly and keep them in a secure location.
- Restoring a backup replaces the current app data after confirmation.

This version does **not** include user accounts, role-based access, shared cloud storage, multi-user collaboration, server-side audit logs, or an approval workflow. Do not use it as the only recordkeeping system for legally or contractually required project records without an appropriate backup and review process.

## External dependencies

The app loads the following resources from third-party CDNs:

- jsPDF 2.5.1 — PDF generation.
- jsPDF-AutoTable 3.8.4 — PDF tables.
- Google Fonts (DM Sans and Manrope) — typography.

An internet connection is required for these resources. If the PDF libraries cannot load, report entry and local saving should still be available, but PDF export will not work until the libraries load.

## Data migration

The application includes a best-effort attempt to import compatible data from the earlier local database named `BHBIConstructionOps` when that database is available in the same browser profile. The migration may not cover every variation of the older database schema. **Export a JSON backup from the previous version before switching versions.** Review imported records before relying on them.

## Suggested repository structure

```text
bhbi-construction-reporting/
├── index.html       # Main application (GitHub Pages entry point)
├── README.md        # Setup, publishing, and usage notes
├── favicon.svg      # Browser tab icon
├── .nojekyll        # Prevents GitHub Pages/Jekyll processing
└── .gitignore       # Common local/editor files to ignore
```

## Version

**Version 2.2 — GitHub Pages package (larger, phone-friendly PDF report option)**

This is a static, client-side application. There is no server component or backend API in this repository.
