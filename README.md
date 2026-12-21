<div align="center">

# Antigravity Quota Tracker

**A local dashboard for monitoring AI model quota across accounts**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
[![MIT license](https://img.shields.io/badge/License-MIT-16A34A?style=flat-square)](LICENSE)

</div>

---

## Overview

AI-assisted development may involve multiple models and accounts, each with different quota limits and reset schedules. This project brings quota information into a single local dashboard, with account-level status, model usage indicators, reset countdowns and activity logs.

## Highlights

| Feature | Purpose |
| --- | --- |
| Account overview | Identify available, low-quota and exhausted accounts |
| Model-level cards | Compare reported quota and estimated usage |
| Reset countdown | Display the time until a reported reset |
| Activity stream | Inspect sync and quota events |
| Demo mode | Preview the dashboard using mock data when the server is unavailable |

## Architecture

```mermaid
flowchart LR
 A[IDE quota information] --> B[TypeScript extension]
 B --> C[Local Node.js REST API]
 C --> D[React dashboard]
 C --> E[Local snapshot storage]
 F[Demo data] -. fallback .-> D
```

| Component | Technology | Responsibility |
| --- | --- | --- |
| IDE extension | TypeScript | Collects and sends authorized local quota snapshots |
| API server | Node.js | Receives and serves data on the local machine |
| Dashboard | React, Vite, Tailwind | Displays account and model status |

## Quick start

Prerequisites: Node.js 18 or later and a compatible Antigravity IDE installation.

```bash
git clone https://github.com/Mohit-Jain-God/AI_IDE_Token_traker.git
cd AI_IDE_Token_traker
node server/server.js
```

Dashboard: [http://127.0.0.1:9876](http://127.0.0.1:9876)

To build the extension from source:

```bash
cd extension
npm install
npm run compile
npm run package
```

Install the generated VSIX through the IDE's extension manager if it is compatible with your environment.

To run the React development dashboard, from the repository root:

```bash
npm install
npm run dev
```

## Server API

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/` | Dashboard |
| GET | `/api/accounts` | Current account snapshot |
| POST | `/api/snapshot` | Accepts a quota snapshot from the extension |
| GET | `/api/health` | Health check |

## Configuration

The extension configuration includes a local server URL, sync interval, optional account labels and a log monitoring option. Configure only accounts you own or are authorized to use.

## Data quality and limitations

- Displayed quota depends on information exposed by the IDE and may change between versions.
- Usage counts derived from quota fractions are estimates rather than independently measured token totals.
- Demo data is simulated and must not be interpreted as real account usage.
- The dashboard is designed for local use; review its configuration before exposing the local server to other devices.
- Model availability and extension compatibility depend on the installed IDE version.
- This is an independent project, not an official Google or Antigravity product.

## Roadmap

- Historical quota trends and persistent storage
- Improved account status and stale-data indicators
- Compatibility testing and extension packaging improvements
- Better error reporting and dashboard accessibility

## License

MIT — see [LICENSE](LICENSE).
