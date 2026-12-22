# Resilient Equity Green Tech Foundation (Africa)

Server-rendered public site and staff workspace for REGTECH, built with Hono on Cloudflare Workers. The repository starts without real programme names, team/partner records, impact data or connected Cloudflare services; the site deliberately leaves those details unpublished until staff adds confirmed information.

## Local development

Requirements: Node.js 20 or newer and an npm-supported platform.

```sh
npm install
cp .dev.vars.example .dev.vars
# Fill in the local Turnstile and Cloudflare Access values in .dev.vars.
npm run db:local
npm run dev
```

`npm run dev` starts Wrangler with the `dev` environment on `http://localhost:8787`. Set up a Cloudflare Access application for that host if you want to use `/admin` locally; there is no password or development bypass in the application. Public form submission remains disabled until a Turnstile secret and public site key are configured. Cloudflare's documented Turnstile test keys can be used locally.

## Cloudflare resources and deployment

1. Sign in to Wrangler and create the database and bucket:

   ```sh
   npx wrangler login
   npx wrangler d1 create regtech-db
   npx wrangler r2 bucket create regtech-media
   ```

2. Replace both all-zero `database_id` values in `wrangler.toml` with the D1 database ID returned by Cloudflare. The R2 bucket name in the config is `regtech-media`; create that exact bucket or update the binding name.

3. Configure the public hostname and staff identity:
   - Add a Cloudflare Turnstile widget for the website host. `TURNSTILE_SITE_KEY` is a public Worker variable; `TURNSTILE_SECRET` must be a Worker secret.
   - Create a Cloudflare Access self-hosted application covering `/admin*`. Add the intended staff identity policy in Access.
   - Set `ACCESS_TEAM_DOMAIN` to the HTTPS origin of the Access team, `ACCESS_AUD` to the application's audience tag, and `ADMIN_EMAILS` to a comma-separated allowlist of staff email addresses. Admin requests verify the Access JWT signature, issuer, audience and allowlisted email; the site does not store passwords.
   - Set `TURNSTILE_HOSTNAME` to the production hostname, `PUBLIC_BASE_URL` to the canonical site origin, and keep `ENVIRONMENT` set to `production`.

   Set private values without committing them:

   ```sh
   npx wrangler secret put TURNSTILE_SECRET
   npx wrangler secret put ACCESS_TEAM_DOMAIN
   npx wrangler secret put ACCESS_AUD
   npx wrangler secret put ADMIN_EMAILS
   npx wrangler secret put TURNSTILE_HOSTNAME
   ```

   Set `TURNSTILE_SITE_KEY` and `PUBLIC_BASE_URL` under `[vars]` in `wrangler.toml`. Local-only values belong in the ignored `.dev.vars` file.

4. Apply the migration and deploy:

   ```sh
   npm run db:remote
   npm run deploy
   ```

The Worker serves public assets from `public/`; public form and content records live in D1; image uploads go to the private R2 bucket and are served only when referenced by published content. Public forms fail closed if Turnstile configuration is missing or cannot be verified. Staff routes fail closed unless Cloudflare Access and the additional email allowlist are configured.

## What is and is not connected

- Contact, application, event and comment submissions are stored in D1 and managed in `/admin/submissions`. Staff can update status and private notes, moderate comments, delete records and export filtered CSV.
- Newsletter addresses and consent are stored in D1; staff can export or remove sign-ups at `/admin/newsletter`. This site does **not** send newsletter email or response notifications. Connect a mail provider and its unsubscribe workflow before sending campaigns.
- `/admin/content/*` provides create, edit, publish/draft and delete workflows for Tech Corner, stories, events, programmes, gallery, team, partners, services and site settings.
- Gallery uploads are limited to JPEG, PNG and WebP files (8 MiB by default). Gallery photos must have `granted` consent before publication. Uploaded media is not served publicly until a published record references it.
- The privacy page describes the data currently collected. REGTECH must confirm retention periods and review its applicable privacy obligations before launch.
- The sitemap, canonical URLs, page descriptions and robots rules are rendered by the Worker. Set `PUBLIC_BASE_URL` to the final HTTPS origin before deployment.

The homepage photo assets are illustrative Unsplash photographs under the [Unsplash License](https://unsplash.com/license), not images of REGTECH projects or people: [forest canopy image](https://images.unsplash.com/photo-1473448912268-2022ce9509d8) and [solar-array image](https://images.unsplash.com/photo-1509391366360-2e959784a276). Replace them with organisation-owned, consented photography when available.

## Checks

```sh
npm run typecheck
npm test
npm audit --omit=dev
```

The project also uses Wrangler's `--dry-run` bundle check and the Impeccable detector when validating UI changes.
# newRgtSite
# newRgtSite
