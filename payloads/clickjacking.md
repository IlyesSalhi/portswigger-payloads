# Clickjacking

## Payloads

| Lab | Context / sink | Payload | Why it works |
|-----|----------------|---------|--------------|
| Basic clickjacking with CSRF token protection | iframe of `/my-account` over a decoy | Transparent iframe (`opacity:0.0001`, higher z-index) over a `Click me` decoy, aligned so the decoy sits on the Delete account button | Victim clicks the decoy but hits the hidden framed button; the real in-frame click carries the CSRF token. No frame-ancestors/XFO = frameable |
| Clickjacking with prefilled form input | iframe `src=/my-account?email=...` over a decoy | Set iframe src with `email` as a URL param to prefill the field; align the decoy over Update email | Hidden click submits the form; the URL param fills the field with no typing |
| Clickjacking with a frame buster script | iframe of `/my-account` + sandbox | Add `sandbox="allow-forms"` to the iframe (omit allow-scripts / allow-top-navigation) | Sandbox without script/nav permissions stops the page's frame-buster JS from redirecting, so it stays framed |

## Notes

- Overlay a near-invisible iframe (opacity ~0.0001) over a decoy; position the target control under it with top/left.
- Beats CSRF tokens because the click is real and in-frame. Defenses: X-Frame-Options / CSP frame-ancestors.
- Frame-buster JS -> neutralize with iframe `sandbox="allow-forms"` (no allow-scripts/allow-top-navigation).
- Prefill form fields via URL params so the victim needn't type.
