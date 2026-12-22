# ONE OF A KIND FASHION — Web

Storefront and admin panel for ONE OF A KIND FASHION. The backend API is in the separate `oneofakindfashion-api` repository.

## Setup

1. Copy `.env.example` to `.env` and set `NEXT_PUBLIC_API_BASE_URL` to the API address.
2. Install dependencies:

```bash
npm install
```

3. Start the storefront:

```bash
npm run dev
```

The storefront runs at `http://localhost:3000`.

4. Start the admin panel in another terminal:

```bash
npm run dev:admin
```

The admin panel runs at `http://localhost:3002/admin`.

The shared types and validation used by the web app are in `packages/shared`.
