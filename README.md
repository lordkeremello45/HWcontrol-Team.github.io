# HWcontrol Team

Official team and project-discovery website for HWcontrol Team. This repository contains the public-facing Astro site; the desktop and Android applications live in separate repositories.

## Live destinations

- Team website: https://lordkeremello45.github.io/HWcontrol-Team.github.io/
- About HWcontrol Team: https://lordkeremello45.github.io/HWcontrol-Team.github.io/about/
- Project directory: https://lordkeremello45.github.io/HWcontrol-Team.github.io/projects/
- Desktop product overview: https://lordkeremello45.github.io/HWcontrol-Team.github.io/product/
- Getting started: https://lordkeremello45.github.io/HWcontrol-Team.github.io/getting-started/
- Testing and contributions: https://lordkeremello45.github.io/HWcontrol-Team.github.io/contribute/
- Privacy: https://lordkeremello45.github.io/HWcontrol-Team.github.io/privacy/
- Security: https://lordkeremello45.github.io/HWcontrol-Team.github.io/security/
- Desktop source: https://github.com/lordkeremello45/HWcontrol2.0
- Android companion source: https://github.com/lordkeremello45/HWcontrol2.0-Mobile
- Reddit community: https://www.reddit.com/r/HWcontrol2_0Community/
- Team contact: hwcontrolteam@outlook.com

## Purpose

The website introduces HWcontrol Team separately from its products, documents the desktop and mobile projects independently, and helps users understand actual implementation status, release availability, security boundaries and contribution paths.

## Principles

- Security-first engineering and explicit hardware capability reporting.
- Local-first application behavior and no intentional unnecessary telemetry.
- Accurate beta/foundation status, package availability and signing claims.
- Accessible, responsive pages with useful technical documentation.
- Organic discovery through search-friendly content, open documentation and real contributions; no bought engagement or fabricated endorsements.

## Project status

- **HWcontrol2.0 desktop:** Beta. Hardware telemetry depends on OS and driver interfaces. Current implementation documentation identifies validated Linux PWM channels as the only available fan-write path; Windows and macOS fan writes are unavailable.
- **HWcontrol2.0 Mobile:** foundation scaffold. Pairing, authenticated transport, live telemetry, Android packaging and release automation are not implemented yet. The intended companion is read-only and must not control hardware.

The project pages distinguish implementation in source from physical hardware validation and release verification.

## Development

Requirements: Node.js 24 and npm.

From the repository root:

- Install dependencies: `npm install`
- Build static pages: `npm run build`
- Check expected routes, metadata, internal links, robots.txt and sitemap.xml: `npm run check:site`
- Preview the built site: `npm run preview`

The GitHub Pages workflow runs build and site checks for pull requests and deploys only from the main branch. Verify the associated GitHub Actions run before merging.

## Discovery plan

See [docs/ORGANIC-DISCOVERY.md](docs/ORGANIC-DISCOVERY.md) for the social-media-free plan, catalog-submission readiness and privacy-conscious measurement. Search Console configuration, external catalog acceptance and independent adoption are not claimed as complete.

## License

AGPL-3.0-only. See [LICENSE](LICENSE).
