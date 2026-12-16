# VanMusic Cloud Edition

This is a Cloudflare Workers adaptation scaffold based on the supplied Flask VanMusic project. It moves the application backend to a JavaScript Cloudflare Worker, relational data to D1, and media objects to R2. The original Flask/Jinja templates and SQLite database are not run directly by Workers.

## Included features
- Admin bootstrap protected by a one-time secret header
- Login, listener activation using access codes, and logout
- D1 schema for users, albums, songs, access codes, and playlists
- R2 upload for tracks and album covers
- Authenticated track listing and audio delivery
- Admin album/track upload, code generation/revocation, and user listing/toggle endpoint
- Responsive browser UI; the same website can be opened from Android and Windows browsers

## Important limitations in this first cloud build
- This is a cloud port of the core music-library and access-code workflows, not a byte-for-byte conversion of Flask. The original Jinja pages, full playlist UI, offline/PWA service worker, and some original admin actions are not yet ported.
- The current audio endpoint streams the R2 object response but does not implement HTTP byte-range seeking. Add range handling before production use with large audio files.
- The original project stores encrypted Fernet media locally. This cloud build stores media as private R2 objects and relies on authenticated Worker delivery. The original `server.key`, SQLite DB, `.venv`, and encrypted tracks are deliberately not included. Existing media needs a controlled export/decrypt-and-upload migration.
- Configure a strong SESSION_SECRET and BOOTSTRAP_SECRET as Worker secrets. Never commit secrets to Git.
- Review music licensing/permissions before uploading or distributing tracks.

## Deploy from Windows (after uploading this folder to the `vanmusic` Git repository)
1. Install Node.js LTS and Git.
2. In this folder run `npm install`.
3. Run `npx wrangler login` and approve Cloudflare access.
4. Create the D1 database: `npx wrangler d1 create vanmusic-db`. Copy the returned database ID into `wrangler.toml` in place of `REPLACE_WITH_D1_DATABASE_ID`.
5. Create the R2 bucket: `npx wrangler r2 bucket create vanmusic-media`.
6. Apply the database schema: `npx wrangler d1 migrations apply vanmusic-db --remote`.
7. Set secrets: `npx wrangler secret put SESSION_SECRET` (use a long random value) and `npx wrangler secret put BOOTSTRAP_SECRET` (another long random value).
8. Deploy: `npm run deploy`.
9. Open the deployed `*.workers.dev` address. Create the first admin using the one-time setup endpoint as described below.

## Create the first admin
Use PowerShell, replacing the deployed URL, bootstrap secret, username, and password:

```powershell
$headers = @{ "x-bootstrap-secret" = "YOUR_BOOTSTRAP_SECRET" }
$body = @{ username = "youradmin"; password = "USE-A-LONG-UNIQUE-PASSWORD" } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "https://YOUR-WORKER.workers.dev/api/setup-admin" -Headers $headers -ContentType "application/json" -Body $body
```

After the first admin is created, the setup endpoint refuses further admin creation. Keep the bootstrap secret private; rotate/remove it after setup if you no longer need it.

## Local development
`npm install` then `npx wrangler dev`. Local D1/R2 bindings are emulated by Wrangler.

## Repository upload
Upload the contents of this folder (not the parent folder) to the `vanmusic` repository. Do not upload the original `.venv`, `data/server.key`, local database, or `.enc` media files.
