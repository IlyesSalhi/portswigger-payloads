# Business logic

[< Back to all topics](../README.md)

## Payloads

| Lab | Context / sink | Payload | Why it works |
|-----|----------------|---------|--------------|
| High-level logic vulnerability | `POST /cart`, `quantity` param | Add the target item, then add another item with a negative `quantity` (e.g. `quantity=-49`) to drop the total below your store credit | Server never validates that quantity is positive, so a negative line subtracts from the order total |
| Inconsistent security controls | self-registration + `POST /my-account/change-email` | Register with any email, then change your email to `anything@dontwannacry.com` | Registration restricts the privileged domain, but the email-update function doesn't re-check it; the admin panel is granted by email domain |
| Weak isolation on dual-use endpoint | `POST /my-account/change-password` | Add `username=administrator` and omit `current-password`; set `new-password-1/2` | Endpoint serves both admin reset and user self-change; it trusts the `username` param and only requires the current password when it's present |
| Flawed enforcement of business rules | checkout coupon field | Apply `NEWCUST5` and `SIGNUP30` alternately, repeating, until total is $0 | App only blocks using the *same* code twice in a row; alternating two codes lets each be reused indefinitely |
| Infinite money logic flaw | gift-card purchase + `SIGNUP30` coupon + `POST /gift-card` redeem | Buy a $10 gift card with the signup discount (nets a profit), redeem it, repeat in a loop (Burp macro to buy+extract code, Intruder to redeem) | Coupon makes a gift card redeem for more than it costs; each cycle adds net credit, so looping mints unlimited store credit |

## Notes

- The cart/price logic trusts client-supplied quantities; a negative value yields a negative subtotal.
- Tune the negative quantity so the total stays just above $0 (can't check out at or below zero), then place the order.
- Inconsistent controls: one entry point enforces a rule (registration domain) that another (email change) forgets. Look for a second path to the same state.
- Dual-use endpoint: one handler for two roles. Try adding a `username`/id param and dropping fields (like `current-password`) that only one role sends.
- Flawed rule enforcement: a guard that checks only the *previous* action is bypassed by interleaving. Alternate inputs rather than repeating one.
- Infinite money: find a cycle with positive net gain (discount > item cost delta), then automate it. Burp macro chains buy -> read gift-card code -> feed to the redeem Intruder list.
