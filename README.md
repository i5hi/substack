# substack

A basic [Substack](https://substack.com) clone — a newsletter publishing platform where writers create publications, publish posts, and readers subscribe to receive them by email or read them on the web.

This repo is in early planning. The documents below describe what we're building before any code lands.

## What it is

An author-first newsletter platform. The core loop:

1. A **writer** creates a **publication** (their newsletter).
2. They write and publish **posts**.
3. **Readers** subscribe (free or paid) and receive new posts by email.
4. Posts are also readable on a public web page per publication.

## Core concepts

- **Publication** — a newsletter owned by a writer, with its own name, description, and subscriber list.
- **Post** — an article belonging to a publication. Can be a draft or published; free or paid-only.
- **Subscription** — a reader's relationship to a publication. Free or paid tier.
- **User** — can be a writer, a reader, or both.

## Planned MVP scope

- Auth (sign up / sign in)
- Create a publication
- Write, edit, and publish posts (markdown or rich text)
- Public publication page + individual post pages
- Email subscriptions (free)
- Send new posts to subscribers by email

## Out of scope (for now)

- Paid subscriptions / payments
- Comments & community features
- Mobile apps
- Recommendations / discovery feed

## Docs

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — high-level architecture and stack notes
- [`docs/DATA_MODEL.md`](docs/DATA_MODEL.md) — entities and relationships
- [`docs/ROADMAP.md`](docs/ROADMAP.md) — phased plan
