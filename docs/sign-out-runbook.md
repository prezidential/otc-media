# Sign-out

`POST /api/auth/sign-out` ends the Supabase Auth session for the current browser. It is the route behind **Sign out** in the Studio sidebar and on `/onboarding`.

Handler: `app/api/auth/sign-out/route.ts`. Callers: `app/components/studio-app-shell.tsx` and `app/onboarding/page.tsx`.

This is separate from `GET /api/auth/callback` (session create) and from LinkedIn publishing OAuth (`/api/auth/linkedin/*`).

## Middleware

`/api/auth` is in `PUBLIC_PATH_PREFIXES`. A request to this path is not redirected to `/sign-in` or `/onboarding`. Middleware still builds the Supabase session client and calls `getUser()` before that public return.

The same prefix is on the onboarding allowlist. The public return happens first, so the membership lookup does not run for this path.

A cookieless `POST` reaches the handler. A cookieless `GET /api/me` is **307** to `/sign-in?next=%2Fapi%2Fme`.

Only `POST` is exported. `GET` and `PUT` return **405**.

## Handler

```ts
const supabase = await supabaseUser();
await supabase.auth.signOut();
return NextResponse.json({ ok: true });
```

The handler does not call `requireWorkspace()`, does not read the request body, and does not read the `signOut()` result. When `signOut()` resolves, the response is **200** `{ "ok": true }`. A throw from `supabaseUser()` or `signOut()` is uncaught.

`supabase.auth.signOut()` with no argument uses scope `global` (`@supabase/auth-js` 2.103.3). When a session access token is present, the library `POST`s `{SUPABASE_URL}/auth/v1/logout?scope=global`. Status 401, 403, and 404 from that logout call are ignored. Any other logout error is returned to the caller and the local session is left in place. The route still answers `{ "ok": true }`.

When there is no access token, the library skips the logout request and removes the local session keys. A cookieless `POST` on a running dev server returned **200** `{ "ok": true }` and sent no `Set-Cookie` header.

Session cookies are written by the `supabaseUser()` cookie adapter (`lib/supabase/server.ts`). That adapter swallows `cookies().set` failures. `@supabase/ssr` 0.10.2 default cookie options are `path: "/"`, `sameSite: "lax"`, `httpOnly: false`. The handler has no CSRF token check.

## `cs_active_workspace` stays

The handler never reads or clears `cs_active_workspace`. A `POST` that sent only that cookie still returned **200** `{ "ok": true }` and did not emit `Set-Cookie`.

After sign-out the cookie remains until it expires (`maxAge` 365 days on the routes that set it) or a later write replaces it. The next signed-in request uses it only when that workspace id is in the new user's membership list (`GET /api/me` and `getWorkspaceContext()`). A different user on the same browser falls back to their earliest membership when the leftover id is not theirs.

## Callers

`AppShell` (`app/components/app-shell.tsx`) skips the Studio chrome on `/sign-in`, `/sign-up`, and `/onboarding`. Those pages do not use the sidebar button.

| Caller | Sequence | Response handling |
|---|---|---|
| Studio sidebar **Sign out** | `fetch("/api/auth/sign-out", { method: "POST" })`, then `window.location.assign("/sign-in")` | Does not read status or body. Same-origin `fetch` sends cookies. A network throw skips the navigation. An HTTP error still navigates. |
| `/onboarding` **Sign out** | Same `POST`, then `supabaseBrowser.auth.signOut()`, then `router.replace("/sign-in")` | Does not read status or body. The browser client (`lib/supabase/browser.ts`) stores the session in cookies, so the second `signOut()` is a second global logout against the same cookie jar. A throw on the `fetch` skips both later steps. |

The sidebar button renders only when `GET /api/me` has populated `me.user`. `/onboarding` shows **Sign out** on every step. The onboarding page also sends a signed-out visitor to `/sign-in?next=/onboarding` after `supabaseBrowser.auth.getUser()`.

`/sign-in` does not bounce an already signed-in user. If cookies remain after a failed library logout, the assign to `/sign-in` still succeeds and a later visit to a protected path can still see the session.

## Examples

Cookieless `POST` (handler runs; expect **200**):

```bash
curl -sS -D - -X POST http://localhost:3000/api/auth/sign-out
```

```json
{ "ok": true }
```

`GET` (expect **405**):

```bash
curl -sS -D - -o /dev/null http://localhost:3000/api/auth/sign-out
```

With the Supabase session cookie:

```bash
curl -sS -X POST http://localhost:3000/api/auth/sign-out \
  -b "<session cookies>"
```

`{ "ok": true }` means the handler finished. It does not prove the logout request succeeded or that session cookies were cleared. Confirm with a follow-up request to a protected path.

## Troubleshooting

- **200 `{ "ok": true }` with no session.** Expected. The path is public, and the handler does not require a user.
- **Still signed in after Sign out.** The route ignores the `signOut()` result. A logout error other than 401, 403, or 404 leaves the local session in place. The Studio caller still navigates to `/sign-in`.
- **Workspace name from the previous session after the next sign-in.** `cs_active_workspace` was not cleared. `GET /api/me` keeps it when the new user belongs to that workspace.
- **405.** The request was not `POST`.
- **Sidebar has no Sign out.** The shell shows the button only after `GET /api/me` returns a `user`. `/onboarding` has its own button.
- **No route test in the repo.** This page is the handler, `middleware.ts` (`/api/auth` public prefix), both callers, `lib/supabase/server.ts`, and `@supabase/auth-js` `signOut`.
