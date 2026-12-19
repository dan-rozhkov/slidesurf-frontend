# CLAUDE.md

SlideSurf frontend: SPA for AI-generating and editing presentations. The API server is `../slidesurf-backend`. Default UI/content language is Russian (`ru`).

## Working here

- There is no lint script and no unit-test runner; type-checking (`npx tsc -b` or `npm run build`) is the safety net.
- `npx playwright test` runs e2e headed (`headless: false`) against `http://localhost:5173` and starts `npm run dev` itself.
- The dev server proxies `/api` to `VITE_API_BASE_URL` (default `http://localhost:3001`). See `.env.example` for `VITE_*` vars.

## Conventions

- All HTTP goes through `src/api/*` on top of `src/api/client.ts`, which sends cookies and a `Bearer` token from `localStorage["better-auth-token"]`.
- Prefer extending a hook in `src/lib/hooks/` over inlining logic in components.
- A new editor element is a TipTap node in `src/lib/nodes/`: a `*.ts` schema plus a `*-view.tsx` NodeView, registered with the editor.
- i18n: author new strings in `ru` and add keys to every locale in `src/lib/locales/`.

## Couplings that break silently

- `src/types.ts` mirrors the backend's `../slidesurf-backend/src/shared/` types and Zod schemas. When a generation request/response shape changes, update both sides.
- `SlidesTemplates` mirrors the backend's slide templates and prompt output.
- Subscription limits are enforced by the backend and mirrored in `src/lib/subscription-limits.ts` / `subscription-utils.ts`; change both.
