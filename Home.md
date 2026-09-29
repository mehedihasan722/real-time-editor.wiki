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

## Board workspace controls

- Flowboard Assist opens automatically on a blank board. Its Zod-validated prompt becomes the workspace heading and a goal note, while keyword routing selects roadmap, flowchart, research, or ideation planning content. Suggestions use the same editable Liveblocks workflow.
- Use the left toolbar to select, write, add sticky notes, create rectangles or ellipses, draw, and undo or redo changes. Sticky notes use a FigJam-inspired layout with roomy editable text, creator attribution, resize handles, and a dark selection toolbar.
- Choose the plus button at the bottom of the creation toolbar to open Formats & Flows. Prototype, Diagram, Table, Timeline, Kanban, Doc, Slides, Activities, Talktrack, and Flows each insert editable Liveblocks layers at the center of the current view.
- Diagram & Shapes opens a searchable library of editable SVG shapes. Manage shapes enables or hides Basic, Flowchart, Connector, Callout, UML, ERD, and AWS collections; the selection is validated with Zod and saved in the browser.
- The expanded diagram catalog includes AWS, UML, VMware, Azure, BPMN, Salesforce, Value Stream Mapping, Data Flow, Google Cloud, Cisco, ERD, and Kubernetes collections. Each section starts with a compact preview; selecting `+N shapes` reveals exactly N insertable shapes for that pack.
- The drawing palette provides pen, translucent marker, pressure-styled drawing, and a path eraser. Choose a 4, 8, or 16 pixel width; the selected tool and width are stored with each collaborative path.
- The drawing color button opens a live width slider, preset swatches, and a custom color picker. FigJam-inspired notes persist typeface, text size, bold, strike, list, and link formatting for all collaborators.
- Shapes & Lines inserts connectors and geometric shapes; Frames inserts document, aspect-ratio, and device canvases; Stickers inserts searchable, movable, and resizable offline emoji artwork.
- The plus button opens a searchable Tools and Marketplace catalog whose supported rows route to real templates, creation modes, and specialized sidebars.
- Settings provides Light, Dark, and System appearance modes plus persistent canvas grid, high-contrast, and reduced-motion preferences. Theme and canvas settings apply to dashboards, dialogs, board chrome, skeletons, and diagram libraries.
- The star in the board header toggles the current user's favourite state through Convex. The result updates reactively and appears under Favourite boards for the selected organization.
- Scroll or use a trackpad to pan. Hold Ctrl/Cmd while scrolling, use `+` and `-`, or use the lower-right controls to zoom from 25% to 200%. The focus control resets the view to 100%.
- Share copies the current board URL. Teammates must belong to the board's Clerk organization before Liveblocks grants room access.
- The loading screen mirrors the final board chrome with accessible shimmer placeholders and respects reduced-motion preferences.

## Troubleshooting

- `No address provided to ConvexReactClient`: run `npx convex dev` from `apps/web` and restart Next.js.
- Setup screen with HTTP 503: one or more required service variables are empty or invalid.
- Protected pages return 404 or cannot sign in: confirm the Clerk keys belong to the same application and that `/sign-in` and `/sign-up` are configured as public routes.
- Convex queries remain unauthenticated after Clerk sign-in: confirm the Clerk Convex integration is enabled, verify `CLERK_FRONTEND_API_URL` with `npx convex env get CLERK_FRONTEND_API_URL`, then deploy with `npx convex dev --once`.
- `Cannot find module './<chunk>.js'` from `.next`: stop the development server, remove only `apps/web/.next`, and restart. Do not run `next build` concurrently with `next dev` because both use the generated `.next` directory.
