# Deploying your own Twenty code on Railway

This guide sets up a pipeline where **you change Twenty's code, push it to GitHub, and it goes live on
Railway automatically.**

```
 You edit code ──push──▶ GitHub ──▶ GitHub Actions builds the image ──▶ GitHub Container Registry
                                                                                   │
                                  Railway redeploys twenty-server + twenty-worker ◀─┘
```

**Why the build happens on GitHub and not on Railway:** building Twenty, especially its frontend, needs
around 8 GB of memory or more. Railway's builders, particularly on the Hobby plan, don't reliably have that.
GitHub's build machines do, and the workflow adds extra swap memory for safety.

The pipeline is already in this folder:
- [`.github/workflows/deploy-railway.yaml`](.github/workflows/deploy-railway.yaml): builds, publishes and redeploys on every push to `main`.
- `.github/upstream-disabled/`: Twenty's own 60 CI workflows, switched off so they don't run (and fail) in your repo.

**Timing:** the first build takes about **40–70 minutes**. Later builds reuse a cache and are usually faster.

---

## Step 0: Decisions and accounts

1. **GitHub account:** you need one. A company GitHub organization is ideal.
2. **Railway account and plan:** pick one of these.

   | | **Railway Pro (recommended for company code)** | **Railway Hobby** |
   |---|---|---|
   | Price | $20/month (includes $20 of usage) | $5/month (includes $5 of usage) |
   | Your built image | **Private**: only Railway can pull it | **Public**: anyone can download the built app |
   | Why | Railway only accepts private-registry credentials on Pro | No credentials needed |

   Twenty runs about $15–35/month of usage either way, so Pro usually costs only a little more than Hobby.

3. **Licence:** Twenty is **AGPL-3.0**. If people use your modified version over the network, you must
   offer them its source code. Keeping the GitHub repo private is fine, but be ready to share the code with your users if they ask.

---

## Step 1: Put the code on GitHub

1. Install **Git** and the **GitHub CLI** on your PC (Claude can do this for you).
2. Create a **private** GitHub repository, for example `twenty-crm`, and push this folder to its `main` branch.
3. The push triggers the first build automatically. Watch it on GitHub under **Actions → Build and deploy to Railway**.
   - The **build and push** steps should succeed (green).
   - The two **Redeploy on Railway** steps will **fail on this first run**. That's expected, because Railway isn't set up yet.
4. Find your image name. It's `ghcr.io/<your-github-user-or-org>/<repo-name>:production`, all in
   **lowercase**, for example `ghcr.io/newvision/twenty-crm:production`. You can also see it under your
   GitHub profile or organization → **Packages**.
5. **Hobby plan only:** open the package → **Package settings → Change visibility → Public**.

---

## Step 2: Generate an encryption key

Paste this into PowerShell and copy the output:

```powershell
$b = New-Object byte[] 32; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); [Convert]::ToBase64String($b)
```

> ⚠️ **Save this key in your password manager.** If it's lost, every secret stored in Twenty
> (connected mailboxes, OAuth tokens, 2FA) becomes unreadable.

---

## Step 3: Create the Railway project

1. Railway → **New Project → Empty Project**, named for example `twenty-crm`.
2. **+ Create → Database → PostgreSQL**
3. **+ Create → Database → Redis**
4. **+ Create → Bucket**, named `twenty-files`. Keep its **Credentials** tab open for Step 4.

Keep the service names exactly `Postgres`, `Redis`, `twenty-server` and `twenty-worker`. The variables below and
the GitHub workflow use these names.

---

## Step 4: Create `twenty-server`

1. **+ Create → Docker Image** and enter your image from Step 1.4, for example `ghcr.io/newvision/twenty-crm:production`.
2. Rename the service to **`twenty-server`**.
3. **Pro plan only:** go to **Settings → Source → Registry Credentials**. Enter your GitHub username, and as the password
   a GitHub **personal access token (classic)** with only the `read:packages` scope. Create one on GitHub under
   **Settings → Developer settings → Personal access tokens**, and set a calendar reminder before it expires.
4. **Variables → Raw Editor:** paste this and replace the 5 `<...>` placeholders:

   ```ini
   NODE_PORT=3000
   PORT=3000
   SERVER_URL=https://${{RAILWAY_PUBLIC_DOMAIN}}
   PG_DATABASE_URL=${{Postgres.DATABASE_URL}}
   REDIS_URL=${{Redis.REDIS_URL}}
   ENCRYPTION_KEY=<your key from Step 2>

   STORAGE_TYPE=S_3
   STORAGE_S3_NAME=<bucket name from Credentials>
   STORAGE_S3_ENDPOINT=<endpoint URL from Credentials, starts with https://>
   STORAGE_S3_REGION=auto
   STORAGE_S3_ACCESS_KEY_ID=<access key ID from Credentials>
   STORAGE_S3_SECRET_ACCESS_KEY=<secret access key from Credentials>
   ```

5. **Settings:**
   - **Networking → Generate Domain**, port **3000**
   - **Deploy → Healthcheck Path:** `/healthz`
   - **Deploy → Healthcheck Timeout:** `600`. The first start sets up the database and takes a few minutes.
   - **Deploy → Restart Policy:** *On Failure*
6. Deploy, then watch **Deployments → View Logs** until you see `Successfully migrated DB!`.

---

## Step 5: Create `twenty-worker`

1. **+ Create → Docker Image** with the **same image** as the server. Rename it **`twenty-worker`**.
2. **Pro plan only:** add the same Registry Credentials as the server.
3. **Variables → Raw Editor.** Every value here comes from the server, so there's nothing to fill in:

   ```ini
   SERVER_URL=${{twenty-server.SERVER_URL}}
   PG_DATABASE_URL=${{Postgres.DATABASE_URL}}
   REDIS_URL=${{Redis.REDIS_URL}}
   ENCRYPTION_KEY=${{twenty-server.ENCRYPTION_KEY}}
   DISABLE_DB_MIGRATIONS=true
   DISABLE_CRON_JOBS_REGISTRATION=true

   STORAGE_TYPE=S_3
   STORAGE_S3_NAME=${{twenty-server.STORAGE_S3_NAME}}
   STORAGE_S3_ENDPOINT=${{twenty-server.STORAGE_S3_ENDPOINT}}
   STORAGE_S3_REGION=auto
   STORAGE_S3_ACCESS_KEY_ID=${{twenty-server.STORAGE_S3_ACCESS_KEY_ID}}
   STORAGE_S3_SECRET_ACCESS_KEY=${{twenty-server.STORAGE_S3_SECRET_ACCESS_KEY}}
   ```

4. **Settings → Deploy → Custom Start Command:** `yarn worker:prod`. Set **Restart Policy** to *On Failure*. Don't add a domain.
5. Deploy. One or two restarts while the server is still setting up the database are normal.

---

## Step 6: Connect GitHub to Railway (turns on automatic deploys)

1. Railway → your project → **Settings → Tokens → Create Token** (a *project* token for the `production` environment). Copy it.
2. GitHub → your repo → **Settings → Secrets and variables → Actions → New repository secret**:
   - Name: `RAILWAY_TOKEN`
   - Value: the token you copied
3. GitHub → **Actions → Build and deploy to Railway → Run workflow**. This time, all steps should be green.

From now on, **every push to `main` builds and deploys automatically.**

---

## Step 7: First login (do it right away)

1. Open your server URL (`https://twenty-server-production-xxxx.up.railway.app`).
2. **Sign up immediately.** The first account creates the workspace and becomes its admin.
3. Attach a small file to any record, reload the page, and download it again. This confirms file storage works.

---

## Day-to-day

| Task | How |
|---|---|
| **Ship a change** | Commit and push to `main`. Check **GitHub → Actions** for the build, then Railway for the deploy. |
| **Roll back** | Every build is also tagged with its commit ID. On both Railway services, set the image to `ghcr.io/.../<repo>:<older-commit-id>` and deploy. Switch back to `:production` afterwards. |
| **Backups** | Postgres service → **Backups**, then turn on scheduled backups. **Always back up before deploying database-related changes.** |
| **Pull in Twenty's upstream updates** | Download the newer Twenty release and merge it with your changes, or ask Claude to help. Your own changes are kept, but conflicts are possible. |
| **Costs** | Project → **Usage**. Set a usage limit in your Railway workspace settings. |

---

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| GitHub build fails with `heap out of memory` or `exit code 137` | The build ran out of memory. Re-run it. If it keeps failing, increase the swap size in the workflow (`fallocate -l 10G` → `14G`). |
| GitHub build fails with `no space left on device` | Not enough disk. The workflow already frees ~20 GB. Re-run, or ask Claude to trim the build. |
| Railway shows "unable to pull image" | Pro: check the registry credentials and that the token hasn't expired. Hobby: make sure the GHCR package is **Public**. Also check that the image name is all lowercase. |
| "Redeploy on Railway" step fails | The `RAILWAY_TOKEN` secret is missing or wrong, or the service names aren't exactly `twenty-server` and `twenty-worker`. |
| Server keeps restarting on first deploy | The healthcheck timeout is too short. Set it to `600`. |
| Login fails, or links point to the wrong place | `SERVER_URL` must exactly match the browser address, with `https://` and no trailing `/`. |
| File uploads fail | Recheck the 4 `STORAGE_S3_*` values against the bucket's Credentials tab. |
| Emails, imports or workflows never run | The worker isn't running. Check its logs and its start command, `yarn worker:prod`. |

---

## Optional: email sending and Microsoft 365 sign-in

Add these to **both** services when needed. The full list is in `packages/twenty-docker/docker-compose.yml`.

- Email: `EMAIL_DRIVER=smtp`, `EMAIL_SMTP_HOST`, `EMAIL_SMTP_PORT`, `EMAIL_SMTP_USER`, `EMAIL_SMTP_PASSWORD`,
  `EMAIL_FROM_ADDRESS`, `EMAIL_FROM_NAME`
- Microsoft sign-in, mail and calendar: `AUTH_MICROSOFT_ENABLED=true`, `AUTH_MICROSOFT_CLIENT_ID`,
  `AUTH_MICROSOFT_CLIENT_SECRET`, `AUTH_MICROSOFT_CALLBACK_URL`, `AUTH_MICROSOFT_APIS_CALLBACK_URL`,
  `MESSAGING_PROVIDER_MICROSOFT_ENABLED=true`, `CALENDAR_PROVIDER_MICROSOFT_ENABLED=true`. These need an app
  registration in Microsoft Entra ID, which your IT admin can create.
