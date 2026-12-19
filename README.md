# Lovosis Workspace — HTML5 + Google Sheets

An original, responsive work-management dashboard for Lovosis Technology LLC. This is a deployable starter application, not a Monday.com copy. No React, framework, build dependency or external JavaScript library is required.

## 1. Use the standalone demo immediately
Open `public/index.html` in Chrome or Edge. Demo records are stored in that browser's localStorage, not Google Sheets. Sample tasks are illustrative, not actual company task data. The demo includes table, calendar and Kanban views, projects, search/filters/sort, task creation/editing/archiving, dashboard totals, dark mode and genuine .xlsx export. Edit status in the task dialog. Browser storage is not shared across computers and may be cleared. Back up with Excel exports.

## 2. Create your private Google Sheet
1. Create a Google spreadsheet named Lovosis Workspace. Rename the first tab exactly `Tasks`.
2. Paste the following tab-separated header into A1, in this exact order. Alternatively import `google-sheet-template.csv`.
   `id	title	project	brand	model	link	assignee	date	status	priority	type	attachment	notes	updatedAt	archived`
3. Format dates and all task columns as **plain text** before typing directly in the sheet. Dates in the app use YYYY-MM-DD. Do not change the first row, IDs or column order.
4. Create/select a project in https://console.cloud.google.com/ and enable the Google Sheets API.
5. Under IAM & Admin > Service Accounts create a service account; generate a JSON key if your organization's policy permits it. No broad IAM role is needed just to read/write this shared spreadsheet.
6. Share ONLY the target sheet with the `client_email` in the JSON key as Editor, not publicly or by link. Save the spreadsheet ID from its URL (between /d/ and /edit).
7. Keep the downloaded key private. Never upload it into GitHub or place it in the public folder.

## 3. Create Google login
1. In the same Google Cloud project, configure the OAuth consent screen / Google Auth Platform. Internal is appropriate if your Workspace organization supports it for all staff; otherwise configure External and add test users, then complete any required production verification before company rollout.
2. Create an OAuth Client ID of type Web application.
3. Add the real production redirect URI:
   `https://YOUR-CLOUDFLARE-PROJECT.pages.dev/api/callback`
4. Keep the OAuth client secret private. The server exchanges the authorization code with PKCE, checks verified email and a server-side role allowlist, then issues an expiring signed cookie.

## 4. Deploy on Cloudflare Pages (not the Vercel personal free plan)
1. Create a private GitHub repository and upload the **contents of this project folder**: public/, functions/, .gitignore and README.md. The Git repository root must contain both public and functions.
2. In Cloudflare Workers & Pages create a Pages project by importing the repository. Choose production branch main, framework preset None, build command `exit 0`, build output directory `public`. Root directory is the repository root.
3. Set these production variables/secrets under project Settings > Variables and Secrets. Use Encrypt for credentials and the user allowlist. Use your actual values, not the illustrative values below.

| Name | Value |
|---|---|
| APP_ORIGIN | https://YOUR-CLOUDFLARE-PROJECT.pages.dev (no ending slash) |
| GOOGLE_SHEET_ID | Spreadsheet ID |
| GOOGLE_SERVICE_ACCOUNT_JSON | Entire service account JSON key contents (encrypted) |
| GOOGLE_CLIENT_ID | OAuth web application client ID |
| GOOGLE_CLIENT_SECRET | OAuth client secret (encrypted) |
| SESSION_SECRET | At least 32 random characters; generate a cryptographically random value, e.g. `openssl rand -hex 32` (encrypted) |
| ALLOWED_USERS_JSON | JSON mapping lowercase verified email addresses to roles, e.g. `{"admin@example.com":"admin","editor@example.com":"editor","reader@example.com":"viewer"}` (encrypted) |

4. Save and redeploy. Configure Google OAuth redirect URI using the actual Pages address.
5. Open the production site and sign in. A non-allowlisted email must be refused. Create a sample task and check the spreadsheet. Update it, reload the page and confirm the change. Test editor/viewer accounts and unauthorized requests before use. The live dashboard starts empty until tasks are added. The demo remains separate.
6. Keep preview environments unconfigured or give them separate test credentials/data. Never attach the production credentials to public demo builds.
7. Do not use Vercel Hobby for company operations; Cloudflare has free usage limits, and Google account/Workspace policies may impose separate requirements.

## 5. How roles work
- Admin: read create edit and archive.
- Editor: read create edit (not archive).
- Viewer: read only (can export displayed data).

All roles can see all records; project-level permissions are not included. Modify the ALLOWED_USERS_JSON secret to change roles/revoke access. Sessions expire after eight hours and are checked against the current allowlist on every API request. Log out on shared computers. Use Google MFA.

## 6. Data layout and limits
The spreadsheet is a single sheet, with one row per task and a stable unique ID. Edits use the ID to locate a row, and archiving sets the archived field instead of deleting rows. All writes from the API use RAW input to avoid executing formula-like text. App export uses inline text cells.
- Google Sheets data is refreshed on sign-in and with the refresh button, and after successful saves. It is not a real-time collaboration database.
- A timestamp check can catch an earlier save but cannot guarantee atomic simultaneous edits. Do not physically sort, insert or delete rows or edit IDs while team members are saving. Use filter views; prefer app-first editing. Direct spreadsheet edits are not protected by the app's timestamp check unless updatedAt is also changed. Keep the Sheets editor list small.
- Review Google API and Cloudflare request/CPU limits before production use. RSA signing and token caching are implemented, but actual runtime limits and traffic must be verified on the chosen plan.
- No attachment upload: save private files to Google Drive and store their restricted share URLs. Access to the file itself is controlled by Drive.
- No live push, notifications, password reset, granular project permissions or audit history. Back up the sheet regularly and review with company IT; use a transactional database such as Postgres for larger-scale multi-user use.
- A full live deployment requires your Google and Cloudflare accounts and was not performed with this source delivery.

## Files
- public/index.html: self-contained HTML5, CSS3 and JS.
- public/_headers: browser security headers.
- functions/api/[[route]].js: Pages API for OAuth, signed sessions, permissions, Google Sheets CRUD.
- google-sheet-template.csv: header template.

Official setup references:
- https://developers.cloudflare.com/pages/framework-guides/deploy-anything/
- https://developers.cloudflare.com/pages/functions/bindings/
- https://developers.google.com/identity/protocols/oauth2/web-server
- https://developers.google.com/identity/protocols/oauth2/service-account
- https://developers.google.com/workspace/sheets/api/limits
