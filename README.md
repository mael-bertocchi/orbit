<div align="center">

<img src="docs/screenshots/hero.png" alt="Orbit" width="100%" />

# Orbit

### Your everyday life, in one calm place.

Where your money goes, what you want to watch next, and an assistant that can keep both up to date for you.
One portal, on your own server, opened with a single touch of your passkey.

`Passkeys` &nbsp;•&nbsp; `React` &nbsp;•&nbsp; `Fastify · PostgreSQL` &nbsp;•&nbsp; `Claude via MCP` &nbsp;•&nbsp; `English & French` &nbsp;•&nbsp; `Self-hosted`

</div>

---

<img src="docs/screenshots/home.png" alt="The home page: a glance at each app" width="100%" />

## Why Orbit

- **Nothing to remember** • no password, no code, no sign-up. Touch the sun on the sign-in page, confirm with Face ID or Touch ID, and you are in.
- **Yours, entirely** • one owner, one server, one database. Your spending and your tastes never leave the machine you run.
- **Calm by design** • a light, Apple-like interface with no ads, no streaks and no notifications: open it, see what matters, close it.
- **At home on every screen** • a sidebar on a computer, a tab bar and sheets rising from the bottom on a phone.
- **Speaks your language** • English or French, with amounts and dates written the way each one writes them (`€1,234.50` or `1 234,50 €`).
- **Works with Claude** • connect Claude once, and ask it to log a coffee, sum up your month or add a film to your list.

## The apps

| App | What it does for you |
| --- | --- |
| **Spending** | Log every expense in seconds, in any currency, and see at a glance where your money goes, month after month. |
| **Watchlist** | Keep every film and series you want to see, follow the ones you are watching, and rate the ones you have seen. |

More apps can join the portal: each one plugs into the same home page, sidebar and passkey.

### Spending

<img src="docs/screenshots/statistics.png" alt="Spending statistics for a month" width="100%" />

- **Statistics that tell a story** • this month against the last one by the same day, the curve of your spending, a ring of your categories, your busiest day, your five biggest expenses, the weekdays you spend most on, the share paid online and the last twelve months at a glance. For a month, a year or everything, for every category or only the ones you pick.
- **Logging in seconds** • an amount, a category, done. Names and cities you have used before are offered as you type, **Locate** fills in the city you are in, and any currency is converted to euros at the rate of that very day.
- **Rent and subscriptions, handled** • declare a recurring expense once (every month, quarter, half-year or year) and each occurrence appears on its day by itself.
- **A safety net** • a deleted operation waits 30 days in the trash, ready to be restored.

<img src="docs/screenshots/operations.png" alt="The operations, grouped by day" width="100%" />

### Watchlist

<img src="docs/screenshots/to-watch.png" alt="The titles to watch" width="100%" />

- **Three shelves** • every title is **to watch**, **watching** or **watched**, and moves from one to the next in a tap.
- **Find anything** • search the whole catalog as you type and add a title at once, with its poster, summary, length or seasons, and where to stream, rent or buy it in France.
- **Sagas in order** • the films of a saga line up in release order, with what you have seen and what is left.
- **Your own wall of fame** • what you have watched, shelved by year or by rating, each title rated in half stars with a comment.

<img src="docs/screenshots/watched.png" alt="The titles watched, by year, with their ratings" width="100%" />

### Claude, as your assistant

Orbit serves an MCP endpoint. Add it to Claude as a connector, approve it once with your passkey, and Claude can search and log your expenses, sum up a month, manage your recurring expenses, search your watchlist, describe a title, add one and rate it. Claude asks before changing anything, and you can cut its access from your account page at any moment.

> *“I just paid 4.50 € for a coffee at Slake.”* &nbsp;•&nbsp; *“How much did I spend at restaurants this month?”* &nbsp;•&nbsp; *“Add Interstellar to my list.”*

## On your phone

<img src="docs/screenshots/phone.png" alt="Orbit on a phone: home, statistics, operations and watchlist" width="100%" />

## Under the hood

| Component | What it is |
| --- | --- |
| **[Backend](backend/README.md)** | Fastify + PostgreSQL: the passkey identity, the OAuth server for MCP clients, the MCP endpoint, and the data of every app |
| **[Web](web/README.md)** | The portal and its apps, a single React build served by Caddy |

**Backend** • Node 24 · Fastify 5 · TypeScript · Prisma 7 · PostgreSQL · Zod · SimpleWebAuthn · MCP SDK
**Web** • React 19 · TypeScript · Vite · Tailwind CSS · React Router · SimpleWebAuthn · Caddy

Exchange rates come from [Frankfurter](https://frankfurter.dev) (ECB data), films and series from [TMDB](https://www.themoviedb.org) with offers from JustWatch, and cities from Geoapify. The server calls each of them itself, so no key ever reaches the browser.

```
├─ backend/    Fastify server, Prisma schema and migrations
├─ web/        The portal and its apps
├─ docs/       The screenshots of this page
└─ .github/    Checks and deployment to Dokploy
```

Each folder's README explains how to run it locally: start with the **[backend](backend/README.md)**, then the **[web](web/README.md)**.

## Deployment

The backend and the web portal run on Dokploy.

Each push to `main` runs the workflow of the side it touches ([backend](.github/workflows/backend.yml), [web](.github/workflows/web.yml)): lint, types, tests and build, then a deployment that waits for approval in GitHub. Once approved, it asks Dokploy to deploy that application ([deploy-dokploy](.github/actions/deploy-dokploy/action.yml)) and follows it until it succeeds or fails.

To set it up, once:

1. In Dokploy, turn **Autodeploy** off on both applications, so that only the pipeline deploys, and generate an API key in your profile.
2. In GitHub, under *Settings › Environments*, create the **production** environment and add yourself as its required reviewer (leave *Prevent self-review* off). Give it:
   - the variables `DOKPLOY_URL` (the panel's address, without `/api`), `DOKPLOY_BACKEND_APPLICATION_ID` and `DOKPLOY_WEB_APPLICATION_ID` (each at the end of the application's address in Dokploy);
   - the secret `DOKPLOY_API_KEY`.

A failed deployment fails the run with Dokploy's error message; *Re-run jobs* tries again.

<div align="center">
<sub>The screenshots show made-up data.</sub>
</div>
