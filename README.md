# Workstream Planner

A single-file HTML workstream/capacity planner. `index.html` is the deployed app — it starts blank and can optionally load its data live from a Google Sheet (read-only) once Google sign-in is configured.

## One-time setup

### 1. GitHub Pages

This repo is served at `https://itsmattshull.github.io/workstream-planner/` once Pages is enabled (Settings > Pages > Deploy from branch > `main` / `/root`).

### 2. Google Cloud OAuth (required for the "Use Google Sheet" feature)

1. In [Google Cloud Console](https://console.cloud.google.com/), pick or create a project.
2. **APIs & Services > Library** — enable the **Google Sheets API**.
3. **APIs & Services > OAuth consent screen** — set User type to **Internal** (available if this project belongs to a Google Workspace org) so no verification/review is needed. Fill in the required app name/support email fields.
4. **APIs & Services > Credentials > Create Credentials > OAuth client ID**:
   - Application type: **Web application**
   - Authorized JavaScript origins: `https://itsmattshull.github.io`
   - Save, then copy the generated Client ID (ends in `.apps.googleusercontent.com`).
5. In the app's **Admin** tab, paste that Client ID into the "Google Client ID" field under the Google Sheet card.

The Client ID is never stored in `index.html` or the repo — it's kept only in each visitor's own browser `localStorage`, entered once via the Admin tab. That means anyone can deploy this same file and use their own Google Cloud OAuth client without touching the code, and different people can each connect their own Sheet.

### 3. Filling in a plan via Google Sheets

Use `workstream-planner-template.xlsx` as a starting point:

1. Fill out its tabs (see the "Start Here" tab for the full walkthrough).
2. In Google Sheets: **File > Import > Upload**, select the file, choose "Insert new sheet(s)".
3. Delete the "Start Here" tab from the resulting Sheet (the app doesn't read it) and share the Sheet with anyone who needs access.
4. Copy the Sheet ID from its URL (`docs.google.com/spreadsheets/d/THIS-PART/edit`).
5. In the app's **Admin** tab, enter your Client ID (step 2 above), paste the Sheet ID under "Google Sheet", click **Sign in with Google**, then **Use Google Sheet**.

In the Years tab, put TRUE in the **Default Year** column on the year the planner should open to on page load. In the app's Admin tab (Years and capacity), the same setting is the "default on load" radio button.

Google Sheet mode is read-only: edits made in the app are never written back to the Sheet.
