# Access control

[< Back to all topics](../README.md)

## Payloads

| Lab | Context / sink | Payload | Why it works |
|-----|----------------|---------|--------------|
| Unprotected admin functionality | `/robots.txt` → admin path | Read `/robots.txt`, browse to `/administrator-panel`, delete carlos | Admin panel has no auth, just an unlinked URL |
| Unprotected admin, unpredictable URL | admin URL in JS | Find the admin path hard-coded in a page's JavaScript | "Security by obscurity" leaked client-side |
| User role controlled by request parameter | `/admin` + `Admin` cookie | Set cookie `Admin=true` | Role read from a client-controlled cookie |
| User role can be modified in user profile | `POST /my-account/change-email` JSON | Add `"roleid":2` to the JSON body | Profile update mass-assigns the role field |
| User ID controlled by request parameter | `GET /my-account?id=` | `?id=carlos` | Page keyed on a client-supplied id, no session check |
| User ID, unpredictable user IDs | GUID-based `?id=` | Grab carlos's GUID from a blog post author link, then `?id=<guid>` | ID is unguessable but disclosed elsewhere |
| User ID with data leakage in redirect | `?id=carlos` | Read the 302 body in Burp | Redirect fires but body still holds the account page + API key |
| User ID with password disclosure | admin edits user; `?id=` | Load another user's account page, read the pre-filled password field in source | Password rendered into the page (masked only in UI) |
| Insecure direct object references | `GET /download-transcript/<n>.txt` | `/download-transcript/1.txt` | Sequential filenames, no ownership check |
| URL-based access control circumvented | front-end blocks `/admin` | `GET /` + header `X-Original-URL: /admin/delete` (params on request line) | Back-end honours `X-Original-URL`, front-end doesn't |
| Method-based access control circumvented | admin-only `POST /admin-roles` | Resend as `GET /admin-roles?username=carlos&action=upgrade` (or method `POSTX`) | Control bound to the method, not the action |
| Multi-step process, no control on one step | `POST /admin-roles` confirm step | `action=upgrade&confirmed=true&username=wiener` | Final step isn't re-checked; replay it directly |
| Referer-based access control | `GET /admin-roles?...` | Add header `Referer: https://LAB/admin` | Admin actions gated only on a spoofable Referer |

## Notes

- Recon: `/robots.txt`, JS source, and compare your requests vs an admin's in Burp.
- Horizontal (other users) vs vertical (higher privilege): test both id swaps and role/method tampering.
- Read 302 bodies: a redirect doesn't mean the sensitive content wasn't rendered.
