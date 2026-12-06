# API testing

## Payloads

| Lab | Context / sink | Payload | Why it works |
|-----|----------------|---------|--------------|
| Mass assignment vulnerability | `POST /change-email` (JSON body bound to the server-side user object) | Send the hidden fields leaked in the response (`roleid`, `apikey`…) alongside `email` in the JSON body | Endpoint does `User.update(request.body)` and binds every field in the JSON instead of only `email: request.body.email`, with no authorization check |

## Notes

### Mass assignment
- Recon: the `POST /change-email` response leaks the full server-side user object: `username`, `email`, `apikey`, `roleid`. Those field names are the ones to try injecting.
- Root cause: `User.update(request.body)` binds every field in the JSON. The safe version sets only `email: request.body.email`.
- No authorization check on which fields the user is allowed to change.
