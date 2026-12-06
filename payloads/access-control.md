# Access control

## Payloads

| Lab | Context / sink | Payload | Why it works |
|-----|----------------|---------|--------------|
| Insecure direct object references | `GET /download-transcript/<n>.txt` (live chat transcripts stored as static files with incrementing names) | `GET /download-transcript/1.txt` | Server serves any transcript by filename with no ownership check. File 1 is another user's chat, where they gave away their password |

## Notes

### IDOR: chat transcripts
- Recon: "View transcript" downloads `/download-transcript/2.txt`. Sequential numbers mean earlier files belong to other users.
- Swap the number in Burp Repeater → `1.txt` leaks a previous conversation containing `carlos`'s password → log in as carlos.
- Root cause: object reference (filename) under user control + no check that the file belongs to the session.
