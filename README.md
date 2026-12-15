# Fly Store server starter

This repository is a small, dependency-free Node.js starter for the Fly Store Instagram messaging service. It is not a production-ready SaaS yet.

## What it provides

- `GET /healthz` for hosting health checks.
- `GET /webhooks/instagram` for Meta webhook verification.
- `POST /webhooks/instagram` with HMAC signature verification.
- Optional AI-generated replies, disabled unless `AUTO_REPLY_ENABLED=true`.
- AI replies are disabled when no product catalog is configured. The assistant is instructed not to invent product details or store policies.

## Deploying on Render

Create a **Web Service** from this repository. Render detects Node automatically; use:

- Build command: `npm install`
- Start command: `npm start`
- Health check path: `/healthz`

Set secrets in Render's environment settings, never in source control:

- `META_VERIFY_TOKEN`: a private random string that you also enter in Meta Webhooks.
- `META_APP_SECRET`: Meta app secret, used to validate webhook signatures.
- `INSTAGRAM_ACCESS_TOKEN`: token for the business Instagram account.
- `INSTAGRAM_ACCOUNT_ID`: Instagram professional account ID.
- `OPENAI_API_KEY`: optional AI provider key.
- `STORE_CATALOG`: optional JSON array of accurate product facts.
- `AUTO_REPLY_ENABLED`: keep `false` until test events, account permissions, catalog, and replies are verified.

Webhook callback URL: `https://YOUR-RENDER-SERVICE.onrender.com/webhooks/instagram`

## Important limitations

- This starter does not implement Instagram OAuth, account onboarding, a database, a human handoff inbox, billing, or durable duplicate-event tracking.
- The in-memory duplicate-event cache is lost on restart.
- Meta app review and the correct Instagram API product, permissions, webhook subscriptions, and token flow must be completed for real customer accounts.
- Do not use this starter for real customer messages until those limitations are addressed and the integration is tested with a dedicated account.
