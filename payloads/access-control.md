# Access control

## Payloads

| Lab | Context / sink | Payload | Why it works |
|-----|----------------|---------|--------------|
| Insecure direct object references | `GET /download-transcript/<n>.txt` (live chat transcripts stored as static files with incrementing names) | `GET /download-transcript/1.txt` | Server serves any transcript by filename with no ownership check. File 1 is another user's chat, where they gave away their password |
| User ID controlled by request parameter | `GET /my-account?id=<username>` | `GET /my-account?id=carlos` | Page is chosen purely from the `id` parameter, with no check against the session, so you just get carlos's account (horizontal privilege escalation) |
| User ID controlled by request parameter with data leakage in redirect | `GET /my-account?id=<username>` (account page keyed on a URL parameter) | `GET /my-account?id=carlos` | Server detects you're not carlos and returns `302 → /login`, but the redirect response body still contains carlos's full account page, API key included |
| Method-based access control can be circumvented | `POST /admin-roles` (admin-only; params `username`, `action=upgrade`) | Resend as `GET /admin-roles?username=carlos&action=upgrade` | Access control is enforced only on the POST handler; the same action over GET isn't checked. `302 → /admin` = upgraded |
| URL-based access control can be circumvented | front-end blocks `/admin`; back-end honours `X-Original-URL` | `GET /?username=carlos` + header `X-Original-URL: /admin/delete` | Front-end only filters the request path; the back-end overrides it with `X-Original-URL`, so `/` passes the filter but `/admin/delete` actually runs |
| Multi-step process with no access control on one step | `POST /admin-roles` final confirmation step | body `action=upgrade&confirmed=true&username=wiener` | Access control is checked on the first step but not the final `confirmed=true` POST; send that step directly to upgrade yourself |
| Referer-based access control | `GET /admin-roles?username=wiener&action=upgrade` | same request + header `Referer: https://LAB/admin` | Admin actions are gated only on the `Referer` header; supply one pointing at `/admin` and the low-priv request is allowed |

## Notes

### IDOR: chat transcripts
- Recon: "View transcript" downloads `/download-transcript/2.txt`. Sequential numbers mean earlier files belong to other users.
- Swap the number in Burp Repeater → `1.txt` leaks a previous conversation containing `carlos`'s password → log in as carlos.
- Root cause: object reference (filename) under user control + no check that the file belongs to the session.

### User ID in request parameter
- Basic version: `id=wiener` → `id=carlos` straight in the URL bar, page renders normally with carlos's API key.
- Root cause: server trusts a client-supplied user ID instead of taking the user from the session.

### Data leakage in redirect
- Changing `id=wiener` to `id=carlos` in the browser just bounces you to `/login`. Look at the request in Burp HTTP history instead: the 302 has a ~3.9 KB body.
- That body is carlos's rendered account page → API key in plain text.
- Root cause: the access check redirects *after* the page is already rendered, instead of stopping before generating the sensitive content. Always read the body of a redirect.

### Method-based access control
- Admin panel upgrades users with `POST /admin-roles`. As wiener that POST is blocked.
- Right-click → Change request method (or hand-edit) to turn it into `GET /admin-roles?username=carlos&action=upgrade`.
- Works because the restriction is tied to the HTTP method, not the action. Also try an arbitrary method (e.g. POSTX) if GET is filtered too.

### URL-based access control
- Front-end gateway allows/denies on the URL path, but the app supports `X-Original-URL` / `X-Rewrite-URL` headers.
- Request an allowed path (`/`) and smuggle the real target in the header. Put query params (`?username=carlos`) on the main request line, not the header.

### Multi-step process missing a check
- Admin upgrade is multi-step: step 1 loads a confirmation page, step 2 POSTs `confirmed=true`.
- The app guards step 1 but assumes step 2 can only follow it. Capture the final POST as an admin, then replay it as the low-priv user with your own `username`.

### Referer-based access control
- The `/admin` page is protected, but the actions it links to (`/admin-roles`) only check that the `Referer` points to `/admin`.
- Add/forge `Referer: https://<lab>/admin` on the upgrade request — trivially spoofable, so it's no control at all.
