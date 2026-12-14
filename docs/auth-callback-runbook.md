# Auth code callback

`GET /api/auth/callback` exchanges a Supabase Auth `code` for a session cookie and redirects. It is the return URL for **Continue with Google** and **Continue with LinkedIn** on `/sign-in` and `/sign-up`.

Handler: `app/api/auth/callback/route.ts`. Caller: `signInWithProvider()` in `lib/auth/oauth.ts`, used by `app/sign-in/page.tsx` and `app/sign-up/page.tsx`.

Provider setup (dashboard redirect URLs, Google, LinkedIn OIDC) stays in `docs/m2-oauth-runbook.md`. This page is the handler contract.

## What uses this route

`signInWithProvider` builds `redirectTo` as `{window.location.origin}/api/auth/callback` and, when `next` is non-empty, adds that value as a query parameter. It then calls `supabase.auth.signInWithOAuth` with provider `google` or `linkedin_oidc` and scopes `openid email profile`. It throws if `window` is missing; both pages are client components.

| Page | `next` passed into the OAuth start |
|---|---|
| `/sign-in` | `?next=` from the page, or `/` |
| `/sign-up` | `?next=` from the page, or `/onboarding` |

`/` is non-empty, so both pages put `next` on the callback URL. Neither page checks that `next` is a same-origin path.

Email + password does not use this route. `/sign-in` calls `signInWithPassword` and then `router.replace(next)`. `/sign-up` calls `signUp` and, when a session already exists, `router.replace(next)`. The route comment says the same for email + password. That comment also names magic-link. No file in this repo calls `signInWithOtp`.

This is not M1 publishing OAuth (`/api/auth/linkedin/start` and `/api/auth/linkedin/callback`) and not the Beehiiv MCP callback.

## Middleware

`/api/auth` is in `PUBLIC_PATH_PREFIXES`. A request to this path is not redirected to `/sign-in` or `/onboarding`. Middleware still builds the Supabase session client and calls `getUser()` before that public return.

The same prefix is on the onboarding allowlist. The public return happens first, so the membership lookup does not run for this path.

Only `GET` is exported.

## Redirects

`next` is `url.searchParams.get("next") || "/"`. Null and `""` both become `/`.

| Condition | Status | Location |
|---|---|---|
| `code` missing or `""` | **307** | `{origin}/sign-in?error=missing_code` |
| `exchangeCodeForSession` returns an error | **307** | `{origin}/sign-in?error=` + `encodeURIComponent(error.message)` |
| Exchange succeeds | **307** | `new URL(next, origin)` |

Each redirect is `NextResponse.redirect` with only the URL. On Next.js 16.2.1 (`package-lock.json`), an omitted status is **307**.

The two failure locations are built from `url.origin`, so they stay on this host. The handler does not read `error` or `error_description`. A query string that has no `code` is always `missing_code`, even when an `error` parameter is present.

Success does not check the origin of `next`. `new URL(next, url.origin)` follows the WHATWG parser, so a `next` value that parser treats as an absolute URL leaves this origin. A `next` the constructor rejects throws before a redirect is returned. There is no JSON error body for that throw.

The handler calls `supabaseUser()` and `exchangeCodeForSession(code)`. It does not call `requireWorkspace()`, insert a workspace, or set `cs_active_workspace`. Session cookies are whatever `exchangeCodeForSession` writes through that client's cookie adapter. The browser client (`lib/supabase/browser.ts`) stores the session in cookies. A `code` presented without the cookies from the `signInWithOAuth` start on this browser fails the exchange and takes the error redirect.

`/sign-in` and `/sign-up` do not read `error` from the query string. The red banner on those pages is only for a throw inside the client submit or OAuth start. After a callback failure the form looks idle; the message is in the URL.

The destination of a successful redirect is a new request. Middleware then applies the normal gate. A user with zero `workspace_members` rows who lands on `/` is sent to `/onboarding`. `/onboarding` itself is allowed.

## Examples

No `code` (handler runs without a session; expect **307**):

```bash
curl -sS -D - -o /dev/null "http://localhost:3000/api/auth/callback"
```

`Location` is `http://localhost:3000/sign-in?error=missing_code`.

`/sign-in` preserves `next` on the create-account link when it is not `/`. `/sign-up`'s sign-in link is `/sign-in` with no `next`.

## Troubleshooting

- **307 to `/sign-in?error=missing_code`.** The callback had no `code`. A provider error query without `code` takes this same branch. The sign-in form does not render `error`.
- **307 to `/sign-in?error=<message>`.** `exchangeCodeForSession` failed. The message is URL-encoded. The form still does not render it. A `code` copied into `curl` or another browser usually fails here because the start cookies are absent.
- **Landed on the app origin at an unexpected path.** `next` came from the sign-in or sign-up query string. Sign-in defaults it to `/`. Sign-up defaults it to `/onboarding`.
- **Left the app origin after a successful provider login.** Success redirects to `new URL(next, origin)` with no same-origin check.
- **500 and no `{ error }` JSON.** `next` was present and `new URL` threw. The failure branches did not run.
- **Signed in, then sent to `/onboarding`.** The callback did not create a workspace. The next request hit the zero-membership gate.
- **Email + password never hits this URL.** That path uses `signInWithPassword` or `signUp` in the browser.
- **No route test in the repo.** This page is the handler, `middleware.ts` (`/api/auth` public prefix), `lib/auth/oauth.ts`, and the two pages.
