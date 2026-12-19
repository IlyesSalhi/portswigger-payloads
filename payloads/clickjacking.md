# Clickjacking

## Payloads

| Lab | Context / sink | Payload | Why it works |
|-----|----------------|---------|--------------|
| Basic clickjacking with CSRF token protection | iframe of `/my-account` over a decoy | Transparent iframe (`opacity:0.0001`, higher z-index) over a `Click me` decoy, aligned so the decoy sits on the Delete account button | Victim clicks the decoy but hits the hidden framed button; the real in-frame click carries the CSRF token. No frame-ancestors/XFO = frameable |
| Clickjacking with prefilled form input | iframe `src=/my-account?email=...` over a decoy | Set iframe src with `email` as a URL param to prefill the field; align the decoy over Update email | Hidden click submits the form; the URL param fills the field with no typing |
| Clickjacking with a frame buster script | iframe of `/my-account` + sandbox | Add `sandbox="allow-forms"` to the iframe (omit allow-scripts / allow-top-navigation) | Sandbox without script/nav permissions stops the page's frame-buster JS from redirecting, so it stays framed |
| Exploiting clickjacking to trigger DOM-based XSS | iframe of `/feedback` prefilled via URL params over a decoy | Set iframe src to `/feedback#feedbackResult` with `name=<img src=1 onerror=print()>` (+ subject/message/email) as params; align decoy over Submit feedback | Clickjacking makes the victim submit the feedback form; the `name` param flows into a DOM XSS sink, firing the payload |
| Multistep clickjacking | iframe of `/my-account` over two decoys | Two decoy divs (`Click me first`, `Click me next`) positioned over the Delete account button and then the confirmation button | Delete is a two-click flow; place one decoy per step so the victim's two clicks walk through both |

## Notes

- Overlay a near-invisible iframe (opacity ~0.0001) over a decoy; position the target control under it with top/left.
- Beats CSRF tokens because the click is real and in-frame. Defenses: X-Frame-Options / CSP frame-ancestors.
- Frame-buster JS -> neutralize with iframe `sandbox="allow-forms"` (no allow-scripts/allow-top-navigation).
- Prefill form fields via URL params so the victim needn't type.
- Chain clickjacking + another bug: prefill a form (via URL params) whose field reaches an XSS sink, then frame it so the hidden click delivers the payload. Decoy sits over the real submit button; opacity can be higher here since you need the click placed, not hidden content.
- Multistep action -> one decoy per step, each positioned over that step's button (the second appears after the first click).
