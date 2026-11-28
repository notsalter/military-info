# Documentation

Start with the [project README](../README.md) for what the reader does and how to run it. Everything else lives here.

| Document | Answers |
| --- | --- |
| [Setup and deployment](SETUP.md) | Node version, commands, test suites, Vercel project settings, troubleshooting |
| [Technical reference](TECHNICAL.md) | Client data flow, normalization, caching, request limits, failure states |
| [Article links and previews](ARTICLE_SHARING.md) | Share URL format, server metadata, image policy, link lifetime |
| [Threat model](THREAT_MODEL.md) | Feed boundaries, tested controls, residual risks |
| [Security status](SECURITY.md) | Containment record, unresolved exposure, reporting |

Repository conventions are in [CONTRIBUTING](../CONTRIBUTING.md), and vulnerability reports go through the [security policy](../.github/SECURITY.md).

## Reading order for a change

1. [TECHNICAL.md](TECHNICAL.md) for how the client and the two functions fit together.
2. [THREAT_MODEL.md](THREAT_MODEL.md) before touching feed fetching, parsing, or anything that renders publisher content.
3. [ARTICLE_SHARING.md](ARTICLE_SHARING.md) before touching share paths, metadata, or cache headers.
4. [SETUP.md](SETUP.md) for the exact commands CI runs.

## Limits of these documents

They describe intended behaviour and the checks that were actually run. They are not a compliance certification, a benchmark, or a claim that every publisher feed works. Historical credential exposure remains unresolved; read [SECURITY.md](SECURITY.md) before using an older checkout.
