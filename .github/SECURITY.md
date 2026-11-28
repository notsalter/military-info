# Security policy

## Reporting a vulnerability

Use GitHub's private vulnerability reporting: **Security → Report a vulnerability** on this repository. It opens a private advisory thread with the maintainer and is the only supported channel for undisclosed issues.

Do not open a public issue, pull request or discussion for an unexploited vulnerability, and do not include provider keys, cookies, session tokens or request logs in any report. If a secret was exposed, say which kind of secret and where, not the value.

## What is in scope

- The feed function and its registry boundary: arbitrary URL fetches, redirect or private-address access, parser abuse, response-size handling.
- The article preview function: request parsing, canonical and metadata rendering, HTML escaping, cache behaviour.
- The client: script injection through feed content, storage handling, share-link parsing, and navigation or history handling.
- Repository and workflow configuration: secrets in history, dependency and CI integrity.

## What is not in scope

- Headlines, excerpts, images or availability of publisher content. Those come from third parties and are attributed, not hosted.
- Rate limits, quotas or outage behaviour of Vercel, rss2json, NewsAPI, TheNewsAPI or any publisher.
- Reports that require a compromised browser profile, an already-installed malicious extension, or physical access to a device.

## Known limitations

Containment removed malicious repository files and disabled hostile remote workflows, but historical device and credential exposure from that incident is **not resolved**. Treat any credential that was present on an affected machine as exposed. See [docs/SECURITY.md](../docs/SECURITY.md) for the record and [docs/THREAT_MODEL.md](../docs/THREAT_MODEL.md) for the tested boundaries.

This project is maintained on a best-effort basis and does not promise a response time or a bounty.
