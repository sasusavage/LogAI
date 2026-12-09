<div align="center">

<img src="docs/logo.svg" width="64" height="64" alt="">

# logAi

**Millions of log lines. One line that matters.**

AI log monitoring for apps on Vercel, Railway and Render, and for your own Linux server.<br>
logAi finds the error, the file and line it came from, and why, then tells you on Telegram.

[![Tests](https://github.com/sasusavage/LogAI/actions/workflows/tests.yml/badge.svg?branch=dev)](https://github.com/sasusavage/LogAI/actions/workflows/tests.yml) [![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org) [![License: MIT](https://img.shields.io/badge/license-MIT-FF5A1F)](LICENSE) [![Try it](https://img.shields.io/badge/try%20it-logai.sasulabs.me-0F1115)](https://logai.sasulabs.me)

[**Try it free**](https://logai.sasulabs.me) &nbsp;·&nbsp; [How to use it](#how-to-use-the-web-app) &nbsp;·&nbsp; [Your own server](#on-your-own-server) &nbsp;·&nbsp; [Self-host](#self-host-the-web-app) &nbsp;·&nbsp; [Docs](docs/)

<br>

<img src="docs/screenshots/landing.png" alt="The logAi landing page: log streams cross an orange scanner line and only the alert is left" width="100%">

</div>

## Why logAi

- **The line, not the noise.** Errors are grouped by exception type and the place in *your* code they
  came from. Forty-one identical crashes are one row and one alert, not forty-one emails.
- **The file and line.** `app/api/user/route.ts:17 in getUser`, read from Python tracebacks and
  JavaScript stacks. Frames in `site-packages` and `node_modules` are skipped.
- **Free plans work.** Vercel Hobby, Railway and Render through their own APIs, and anything else
  through a private ingest URL.
- **Your AI key, your bot.** OpenRouter, Anthropic or OpenAI explains an error in plain words. Alerts
  come from your own Telegram bot. Keys are encrypted at rest.
- **Redacted first.** Tokens, passwords and API keys are masked before anything is stored or sent to
  an AI.

## Two ways to run it

|  | **Web app** | **On your own server** |
|---|---|---|
| Watches | Apps on Vercel, Railway, Render, or anything that can make an HTTPS request | One Linux server: systemd services, nginx, app logs, SSH |
| Set up | Sign up, paste a token | One deploy script: two systemd timers and SQLite |
| Alerts | Telegram, through your own bot | Email (Resend) and Telegram |
| AI | Your key explains each new error | A daily report with an AI-written summary |
| Also | Copy-paste snippets for Next.js, Python and Node | Attack watch, fixes you approve in Telegram, SSH login alerts, MCP server |
| Start | [logai.sasulabs.me](https://logai.sasulabs.me), or [run your own](#self-host-the-web-app) | [`python -m logai.demo`](#on-your-own-server) |

## How to use the web app

### 1. Create an account

Go to [logai.sasulabs.me](https://logai.sasulabs.me) and sign up with an email and a password of at
least 10 characters.

<img src="docs/screenshots/signup.png" alt="The sign-up page" width="100%">

### 2. Add a source

Pick where your app runs and paste what logAi needs to read its logs. logAi starts reading within
a minute of saving.

| Platform | What to paste | Where to find it |
|---|---|---|
| **Vercel** | A token and the project name | vercel.com → Account Settings → Tokens. Add the team ID if a team owns the project. |
| **Railway** | An API token, the service ID and the environment ID | railway.com → Account Settings → Tokens. Both IDs are in the service's URL. |
| **Render** | An API key and the service ID (`srv-…`) | dashboard.render.com → Account Settings → API Keys |
| **Any app** | Nothing | You get a private URL to send errors to (step 4) |

<img src="docs/screenshots/add-source.png" alt="Adding a Vercel source" width="100%">

### 3. Read the overview

The overview is what you see after signing in.

- **The box at the top** says whether anything is wrong and shows the newest error with its file and line.
  The strip is the last 24 hours in 5-minute slices: orange means errors or 5xx responses.
- **Sources** lists each app, whether logAi can read it, and its requests, 5xx and errors for the day.
- **Errors** groups repeats by where they happened. Open the stack trace, or press **Explain with AI**.
- **Alerts** is everything that was sent to Telegram.

<img src="docs/screenshots/overview.png" alt="The overview: a summary box with a 24-hour strip, sources, grouped errors and alerts" width="100%">

### 4. Open a source

Each source has its own page with its strip and errors. For **Any app**, it also has your ingest URL
and snippets to copy: a Next.js `instrumentation.ts` hook, a Python logging handler, Node's
`uncaughtException`, curl, and Vercel log drains. Keep the URL in an environment variable. If it
leaks, press **Replace the ingest URL**.

<img src="docs/screenshots/source.png" alt="A source page with the ingest URL and code snippets" width="100%">

### 5. Connect Telegram and your AI key

In **Settings**:

1. Create a bot with [@BotFather](https://t.me/BotFather), send it `/start`, and get your chat id from
   [@userinfobot](https://t.me/userinfobot). Paste both and press **Send a test message**.
2. Pick an AI provider and paste your key. logAi uses it to explain up to 40 errors a day.

<img src="docs/screenshots/settings.png" alt="Settings: AI key and Telegram bot" width="100%">

### On your phone

<img src="docs/screenshots/mobile.png" alt="The overview on a phone" width="260" align="right">

Every page works on a phone. Rows wrap instead of scrolling sideways, and long file paths break, so an
error and its stack trace stay readable on a small screen.

The signed-in pages need no JavaScript.

<br clear="right">

## On your own server

The original logAi watches one Linux server with no SaaS and no database server: a Python package, two
systemd timers and SQLite. Every 5 minutes it records CPU, memory, disk, services and nginx 5xx, and
alerts the moment something breaks. Every morning it sends a report whose summary an AI wrote from your
metrics and logs.

<img src="docs/screenshots/dashboard.png" alt="The server dashboard with demo data" width="100%">

It also includes:
- **Attack watch:** flags scanners, injection attempts and attack tools in the nginx log.
- **Fixes you approve:** blocking an IP or restarting a service runs only after you tap Approve in Telegram.
- **SSH login alerts:** a message when someone logs in from a new address.
- **Errors with their line:** a logging handler for Python apps (Flask, Django, FastAPI, Celery).
- **MCP server:** ask Claude "any alarms on my server?"

Try the dashboard with demo data in 10 seconds:

```sh
git clone https://github.com/sasusavage/LogAI.git logai && cd logai
python3 -m venv .venv && .venv/bin/pip install -r logai/requirements.txt
.venv/bin/python -m logai.demo          # then open http://localhost:8787
```

To install it on a server, configure Telegram and approved actions, or read what everything costs, see
the **[server guide](docs/server.md)**.

## Self-host the web app

The web app is one container with a SQLite file on a volume:

```sh
docker build -f logai/hosted/Dockerfile -t logai-hosted .
docker run -p 8000:8000 -v logai-data:/data \
  -e LOGAI_SECRET_KEY="$(openssl rand -hex 32)" \
  -e LOGAI_BASE_URL=https://logai.example.com logai-hosted
```

Put it behind HTTPS. Keep `LOGAI_SECRET_KEY` safe and don't change it: it encrypts every saved key. Set
`LOGAI_SIGNUP=closed` to stop new sign-ups. The [hosted guide](docs/hosted.md) lists every setting and how
each platform is read.

## Privacy and security

- Passwords are hashed with scrypt. Sessions are HttpOnly, Secure, SameSite cookies, and every form is
  CSRF-protected.
- AI keys, platform tokens, Telegram tokens and ingest URLs are encrypted at rest, and ingest URLs are
  looked up by hash.
- Log text is redacted before it is stored or sent to an AI. The AI only explains; it never decides
  whether something is an alert.
- The server only calls fixed hosts: the platform APIs, the AI providers and Telegram.
- Logins, sign-ups and ingest are rate-limited, and pages are served with a strict Content-Security-Policy.

Found a vulnerability? Please report it privately, as described in [SECURITY.md](SECURITY.md).

## Project layout

```
logai/            the server monitor: collectors, daily report, dashboard, Telegram bot, MCP server
logai/hosted/     the web app: accounts, sources, log readers, alerts (Starlette + SQLite)
logai/tests/      tests, synthetic logs only
docs/             guides and screenshots
```

## Development

```sh
python3 -m venv .venv && .venv/bin/pip install -r logai/requirements.txt -r logai/hosted/requirements.txt pytest
.venv/bin/python -m pytest logai/tests
```

Run the web app locally:

```sh
LOGAI_SECRET_KEY=local-dev-only-key-0123456789abcdef LOGAI_DB=./dev.db LOGAI_INSECURE_COOKIES=1 \
  PORT=8000 .venv/bin/python -m logai.hosted       # then open http://localhost:8000
```

Contributions are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).

## Credits

logAi was created by Kweku ([Kweku7k/LogAI](https://github.com/Kweku7k/LogAI)). This fork adds the web
app, the Vercel, Railway and Render sources, attack watch, Telegram alerts and approved actions. Each
of these is offered back upstream as a pull request.

Join the engineer chat on Telegram: https://t.me/elonvibecoders

## License

[MIT](LICENSE)
