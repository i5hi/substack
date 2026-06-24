# Architecture

High-level shape of the substack clone. Nothing here is final — it's the starting point.

## Overview

A standard web application: a server-rendered (or API + SPA) web app backed by a relational database, plus an email-sending pipeline for delivering posts to subscribers.

```
┌──────────┐     ┌─────────────┐     ┌────────────┐
│  Browser │ ──▶ │  Web app /  │ ──▶ │  Database  │
│ (reader/ │     │  API server │     │ (Postgres) │
│  writer) │ ◀── │             │ ◀── │            │
└──────────┘     └──────┬──────┘     └────────────┘
                        │
                        ▼
                 ┌─────────────┐
                 │ Email sender│  (new-post delivery to subscribers)
                 │  (queue +   │
                 │  provider)  │
                 └─────────────┘
```

## Components

- **Web / API server** — handles auth, publication & post CRUD, rendering public pages, and subscribe/unsubscribe.
- **Database** — relational store (Postgres) for users, publications, posts, and subscriptions.
- **Email pipeline** — when a post is published, enqueue a job that sends it to each subscriber via an email provider (e.g. Postmark / Resend / SES).
- **Background worker** — processes the send queue so publishing doesn't block on email delivery.

## Stack (proposed — to be decided)

These are defaults to start from, not commitments:

- **Backend:** TBD (e.g. Node/TypeScript, or Rust, or Python)
- **Database:** PostgreSQL
- **Email:** a transactional provider with good deliverability
- **Frontend:** server-rendered templates for MVP; consider a SPA later

See [`ROADMAP.md`](ROADMAP.md) for the build order and [`DATA_MODEL.md`](DATA_MODEL.md) for the entities.
