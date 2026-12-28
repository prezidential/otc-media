# Email + password sign-in and sign-up

`/sign-in` and `/sign-up` are the email + password pages. Both are client components. They talk to Supabase Auth through `supabaseBrowser` (`lib/supabase/browser.ts`), which stores the session in cookies so middleware and server clients can read it.

Pages: `app/sign-in/page.tsx`, `app/sign-up/page.tsx`.

This is separate from:

- Google / LinkedIn-as-auth (`lib/auth/oauth.ts` → `GET /api/auth/callback`). Operator setup is `docs/m2-oauth-runbook.md`.
- Sign-out (`POST /api/auth/sign-out`).
- LinkedIn publishing OAuth (`/api/auth/linkedin/*`).

`AppShell` (`app/components/app-shell.tsx`) skips the Studio chrome on `/sign-in`, `/sign-up`, and `/onboarding`.

## Middleware

`/sign-in` and `/sign-up` are in `PUBLIC_PATH_PREFIXES` (`middleware.ts`). A request to either path is not redirected to `/sign-in` or `/onboarding`. Middleware still builds the Supabase session client and calls `getUser()` before that public return.

A signed-in visitor can open either page. Neither page checks for an existing session or bounces the visitor onward.

Unauthenticated traffic to a protected path is redirected to `/sign-in`. The `next` query value is `pathname + search` of the original request. `NextResponse.redirect` with one argument uses status **307** (Next.js 16.2.1).

`/` is a protected path. `app/page.tsx` then `redirect("/dashboard")`. After a default sign-in to `/`, a user with a workspace membership lands on `/dashboard`. A signed-in user with zero memberships is sent to `/onboarding` (middleware clears the query string on that hop).

## `next` query

| Page | Missing or empty `next` | Present `next` |
|---|---|---|
| `/sign-in` | `/` | used as-is |
| `/sign-up` | `/onboarding` | used as-is |

Neither page checks that `next` is a same-origin path. After a successful password submit, the page calls `router.replace(next)` and `router.refresh()`.

Next.js 16.2.1 `router.replace` resolves `next` against the current location. When the resolved origin differs from `window.location.origin`, the App Router treats it as external and finishes with `location.replace`. A `javascript:` href is blocked by the router.

OAuth buttons pass the same `next` into `signInWithProvider`. That helper puts `next` on the `/api/auth/callback` redirect URL. The callback handler is a separate route.

### Cross-links that drop `next`

| Control | Destination |
|---|---|
| Sign-in **Create an account** | `/sign-up` when `next` is `/`; otherwise `/sign-up?next=` plus `encodeURIComponent(next)` |
| Sign-up **Sign in** | `/sign-in` with no `next` |
| Sign-up confirm-inbox **Back to sign in** | `/sign-in` with no `next` |

A visitor who arrived at `/sign-in?next=/issues` and then opens **Create an account** keeps `/issues`. The reverse link from `/sign-up` does not.

Onboarding sends a signed-out visitor to `/sign-in?next=/onboarding` after `supabaseBrowser.auth.getUser()`. Studio **Sign out** assigns `/sign-in` with no `next`.

## Sign-in form

Submit calls `supabaseBrowser.auth.signInWithPassword({ email, password })`. The email input is `type="email"` and `required`. The password input is `type="password"`, `required`, `autoComplete="current-password"`, and has no `minLength`.

On a Supabase error, the page shows `err.message` and stays put. On success it replaces to `next`. A thrown non-Auth error shows `e.message`, or `Sign in failed — check your connection and try again.` `loading` is cleared in `finally`. The submit button reads **Signing in…** while the request is in flight. OAuth buttons and the submit button disable each other.

The page does not read an `error` query param. `GET /api/auth/callback` can redirect here with `?error=…`; the form still renders with an empty error banner until the visitor submits.

There is no **Forgot password** control.

## Sign-up form

Submit calls `supabaseBrowser.auth.signUp({ email, password })` with no `options`. The page does not set `emailRedirectTo`. `@supabase/auth-js` 2.103.3 then omits `redirectTo` on `POST {SUPABASE_URL}/signup`. The confirmation link destination is the Supabase project's Site URL / redirect allow-list, not a value chosen by this page.

The password input is `required`, `autoComplete="new-password"`, and `minLength={8}`. That HTML constraint is the only client-side length check. Supabase project password policy can still reject the request.

On a Supabase error, the page shows `err.message`. `setLoading(false)` runs after the `await`. The submit path has no `try` / `catch`. A throw leaves the button on **Creating account…**.

When `signUp` returns no `session`, the page swaps to the confirm-inbox view: `Check your inbox to confirm <email>.` plus **Back to sign in** → `/sign-in`. That happens when the project requires email confirmation. When a session is returned, the page `router.replace(next)` (default `/onboarding`).

OAuth on this page uses the same `next` default (`/onboarding` when the query is absent). A failed OAuth start shows `e.message`, or `Sign up failed — try again.`

## Session cookies

`createBrowserClient` (`@supabase/ssr` 0.10.2) uses `flowType: "pkce"`, `persistSession: true`, and default cookie options `path: "/"`, `sameSite: "lax"`, `httpOnly: false`, `maxAge` 400 days. `lib/supabase/browser.ts` does not override those options.

Password sign-in does not call `/api/auth/callback`. The browser client writes the session cookies itself.

## What is not in the app

Repo search finds no `resetPasswordForEmail`, `updateUser` password change, forgot-password page, or magic-link (`signInWithOtp`) caller. Spec language that lists password reset as a shipped Auth feature does not match this tree. Recovery, if needed, is a Supabase dashboard / email-template operation outside these pages.

The callback file comment mentions magic-link flows. No page starts one.

## Examples

Open the public pages (no session required):

```bash
curl -sS -o /dev/null -w "%{http_code}\n" http://localhost:3000/sign-in
curl -sS -o /dev/null -w "%{http_code}\n" http://localhost:3000/sign-up
```

Expect **200**. The HTML includes the email and password inputs.

A cookieless visit to a protected path:

```bash
curl -sS -D - -o /dev/null http://localhost:3000/issues
```

Expect **307** and `Location` pointing at `/sign-in?next=%2Fissues`.

Password submit is a browser call to Supabase, not a Cornerstone API route. There is no `curl` equivalent that creates the app session without the publishable key and the Auth cookie write.

## Troubleshooting

- **Stuck on `/sign-in` after a correct password.** `lib/supabase/browser.ts` must use `createBrowserClient` from `@supabase/ssr`. A plain `@supabase/supabase-js` client would store the session where middleware cannot see it, and the next protected navigation would bounce back to `/sign-in`.
- **Sign-up shows “Check your inbox”.** The project has email confirmation enabled, so `signUp` returned no session. Confirm, then open `/sign-in`. The confirm-inbox link does not preserve `next`.
- **New account lands on `/onboarding`.** That is the sign-up default when `next` is absent. Sign-in defaults to `/`, which then redirects to `/dashboard` when the user already has a membership.
- **Deep link lost after switching from sign-up to sign-in.** The sign-up **Sign in** link is `/sign-in` with no query.
- **Callback failure is silent on the form.** `/sign-in?error=…` is not rendered. Read the query string.
- **No reset email from the app.** There is no password-reset UI or `resetPasswordForEmail` caller.
- **OAuth buttons stay on “Redirecting…”.** `signInWithProvider` assigns `window.location` on success. The page clears `oauthLoading` only in the `catch` path.
- **Public smoke test.** `e2e/sign-in.public.spec.ts` asserts the email and password inputs on `/sign-in`. Authenticated e2e (`e2e/helpers/auth.ts`) fills that same form. There is no unit test for either page.
