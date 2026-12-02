# py Block

A mobile-friendly visual Python block editor that converts blocks into Python code.

## Deploy to Vercel

### Option 1: Deploy with GitHub
1. Create a new GitHub repository.
2. Upload `index.html`, `vercel.json`, and this `README.md` to the repository root.
3. Open https://vercel.com and sign in.
4. Select **Add New → Project** and import the GitHub repository.
5. Keep the framework preset as **Other**.
6. Leave the build command and output directory empty (or use `.` as the output directory if Vercel asks).
7. Click **Deploy**.

### Option 2: Vercel CLI
From this project folder, run:

```bash
npm install -g vercel
vercel
```

Follow the prompts. For production deployment, run:

```bash
vercel --prod
```

## Notes

- This is a static frontend; it does not require a backend, database, or build step.
- Workspace blocks and custom blocks are saved in the browser's LocalStorage on that device/browser.
- LocalStorage data does not automatically sync between devices or browsers.
- The **Code** panel generates Python source code. It does not execute Python on the Vercel server.
- Generated Python files can be copied or saved from the app.
