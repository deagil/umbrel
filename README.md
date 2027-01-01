# deagil Umbrel community app store

Community apps for [umbrelOS](https://umbrel.com). This store currently ships **mymonzo**: a private Monzo dashboard with two separate profiles.

Store URL:

```
https://github.com/deagil/umbrel
```

## Install

1. In umbrelOS open **App Store → Community App Stores** (the ⋯ / settings menu on the App Store).
2. Add `https://github.com/deagil/umbrel`.
3. Open the **deagil** store and install **mymonzo**.
4. Leave **Require Umbrel login** turned on. Do not use **Share all apps**.

The tile opens a profile picker: **Who's using mymonzo?** Each profile is a separate mymonzo instance (own Postgres database, dashboard password, and Monzo developer client).

## First-run setup (each profile)

Do this once for **dylan** and once for **partner**.

1. Open the mymonzo tile and choose the profile.
2. The container log prints a **setup code** until a password is chosen (`Settings` in umbrelOS → the app → logs, or `docker` logs for `mymonzo-dylan` / `mymonzo-partner`). Enter the code and choose a password of at least 10 characters.
3. Create a **Confidential** client at [developers.monzo.com](https://developers.monzo.com). Only confidential clients get refresh tokens.
4. Register **every** Redirect URL you will use, character for character. Typical values (replace host and port):

   | Where you open Umbrel | dylan | partner |
   | --- | --- | --- |
   | LAN | `http://umbrel.local:38310/dylan/oauth/callback` | `http://umbrel.local:38310/partner/oauth/callback` |
   | Tailnet | `http://<machine>.<tailnet>.ts.net:38310/dylan/oauth/callback` | `http://<machine>.<tailnet>.ts.net:38310/partner/oauth/callback` |
   | Device IP | `http://<umbrel-ip>:38310/dylan/oauth/callback` | `http://<umbrel-ip>:38310/partner/oauth/callback` |

   The Settings page shows the exact Redirect URL for the address you currently have open. If you use HTTPS on umbrelOS, register the `https://` form as well.

5. Paste the Client ID and secret into setup, connect Monzo, approve access in the Monzo app, then press **Check again**.
6. **Import full history immediately.** Monzo only returns more than 90 days of transactions in the **first 5 minutes** after you connect. Use **Import full history** on the setup page (or import Monzo's CSV later).

Repeat for the other profile with a **different** Monzo developer client.

### Optional env files

After install, umbrelOS creates:

- `data/dylan.env`
- `data/partner.env`

under the app data directory. Uncomment a line to pin that value (it then cannot be changed in the browser). Restart the app after editing. You can also leave them blank and use the dashboard Settings screens for the password, Monzo client, and MCP tokens.

`REAUTH_WEBHOOK_URL` / `REAUTH_WEBHOOK_SECRET` are optional. mymonzo records the last successful Monzo in-app approval and treats it as expiring after 90 days (Monzo does not expose the real expiry). A banner appears from 14 days out. If a webhook URL is set, JSON is posted at 14, 7, 3 and 1 days before expiry and immediately if Monzo starts requiring approval again.

## Sharing with a partner

1. Keep **Require Umbrel login** on for this app.
2. Do **not** enable **Share all apps**.
3. In umbrelOS, share **only** the mymonzo app with your partner's Umbrel user account.
4. Each person still picks their own profile and uses that profile's mymonzo password.

## Agents (MCP)

Each profile exposes read-only Streamable HTTP MCP at:

- `http://umbrel.local:38310/dylan/mcp`
- `http://umbrel.local:38310/partner/mcp`

Those paths skip Umbrel's login cookie so a tailnet agent can connect, and still require the profile's MCP token:

```sh
claude mcp add --transport http mymonzo-dylan http://umbrel.local:38310/dylan/mcp \
  --header "Authorization: Bearer <token>"
```

Create a token under **Settings → Agent access**, or set `MCP_TOKEN` in that profile's env file. The token also works as `X-API-Key`. Tools cannot write.

The same tools are available over stdio with `mymonzo-mcp` if you run the image yourself.

Polling: mymonzo re-syncs from the Monzo API every **15 minutes**. Incoming Monzo webhooks are optional and need a public HTTPS URL; this Umbrel package does not register them.

## Adding another profile

1. Add a database name to `data/initdb/01-profiles.sql` (only applied on a **fresh** Postgres volume; otherwise `CREATE DATABASE` by hand).
2. Copy a `mymonzo-*` service in `docker-compose.yml`, with a new `BASE_PATH`, `PROFILE_NAME`, database, and `data/<name>` volume.
3. Add `location /<name>/` to `picker/nginx.conf` and a tile on `picker/index.html`.
4. Whitelist `/<name>/mcp` on `app_proxy` if agents should reach it.
5. Register `/<name>/oauth/callback` on that profile's Monzo client.

## Making the container image public

Images are built to `ghcr.io/deagil/mymonzo`. After the first GitHub Actions run on `deagil/mymonzo`, open the package on GitHub and set visibility to **public**, otherwise Umbrel cannot pull it.

## Local test (no Umbrel)

Needs Docker. From `deagil-mymonzo/`:

```sh
mkdir -p .local-data/dylan .local-data/partner .local-data/postgres
printf '# local\n' > .local-data/dylan.env
printf '# local\n' > .local-data/partner.env
docker compose -f docker-compose.local.yml up --build
```

Open http://127.0.0.1:38310 — passwords are `dylan-password-1` and `partner-password-1` in this local file only.
