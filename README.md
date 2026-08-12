# Expense Tracker Deployment

1. Upload the contents of this folder to Vercel, Netlify, or GitHub Pages.
2. The entry file is `index.html`.
3. No build command is required.
4. To stop the website from asking for an API key, open `index.html` and set `BUILT_API_KEY` to your Expense Tracker API key before deploying.
5. If `BUILT_API_KEY` is left empty, the website asks for an API key and stores it in the browser on that device.
6. The website connects to:
   https://cxvinqqtpnwuvxlzqekm.supabase.co/functions/v1/expenses-api

Note: a key built into `index.html` can be viewed by anyone who can access the deployed website. Use this only for a private site or a restricted key.

For Vercel:
- Create a new project.
- Upload/import this folder.
- Framework Preset: Other
- Build Command: leave empty
- Output Directory: leave empty
- Deploy.
