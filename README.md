# Military Info

**Defense news, at the source.** A browser-based reader for military, defense and geopolitics reporting, built on a fixed registry of 30 public publisher feeds. There is no account system, database or analytics.

[![Verify](https://github.com/notsalter/military-info/actions/workflows/verify.yml/badge.svg)](https://github.com/notsalter/military-info/actions/workflows/verify.yml)
[![MIT license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Node 22.12+](https://img.shields.io/badge/node-22.12%2B-339933.svg)](SETUP_INSTRUCTIONS.md)

**[Open the live reader](https://military-info.vercel.app)** · [Article links and previews](docs/ARTICLE_SHARING.md) · [Documentation](docs/INDEX.md)

![The Military Info reader showing a grid of defense headlines](docs/assets/reader.webp)

## What it does

- **Read** headlines and short previews from Defense News, Naval News, Breaking Defense, UK MoD, DVIDS, SIPRI and 24 other publishers. Every card links to the original article.
- **Find** stories by searching the fetched text, filtering by topic and publisher, and sorting by date or headline.
- **Save** articles in this browser. Bookmarks do not sync and do not include full articles.
- **Share** first-party links such as `/article/indomiliter/eks-pesawat-vvip-turki-airbus-a340-500-muncul~57fb98d0dc0c7e98`. A Vercel function renders the card metadata, so chats and social platforms can read the headline and excerpt without JavaScript.
- **Keep reading through failures**: validated responses are reused for 15 minutes, and snippets up to seven days old may appear with a stale warning when publishers fail.

Descriptions stay at 250 characters including any ellipsis, images come only from publisher-supplied feed media, and no article page is scraped or proxied.

## How it works

```
Browser (React 19 + Vite)
  ├─ fixed feed registry  →  /api/feeds?id=<registered-id>
  └─ /article/<feed>/<slug>~<id>  →  /api/article   (server-rendered preview)

Vercel functions (Node)
  ├─ feedHandler      registry lookup, fetch, parse, normalize, 10 items per source
  ├─ parseFeed        hardened XML parsing for RSS, Atom and RDF
  └─ articlePreview   canonical URL, Open Graph and Twitter metadata
```

The client cannot pass a URL to the feed function; it can only request an ID from `src/services/feeds.js`. Share links carry a 64-bit SHA-256 prefix of the canonical article URL, resolved only within the current bounded feed results, and ambiguous matches fail closed. The functions are stateless and there is no database.

## Run it locally

Use Node.js **22.12.0 or later** and npm, from a reviewed checkout:

```bash
npm ci --ignore-scripts
npm run dev
```

Open the URL printed by Vite. No `.env` file and no key are required. Local Vite serves the UI without the Vercel functions, so the client falls back to keyless rss2json and direct XML where publisher CORS allows, and availability depends on those services. Vercel should use Node.js **24.x**. See [setup and deployment](SETUP_INSTRUCTIONS.md) for builds and the existing Vercel Git integration.

## Tests

```bash
npm run test         # unit and component tests (Vitest, jsdom)
npm run test:browser # Playwright: reader, history, accessibility, previews
npm run test:safety  # repository and configuration hardening checks
npm run verify       # all of the above, plus lint and production build
```

Browser tests block external requests and run against deterministic fixtures, so they do not measure live publisher health. `npm run verify` is the same gate CI runs.

## Privacy and keys

Keyless mode is the default. Optional NewsAPI and TheNewsAPI keys can be entered in **Settings**; they are stored in plain text in that browser's `localStorage`, not encrypted, and sent to the provider from the browser. Scripts on the same origin, extensions with permission, and anyone with access to that browser may read them. Never put provider keys in `VITE_*` variables, source files or deployment settings.

In deployed keyless mode Vercel fetches feeds from its own servers, while local fallback services and publisher image hosts receive browser requests. Keyless does not mean private or independent of third parties. The project runs on the free Hobby plan, and exceeding its allowances can pause service.

## Documentation

| Document | Contents |
| --- | --- |
| [Setup and deployment](SETUP_INSTRUCTIONS.md) | Node requirements, commands, troubleshooting, Vercel project |
| [Technical reference](docs/TECHNICAL_DOCS.md) | Client data flow, normalization, caching, request limits |
| [Article links and previews](docs/ARTICLE_SHARING.md) | Share URL format, metadata, image policy, link lifetime |
| [Threat model](docs/THREAT_MODEL.md) | Feed boundaries, tested controls, residual risks |
| [Security status](docs/SECURITY.md) | Containment record and unresolved historical exposure |
| [Documentation index](docs/INDEX.md) | Full map of the repository |

## Limits

- A configured source is not a promise of health. Publisher feeds move, rate-limit or disappear, and the **Sources** dialog reports the current results.
- Search covers fetched snippets, not publisher archives, and share links expire when an article leaves its feed.
- Saved articles live in browser storage, which can be blocked, full or cleared.
- Chat platforms choose and cache their own previews; the server can only supply metadata.
- This is a curation product, not a copyright or licensing guarantee. Publisher terms still apply.

## Security status

Malicious repository files were removed in containment commit `aea679c`, and the hostile remote workflows were disabled. That containment does **not** establish that previously used computers or credentials are safe; device exposure, credential exposure and rotation status remain unresolved. Do not add new credentials on an affected device until that exposure has been assessed. Read the [security note](docs/SECURITY.md) before using an older checkout or deploying.

## Contributing

Bug reports and focused pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the regression-test and verification expectations.

## License

Code is [MIT licensed](LICENSE). Publisher headlines, excerpts and images belong to their respective rights holders, and inclusion is not endorsement.
