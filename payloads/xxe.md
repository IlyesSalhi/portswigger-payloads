# XXE injection

## Payloads

| Lab | Context / sink | Payload | Why it works |
|-----|----------------|---------|--------------|
| Exploiting XXE using external entities to retrieve files | `POST /product/stock`, XML body, `productId` | Define `<!DOCTYPE foo [<!ENTITY xxe SYSTEM "file:///etc/passwd">]>` and put `&xxe;` in `<productId>` | Parser resolves the external entity and echoes it back (here inside the "Invalid product ID:" error), leaking the file |

## Notes

- Change the Content-Type to `application/xml` if needed; inject the DOCTYPE before the root element.
- File read goes wherever the entity value is reflected (error message or page). No reflection -> go blind (OOB / external DTD / error-based).
- Also try XXE via SVG/Office file upload, and SSRF by pointing the entity at an internal URL (e.g. cloud metadata).
