# Complete Onboarding Stamp

`PATCH /api/workspaces/:id/complete-onboarding` sets `workspaces.onboarding_completed_at` to the current time. Wizard step 4 is the only caller in this repo. The timestamp is not a route lock.

Handler: `app/api/workspaces/[id]/complete-onboarding/route.ts`. Column: `workspaces.onboarding_completed_at timestamptz` in `lib/supabase/schema-tenancy.sql` (nullable, no default).

## What the stamp does not do

Middleware (`middleware.ts`) sends signed-in users with **zero** `workspace_members` rows to `/onboarding`. It does not read `onboarding_completed_at`. After step 1 creates a membership, studio routes are reachable whether or not this PATCH has succeeded.

`GET /api/me` returns the column on each workspace object. `app/components/studio-app-shell.tsx` types `MeWorkspace` as `id`, `slug`, `name`, and `role`, and the sidebar renders `name` and `role` only. No page in this repo branches on the timestamp. The onboarding page does not read it, and a later visit still starts at step 1.

`POST /api/workspaces` inserts `{ slug, name }` and leaves the column null. The legacy backfill in `lib/supabase/schema-tenancy-backfill.sql` sets it to `now()` only on the insert of that default workspace (`ON CONFLICT (id) DO NOTHING` does not refresh an existing row).

## Auth gate

The path is not in the middleware public list. A request with no session is **307** to `/sign-in?next=<path><query>`. `next` is the path plus the original query string. `NextResponse.redirect` is called with only the URL. On Next.js 16.2.1 that status is **307** (`init` omitted → `307`).

The handler's **401** `{ "error": "Not authenticated" }` does not run on that request. A cookieless `curl` stops on the redirect. `curl -L` follows it.

`/api/workspaces` is on the onboarding allowlist. The check is `pathname === "/api/workspaces"` or `pathname.startsWith("/api/workspaces/")`, so this subpath is included. A signed-in user with zero memberships is not sent to `/onboarding` here. The handler runs. A failed `workspace_members` read in middleware does not apply, because the allowlist skips that lookup.

## Status codes

Only `PATCH` is exported. The handler ignores the request body (`_req` is unused). The workspace id is the path param, not `cs_active_workspace`. The route does not call `requireWorkspace()` and does not write a cookie.

| Condition | Status | Body |
|---|---|---|
| No session (middleware) | **307** | Location `/sign-in?next=...` |
| `id` param is falsy | **400** | `{ "error": "workspaceId required" }` |
| `getUser()` error or no user | **401** | `{ "error": "Not authenticated" }` |
| Update error with PostgREST `code === "42501"` | **403** | `{ "error": "<error.message>" }` |
| Any other update error | **500** | `{ "error": "<error.message>" }` |
| Update returns no row | **403** | `{ "error": "Workspace not found or not permitted" }` |
| One row updated | **200** | `{ "ok": true, "workspace": { "id", "slug", "name", "onboarding_completed_at" } }` |

A matched route param is a non-empty path segment, so the **400** branch is only the falsy check (`if (!workspaceId)`). The id is not trimmed. A blank-looking value such as `" "` is sent to the query.

The update is:

```ts
supabase.from("workspaces")
  .update({ onboarding_completed_at: new Date().toISOString() })
  .eq("id", workspaceId)
  .select("id, slug, name, onboarding_completed_at")
  .maybeSingle()
```

`id` is the primary key. The client is `supabaseUser()` (RLS, role `authenticated`), not `supabaseAdmin()`.

Policy `workspaces_owner_write` is `FOR UPDATE TO authenticated USING (public.user_is_workspace_owner(id))`. There is no separate `WITH CHECK` and no JavaScript role check. `user_is_workspace_owner` is true only when `workspace_members.role = 'owner'` for `auth.uid()`. A non-owner, a non-member, or a missing id produces no visible row. The handler then takes the `!data` branch (**403** with the fixed string). `editor` and `viewer` get that same **403**. The message does not say which case it was.

An id Postgres rejects is an update `error`. Unless that error's `code` is `"42501"`, the response is **500** with `error.message`. The route does not validate a uuid before the query.

Every success overwrites the timestamp. A second PATCH by an owner returns **200** with a new `onboarding_completed_at`. It does not keep the first value.

The returned `workspace` object is the updated row (`id`, `slug`, `name`, `onboarding_completed_at`). Owners can read the row through `workspaces_member_read` (`user_in_workspace`).

## Wizard caller

`app/onboarding/page.tsx` calls this route when the client step becomes 4:

```ts
fetch(`/api/workspaces/${encodeURIComponent(workspaceId)}/complete-onboarding`, {
  method: "PATCH",
})
```

No body and no extra headers. Same-origin `fetch` sends the session cookie.

A ref is set true before the request. A second effect run on that same page instance does not call the route again. A non-OK response is not retried. The banner reads `Couldn't stamp onboarding-complete: <error>. You can still proceed to the dashboard.` **Go to dashboard** stays available (`router.replace("/dashboard")`).

If `workspaceId` is missing, the page does not call the API. It shows `Missing workspace context. Reload and finish from step 1 if you skipped earlier.` The ref is already true, so that instance will not try later. A reload resets client state to step 1 and does not stamp until step 4 is reached again. Reaching step 4 again means submitting step 1, which creates another workspace.

The page treats `res.ok` as success and does not read `{ ok: true, workspace }`. There is no route test for this handler.

## Example

Cookieless (expect **307**):

```bash
curl -sS -D - -o /dev/null -X PATCH \
  http://localhost:3000/api/workspaces/00000000-0000-4000-8000-000000000001/complete-onboarding
```

With the Supabase session cookie, as an owner of that workspace:

```bash
curl -sS -X PATCH \
  http://localhost:3000/api/workspaces/<workspace-uuid>/complete-onboarding \
  -b "<session cookies>"
```

```json
{
  "ok": true,
  "workspace": {
    "id": "<workspace-uuid>",
    "slug": "onthecorner-media",
    "name": "OnTheCorner Media",
    "onboarding_completed_at": "2026-12-07T16:00:00.000Z"
  }
}
```

The cookie may name a different workspace. This route still updates the id in the path when the caller is an owner of that id.

## Troubleshooting

- **307 or sign-in HTML.** The session cookie was not sent. The **401** branch did not run.
- **401 `Not authenticated`.** Middleware let the request through (the path is not public, so this is the handler's own `getUser()` check) and the user client had no user.
- **403 `Workspace not found or not permitted`.** The update matched no row. The caller is not an owner of that id, or the id does not exist. Zero memberships and `editor` / `viewer` both land here.
- **403 with a Postgres message.** The update returned PostgREST code `42501`. The fixed "not permitted" string is the no-row branch, not this one.
- **500 with a Postgres/PostgREST message.** The update failed for a code other than `42501`. A non-uuid `id` takes this path.
- **Step 4 says it could not stamp, dashboard still opens.** The page does not retry, and the stamp is not required for studio routes once a membership exists.
- **`GET /api/me` still shows null.** This PATCH did not succeed for that workspace, or the client is looking at a different workspace id. Creating a workspace does not set the column.
- **Timestamp changed after a second call.** Success always writes a new ISO time. It is not a one-time stamp.
- **No route test in the repo.** This page is the handler, `middleware.ts` allowlist, `lib/supabase/schema-tenancy.sql` (`workspaces_owner_write`), `app/onboarding/page.tsx`, and the `GET /api/me` select list.
