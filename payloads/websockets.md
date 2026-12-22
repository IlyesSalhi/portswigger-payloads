# WebSockets

[< Back to all topics](../README.md)

## Payloads

| Lab | Context / sink | Payload | Why it works |
|-----|----------------|---------|--------------|
| Manipulating WebSocket messages to exploit vulnerabilities | chat message sent over WS | `{"message":"<img src=1 onerror='alert(1)'>"}` | Chat input is relayed to other users unsanitised; intercept/edit the WS frame in Burp to inject stored XSS |

## Notes

- Intercept WS frames in Burp Proxy (or send from Repeater's WebSocket tab). Client-side input validation is bypassed by editing the frame directly.
- The message is rendered in the support agent's browser -> stored XSS over the socket.
