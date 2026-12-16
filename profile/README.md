# Clarix

**A disaster-relief command centre where organizations coordinate, donors give openly and an AI assistant helps, but people decide.**

Clarix is a final-year project (BSc Software Engineering) built around Malaysian monsoon floods. During an official event, people post what they need, relief organizations match those needs with their stock and volunteers, and donors give in USDC straight to the people and organizations they choose. Every change goes into an activity log whose fingerprint is anchored on Ethereum, so anyone can check that a record has not been altered.

An assistant called **Sirius** watches each event: background agents rank requests, flag duplicates, write briefings and suggest matches, and Sirius can prepare a change or offer the next step. Nothing happens until an authorized person approves it.

> Clarix is an academic simulation. It uses synthetic accounts and needs, Sepolia testnet and Transak staging, and is not used for real emergency operations or real money.

## Repositories

| Repository | What it is | Built with |
|---|---|---|
| [clarix-frontend](https://github.com/fyp-clarix/clarix-frontend) | The web app: public events and appeals, organization workspace, wallets, reports, the 3D relief map and the Sirius chat | Next.js, React, MapLibre, three.js |
| [clarix-backend](https://github.com/fyp-clarix/clarix-backend) | The API that owns every write and permission check: accounts, organizations, events, requests, allocation, missions, wallets, donations, notifications, reports and the agent routes | NestJS, Prisma, PostgreSQL, Redis, ethers |
| [clarix-agents](https://github.com/fyp-clarix/clarix-agents) | The multi-agent service: background agents, Sirius's copilot graph and its rule-based offers | Python, FastAPI, LangGraph, Claude |
| [clarix-contracts](https://github.com/fyp-clarix/clarix-contracts) | `ClarixAnchor`, which stores the Merkle root of each batch of the activity log on Sepolia | Solidity, Foundry |
| [clarix-deploy](https://github.com/fyp-clarix/clarix-deploy) | The Docker Compose stack for the EC2 host, with Caddy in front | Docker, Caddy, GitHub Actions |

## How it fits together

```
Browser ──► clarix-frontend ──► clarix-backend ──► PostgreSQL (Supabase)
                                   │   ▲               Redis (Upstash)
                                   │   │ approved calls only
                                   ▼   │
                              clarix-agents          Sepolia: ClarixAnchor, wallets
```

- **PostgreSQL is the source of truth.** The blockchain holds only activity-log fingerprints and wallet transfers, never personal data or delivery photos.
- **Agents never write directly.** Every change they suggest goes through the backend, under the approving person's permissions.
- **Permissions live in the backend.** The frontend only hides what a role cannot use.
