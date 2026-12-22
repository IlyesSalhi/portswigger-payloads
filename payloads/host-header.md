# HTTP Host header attacks

[< Back to all topics](../README.md)

## Payloads

| Lab | Context / sink | Payload | Why it works |
|-----|----------------|---------|--------------|
| Basic password reset poisoning | `POST /forgot-password`, `username=carlos` | Set `Host: EXPLOIT-SERVER` (or add `X-Forwarded-Host: EXPLOIT-SERVER`) | Reset link is built from the Host header; victim's token is sent to your server. Read it from the exploit log, then `GET /forgot-password?temp-forgot-password-token=<token>` to set a new password |

## Notes

- The app trusts the Host (or `X-Forwarded-Host`) header to build absolute URLs in the reset email.
- Flow: submit forgot-password for the victim with a poisoned Host -> victim clicks -> token hits your exploit-server access log -> use it to reset their password -> log in.
