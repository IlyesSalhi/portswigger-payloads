# Information disclosure

[< Back to all topics](../README.md)

## Payloads

| Lab | Context / sink | Payload | Why it works |
|-----|----------------|---------|--------------|
| Information disclosure in version control history | exposed `/.git` directory | Download `.git`, `git log`, then `git show <prev-commit>` ("Add skeleton admin panel") -> reveals `ADMIN_PASSWORD=` in `admin.conf` | A later commit removed the secret from the live file, but it's still in history; log in as admin and delete carlos |

## Notes

- `.git` served over HTTP -> pull it down (`wget -r`, or git-dumper).
- Live dir has no work tree, so `git checkout` fails; use `git show <hash>` / `git diff` to read deleted secrets from past commits.
