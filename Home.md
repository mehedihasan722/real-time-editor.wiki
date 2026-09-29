# Flowboard development setup

Flowboard is a Turborepo. The Next.js application and its local environment file live in `apps/web`.

## Required services

Configure these values in `apps/web/.env.local`:

```env
NEXT_PUBLIC_CONVEX_URL=
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
LIVEBLOCKS_SECRET_KEY=
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_SIGN_IN_FALLBACK_REDIRECT_URL=/
NEXT_PUBLIC_CLERK_SIGN_UP_FALLBACK_REDIRECT_URL=/
```

The Clerk publishable and secret keys must come from the same Clerk application. Activate Clerk's Convex integration for the development instance so its normal session token includes the `aud: "convex"` claim.

From `apps/web`, store Clerk's Frontend API URL on the Convex deployment and push the functions:

```powershell
npx convex env set CLERK_FRONTEND_API_URL https://your-instance.clerk.accounts.dev
npx convex dev --once
```

`apps/web/convex/auth.config.js` reads this environment variable, which keeps the issuer configuration consistent across deployments.

## Start and verify

From the repository root:

```powershell
npm run dev
npm run typecheck
npm run lint
npm run build
node --test apps/web/tests/public-env.test.cjs
```

Open `http://localhost:3000/sign-in`. Clerk development instances may first redirect through their account-domain handshake and then return to the local sign-in page.

## Troubleshooting

- `No address provided to ConvexReactClient`: run `npx convex dev` from `apps/web` and restart Next.js.
- Setup screen with HTTP 503: one or more required service variables are empty or invalid.
- Protected pages return 404 or cannot sign in: confirm the Clerk keys belong to the same application and that `/sign-in` and `/sign-up` are configured as public routes.
- Convex queries remain unauthenticated after Clerk sign-in: confirm the Clerk Convex integration is enabled, verify `CLERK_FRONTEND_API_URL` with `npx convex env get CLERK_FRONTEND_API_URL`, then deploy with `npx convex dev --once`.
