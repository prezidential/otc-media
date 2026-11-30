# Active Workspace Cookie

`POST /api/workspaces/active` sets the `cs_active_workspace` cookie to a workspace the signed-in user belongs to. `requireWorkspace()` and `GET /api/me` read that cookie when they pick a workspace for the request. No Studio screen calls this route.

Handler: `app/api/workspaces/active/route.ts`. The cookie name is `ACTIVE_WORKSPACE_COOKIE` in `lib/auth/session.ts`.

## What does not call it

`app/components/studio-app-shell.tsx` loads `GET /api/me` and renders the active workspace `name` and `role`. It has no control that posts here.

`getWorkspaceContext()` reads `cs_active_workspace`. When the cookie is missing or not in the caller's membership list, it uses the earliest `workspace_members` row for that request and returns. It does not write the cookie and it does not call this route. `lib/auth/session.ts` does not define `getActiveWorkspaceId` or `setActiveWorkspaceId`.

Two other handlers set the same cookie, with the same options, on their own success paths: `POST /api/workspaces` (create) and `GET /api/workspaces/invites/[token]` (accept). Those flows are documented with onboarding and invites.

## Auth gate

The path is not in the middleware public list (`middleware.ts`). A request with no session is **307** to `/sign-in?next=/api/workspaces/active`. `next` is the path plus the original query string (`/api/workspaces/active?x=1` when one was sent). `NextResponse.redirect` is called with only the URL, which is status **307** on Next.js 16.2.1.

The handler's **401** `{ "error": "Not authenticated" }` does not run on that request. A cookieless `curl` stops on the redirect. `curl -L` follows it and receives the sign-in page.

`/api/workspaces` is on the onboarding allowlist. The check is `pathname === "/api/workspaces"` or `pathname.startsWith("/api/workspaces/")`, so `/api/workspaces/active` is included. A signed-in user with zero memberships is not sent to `/onboarding` for this path. The handler runs. A failed `workspace_members` read in middleware does not apply here, because the allowlist skips that lookup.

## Status codes

Body is JSON `{ "workspaceId": "<string>" }`. Only `POST` is implemented.

| Condition | Status | Body |
|---|---|---|
| No session (middleware) | **307** | Location `/sign-in?next=...` |
| Body is not JSON | **400** | `{ "error": "Invalid JSON" }` |
| `workspaceId` missing, null, or blank after trim | **400** | `{ "error": "workspaceId required" }` |
| `workspace_members` query error | **500** | `{ "error": "<Postgrest message>" }` |
| No matching membership row | **403** | `{ "error": "Not a member of that workspace" }` |
| Membership row exists | **200** | `{ "ok": true, "workspaceId": "<trimmed id>" }` |

A non-string `workspaceId` (a number or object) is not caught by `?? ""`. Calling `.trim()` throws before the blank check, and the route does not catch it.

Zero memberships use the same **403** as a member naming a workspace they do not belong to. The route does not call `requireWorkspace()`, so it does not return that helper's `No workspaces` message.

The lookup is `supabaseUser()`, then `workspace_members` filtered with `.eq("workspace_id", workspaceId)`, `.eq("user_id", user id)`, and `.maybeSingle()`. RLS policy `workspace_members_self_read` is `user_id = auth.uid()`. No visible row and no Postgrest error becomes **403**. Any Postgrest `error` becomes **500**. The `workspace_id` column is `uuid`; a string Postgres rejects is a query error, not a **400**. Role is not read. `owner`, `editor`, and `viewer` all succeed.

## Cookie on success

| Option | Value |
|---|---|
| name | `cs_active_workspace` |
| value | trimmed `workspaceId` |
| `httpOnly` | `true` |
| `sameSite` | `"lax"` |
| `path` | `"/"` |
| `maxAge` | `60 * 60 * 24 * 365` (365 days) |

The handler does not pass `secure`. The JSON body and `Set-Cookie` are the same response. Calling the route again for the same id returns **200** and sets the cookie again.

## Example

Cookieless (expect **307**):

```bash
curl -sS -D - -o /dev/null -X POST http://localhost:3000/api/workspaces/active \
  -H "Content-Type: application/json" \
  -d '{"workspaceId":"00000000-0000-4000-8000-000000000001"}'
```

With the Supabase session cookie:

```bash
curl -sS -X POST http://localhost:3000/api/workspaces/active \
  -H "Content-Type: application/json" \
  -b "<session cookies>" \
  -d '{"workspaceId":"<workspace uuid>"}'
```

```json
{ "ok": true, "workspaceId": "<workspace uuid>" }
```

## Troubleshooting

- **307 or sign-in HTML.** The session cookie was not sent. The **401** branch did not run.
- **403 `Not a member of that workspace`.** No `workspace_members` row for this user and id. That includes a signed-in user who has not created or joined a workspace.
- **500 with a Postgres/Postgrest message.** The query failed. A non-uuid `workspaceId` takes this path. The route does not validate the id before the query.
- **Sidebar still shows the previous name.** The shell does not call this route. It shows what `GET /api/me` resolved from the cookie on that request. Reload after a successful POST. `getWorkspaceContext()` will not write the cookie on its own when the cookie is missing.
- **No route test in the repo.** This page is the handler, `middleware.ts` allowlist, `lib/auth/session.ts`, and `app/components/studio-app-shell.tsx`.
