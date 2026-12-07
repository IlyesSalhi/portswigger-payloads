# API testing

## Payloads

| Lab | Context / sink | Payload | Why it works |
|-----|----------------|---------|--------------|
| Mass assignment vulnerability | `POST /change-email` (JSON body bound to the server-side user object) | Send the hidden fields leaked in the response (`roleid`, `apikey`…) alongside `email` in the JSON body | Endpoint does `User.update(request.body)` and binds every field in the JSON instead of only `email: request.body.email`, with no authorization check |
| Server-side parameter pollution in a query string | `POST /forgot-password`, `username` field feeds an internal API query | `username=administrator%26field=reset_token%23` (`&field=reset_token#`) | Your `username` is injected into a back-end query like `?username=X&field=email`; `&field=reset_token` overrides the field and `#` truncates the rest, leaking the admin's reset token |

## Notes

### Mass assignment
- Recon: the `POST /change-email` response leaks the full server-side user object: `username`, `email`, `apikey`, `roleid`. Those field names are the ones to try injecting.
- Root cause: `User.update(request.body)` binds every field in the JSON. The safe version sets only `email: request.body.email`.
- No authorization check on which fields the user is allowed to change.

### Server-side parameter pollution
- The front-end builds an internal/back-end API request from your input. Inject extra params to tamper with it.
- URL-encode the separators so they survive into the back-end query: `&` -> `%26`, `#` -> `%23`, `=` -> `%3d`.
- Here: override `field=email` with `field=reset_token` and truncate the rest with `#` -> response returns the admin reset token.
- Step 2 (finish the lab): take the leaked token and open the reset page with it, `GET /forgot-password?temp-forgot-password-token=<token>`, then `POST /forgot-password?temp-forgot-password-token=<token>` with body `temp-forgot-password-token=<token>&username=<victim>&new-password-1=X&new-password-2=X` -> `302 /` -> log in as that user.
- Recon: try appending `%26`, `%23`, `%3d` and watch for changed/verbose responses or new fields.
