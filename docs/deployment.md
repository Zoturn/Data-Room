# Deployment runbook

Follow this in order. Each step says what to click, what to copy, and how to know it worked. Stop at the first step that does not verify — later steps depend on it.

Three services, all on free tiers:

| Service  | Hosts                     | Why                                                                        |
| -------- | ------------------------- | -------------------------------------------------------------------------- |
| Supabase | Postgres and file storage | One provider for both, with signed upload URLs built in                    |
| Render   | `apps/api`                | The NestJS server needs a long-running process, which Vercel does not give |
| Vercel   | `apps/web`                | Next.js deploys there with no configuration                                |

You will end up with two public URLs to put in the README.

---

## 1. Supabase — database

1. Sign in at <https://supabase.com/dashboard> and choose **New project**.
2. Name it `data-room`. Pick the region nearest you — every query pays that latency.
3. Set a database password and **save it somewhere safe now**. Supabase shows it once, and both connection strings below contain it.
4. Wait for provisioning (1–2 minutes).

### Copy the two connection strings

Click the green **Connect** button in the top bar, beside the project name. (Older guides say
Settings → Database — that page no longer exists.)

In the dialog, choose the **ORM** tab. It is built for Prisma and gives you both variables
already formatted. The **Direct** tab also works, but hands you one string to adapt by hand;
the **Server** and **Framework** tabs are for the Supabase client library, which this project
does not use — the API talks to Postgres through Prisma.

You need two values, and they differ by port:

| Variable       | Connection type        | Port   | Used for         |
| -------------- | ---------------------- | ------ | ---------------- |
| `DATABASE_URL` | **Transaction pooler** | `6543` | the running API  |
| `DIRECT_URL`   | **Direct connection**  | `5432` | `prisma migrate` |

Append `?pgbouncer=true` to the `DATABASE_URL` value. Prisma needs to be told it is talking to
a pooler, or it will try to use prepared statements the pooler cannot hold.

The split is not optional. The transaction pooler gives a new connection per statement, and
Prisma migrations need a session that lives across statements; pointing migrations at port
6543 fails with a confusing advisory-lock error.

> **If the direct connection will not connect, use the Session pooler string instead.**
> Supabase's direct connection is IPv6-only. Plenty of home networks, CI runners and hosting
> platforms are IPv4-only, and the failure looks like an unreachable host rather than an
> address-family problem. The **Session pooler** tab gives an IPv4-reachable string on the
> same port 5432 that holds a session, which is what migrations actually need.

Replace `[YOUR-PASSWORD]` in both with the password from step 3.

These strings are live credentials. They belong in `apps/api/.env`, which is gitignored —
never in a commit, a screenshot, or a chat message.

### Verify

```bash
cd apps/api
cp .env.example .env      # then paste both URLs into .env
pnpm prisma:generate
pnpm prisma:deploy
```

`prisma:deploy` should report that migrations were applied. Confirm in the dashboard under **Database → Tables**.

---

## 2. Supabase — storage bucket

Needed by `add-file-management`. Set it up now so the credentials are in place.

1. **Storage** in the left sidebar → **New bucket**. Name it `data-room-files`.
2. Leave it **private** — that is the default, and it is the right one. The API issues
   short-lived signed URLs for every read; a public bucket would make every document
   readable by anyone who guesses a key, which defeats the entire product.
3. Set the bucket's own limits while you are there, if the create dialog offers them
   (otherwise open the bucket's settings afterwards):
   - **Allowed MIME types**: `application/pdf`
   - **File size limit**: `50MB`

   These duplicate checks the API already makes, deliberately. Storage is the last line: a
   bug in the commit-time validation cannot land a 2 GB executable in the bucket if the
   bucket itself refuses it.

4. **Settings → API Keys**, or the **Server** tab of the **Connect** dialog, and copy:
   - the **Project URL** → `SUPABASE_URL`
   - the **secret key**, starting `sb_secret_` → `SUPABASE_SECRET_KEY`

   Supabase renamed these: what older documentation calls the `service_role` key is now the
   **secret key**. The **publishable** key (`sb_publishable_`) is the old `anon` key and is
   not what we want — it is deliberately safe to expose, which is the opposite of what the
   API needs in order to mint signed upload URLs.

> The secret key bypasses every access rule. It is server-side only. It must never appear in
> `apps/web`, in a `NEXT_PUBLIC_*` variable, or in a commit. If it ever leaks, rotate it in
> the dashboard immediately.

### There is no CORS to configure

Supabase's hosted Storage does not expose any CORS setting, per bucket or per project — it
responds with a permissive origin by default. If you go looking for one you will not find it,
and nothing is wrong.

This is worth stating because it differs from S3 and R2, where a bucket CORS policy is a
required step for browser uploads. Here the browser can PUT to a signed upload URL with no
configuration at all. If a direct upload ever does fail with what looks like a CORS error, the
cause is elsewhere — an expired signed URL, or a wrong content type — not a missing policy.

## 3. Deploy the API

The API runs on Render's free tier. The build and start commands, the region and every
non-secret variable are committed in `render.yaml` at the repository root, so this step is
mostly confirming what the blueprint already says rather than filling in a form.

### Create the service

1. <https://dashboard.render.com> → **New → Blueprint** → connect the `Data-Room` repository.
2. Render reads `render.yaml` and proposes one web service, `data-room-api`. Accept it.
3. It then prompts for every variable marked `sync: false` — the secrets and the two values
   that are not known until the web app exists. Fill in what you have:

   | Variable              | Value                                       |
   | --------------------- | ------------------------------------------- |
   | `DATABASE_URL`        | pooled string from step 1                   |
   | `DIRECT_URL`          | direct or session-pooler string from step 1 |
   | `JWT_ACCESS_SECRET`   | 32+ random characters, generated below      |
   | `SUPABASE_URL`        | from step 2                                 |
   | `SUPABASE_SECRET_KEY` | from step 2                                 |
   | `WEB_APP_URL`         | _fill in after step 4_                      |
   | `CORS_ORIGINS`        | _fill in after step 4_                      |

   Generate the signing secret locally and paste it straight in — it is yours, not issued by
   any provider, and it must differ from the one in your local `.env`:

   ```bash
   node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"
   ```

   `NODE_ENV`, `COOKIE_SECURE`, `COOKIE_SAMESITE` and `SUPABASE_STORAGE_BUCKET` are already in
   the blueprint and need no input.

   The API refuses to boot if a required variable is missing. That is deliberate: a
   half-configured deploy should fail loudly rather than serve confusing errors.

4. **Deploy from `main`.** A branch-per-task-group workflow can leave `main` holding only the
   specification, and the build then fails because there is genuinely no application in the
   tree it was given. Confirm the code is merged before deploying.

5. The service URL appears at the top of the dashboard page. Copy it — this is your API URL.

### What the free tier costs you

|                 |                                                                      |
| --------------- | -------------------------------------------------------------------- |
| Instance hours  | 750 per month per workspace — about one service running continuously |
| Idle behaviour  | **Spins down after 15 minutes without inbound traffic**              |
| Cold start      | Roughly a minute, per Render's docs                                  |
| Persistent disk | Not available, and not needed — bytes live in Supabase Storage       |

The spin-down is the one thing worth planning around. A reviewer opening the link after a
quiet week waits through a cold start on a blank screen, which reads as broken rather than
asleep. The frontend's session query already renders a real error state rather than a
spinner, and the README names the symptom so nobody debugging it starts from zero.

Keeping the service warm with a scheduled ping works, but a full month of uptime is about 730
of the 750 free hours, so there is no headroom for a second free service in the same
workspace.

### Verify

```bash
curl https://YOUR-API-URL/api/health
```

Expect `{"status":"ok","database":"up"}`. If you get `"database":"down"`, the connection
string is wrong — the service itself is up, which is exactly what that endpoint is for.

If the first request after a quiet period times out, wait and repeat: that is the cold start,
not a failure.

---

## 4. Deploy the web app

1. <https://vercel.com/new> → import `Data-Room`.
2. **Root Directory**: `apps/web`. Tick **Include files outside the root directory** — the app depends on `packages/shared`.
3. **Framework preset**: Next.js. Leave the build command as the default.
4. **Environment variable**:

   | Variable              | Value                      |
   | --------------------- | -------------------------- |
   | `NEXT_PUBLIC_API_URL` | `https://YOUR-API-URL/api` |

   Note the `/api` suffix — the server mounts everything under that prefix.

5. Deploy, then copy the production URL.

### Close the loop

Go back to the API host and set the two variables you left blank:

- `WEB_APP_URL` = `https://YOUR-VERCEL-URL`
- `CORS_ORIGINS` = `https://YOUR-VERCEL-URL`

Redeploy the API. Until you do this, the browser will refuse every request as a CORS failure.

---

## 5. Verify the deployed pair

This is the step that catches the mistakes the earlier ones hide.

1. Open the Vercel URL. The page should render, not spin.
2. Open the browser devtools **Network** tab and reload. Requests to the API should return 200, not a CORS error.
3. Once `add-authentication` is deployed: sign in, then **reload the page**. Staying signed in after a reload is what proves the cross-site cookie actually works. This is the single most likely thing to be broken, and it always looks like a login bug rather than a cookie bug.
4. Try it in Safari as well as Chrome. Safari's tracking prevention is stricter about cross-site cookies, and a reviewer may well use it.

---

## 6. Record the URLs

Put both in the README's **Hosted URLs** table, and tick tasks 7.2–7.6 in `openspec/changes/add-project-foundation/tasks.md`.

---

## When something breaks

| Symptom                                                        | Cause                                                                                                                                                                                                                                                                                                           |
| -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| API exits at boot, logs a variable name                        | That variable is missing. It is meant to fail this way.                                                                                                                                                                                                                                                         |
| `/health` says `"database":"down"`                             | `DATABASE_URL` is wrong, or the Supabase project is paused. Free projects pause when idle — open the dashboard to wake it.                                                                                                                                                                                      |
| Migrations hang or fail on an advisory lock                    | `DIRECT_URL` is pointing at port 6543. Migrations need 5432.                                                                                                                                                                                                                                                    |
| Browser shows a CORS error                                     | `CORS_ORIGINS` does not exactly match the Vercel origin. No trailing slash, and the scheme must match.                                                                                                                                                                                                          |
| Login succeeds, next request is anonymous                      | The cookie was dropped. Check `COOKIE_SECURE=true` and `COOKIE_SAMESITE=none` in production, and that both sides are HTTPS.                                                                                                                                                                                     |
| Upload fails with an opaque network error                      | Bucket CORS is not configured for the web origin.                                                                                                                                                                                                                                                               |
| Everything works locally, nothing works deployed               | Almost always `NEXT_PUBLIC_API_URL` missing its `/api` suffix.                                                                                                                                                                                                                                                  |
| First request after a quiet period hangs, then works           | The free instance spun down after 15 minutes idle and is cold-starting. Not a fault; wait and retry.                                                                                                                                                                                                            |
| Deploy fails with `FATAL: (ENOTFOUND) tenant/user … not found` | The Supabase project is paused — this is not a credentials error. Free projects pause after about a week idle. Restore it from the dashboard and wait for the **pooler**: the database reports healthy a minute or two before the pooler accepts connections, so a deploy retried too early fails the same way. |
