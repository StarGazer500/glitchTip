# glitchtip

Self-hosted [GlitchTip](https://glitchtip.com) error tracking (works with
Sentry SDKs) for apps on this server. GlitchTip 7 runs as one container —
web, worker and scheduler together — and migrates its database on start.
Uses the shared support Postgres and the shared Redis (`shared-redis`, DB 2).

## Before deploying: create the database
On the shared support Postgres:
```sql
CREATE USER glitchtip WITH PASSWORD '<openssl rand -hex 24>';
CREATE DATABASE glitchtip OWNER glitchtip;
```

## Deploy on Dokploy
1. Create Service → **Compose**, Provider: **Git** (this repo).
   Compose Path: `./docker-compose.yml`
2. **Environment:**
   ```
   SECRET_KEY=<openssl rand -hex 32>
   DATABASE_URL=postgres://glitchtip:<password>@<postgres-host>:5432/glitchtip
   VALKEY_URL=redis://:<REDIS_PASSWORD>@shared-redis:6379/2
   GLITCHTIP_DOMAIN=https://errors.<your-domain>
   ALLOWED_HOSTS=errors.<your-domain>,localhost
   ```
3. **Domains:** `errors.<your-domain>` → service `glitchtip`, port `8000`, HTTPS on.
4. Deploy, wait for the container to be healthy (first start migrates).
5. **Create the admin right away** — while the instance has no users,
   anyone can sign up. From the server:
   ```
   docker exec -it <glitchtip container> ./manage.py createsuperuser
   ```
   Once a user exists, public sign-up is closed (`ENABLE_USER_REGISTRATION=false`).
6. Log in, create an organization and a project, copy its **DSN** into the app.

## Connecting an app
Use any Sentry SDK with the project's DSN, e.g. Go `sentry-go`,
JS `@sentry/react`:
```
SENTRY_DSN=https://<key>@errors.<your-domain>/<project-id>
```

## Email (Resend)
Without email settings, invites and alerts are only written to the logs.
With [Resend](https://resend.com) (free: 100 emails/day) and a verified
sending domain such as `mail.<your-domain>`, add:

```
EMAIL_URL=smtp+ssl://resend:<re_ API key>@smtp.resend.com:465
DEFAULT_FROM_EMAIL=errors@mail.<your-domain>
```

- The SMTP username is literally `resend`; the password is the API key.
- The sender **must** be on the verified domain. `glitchtip@localhost`
  (the default) is rejected with `550 Invalid from field`.
- To show a name, use `GlitchTip <errors@mail.<your-domain>>` — the `< >`
  are required. `GlitchTip errors@...` without them is invalid.

**Test it** from a shell in the container (`manage.py sendtestemail` prints
nothing even on failure, so use this instead):
```
python - <<'PY'
import os, django
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "glitchtip.settings")
django.setup()
from django.conf import settings as s
from django.core.mail import send_mail
print("from:", s.DEFAULT_FROM_EMAIL)
print("sent:", send_mail("GlitchTip test", "It works.", s.DEFAULT_FROM_EMAIL, ["you@example.com"]))
PY
```
`sent: 1` means Resend accepted it; check https://resend.com/emails.

## Optional settings
| Variable | Default | Purpose |
|---|---|---|
| `EMAIL_URL` | `consolemail://` (logs only) | SMTP server, see Email above |
| `DEFAULT_FROM_EMAIL` | `glitchtip@localhost` | Sender, must be on the verified domain |
| `GLITCHTIP_RETENTION_DAYS` | `90` | How long events are kept |

## Back up
The `glitchtip` database on the shared Postgres, and the `uploads` volume
(source maps).
