# OUTLNK — Email Templates (visual skeletons)

These are the **visual skeletons** (background design / frame) for OUTLNK
onboarding emails. They are NOT the content — the text of each email is edited
from the OUTLNK dashboard Playground and injected into the `{{content}}` slot.

## How it works

`send-onboarding-email` looks up the skeleton for the email's **owner**:

- `<composio_id>.html` — that operator's own design (e.g. `outlnk_mq8py8o2.html`)
- `default.html` — fallback used when the operator has no custom skeleton

It then fills the placeholders and sends the result as an HTML email.

## Placeholders

| Placeholder | Filled with |
|-------------|-------------|
| `{{content}}` | the email body text (from the Playground), per step |
| `{{brand.logo_url}}` | client logo (from the branding form) |
| `{{brand.accent}}` | client accent color |
| `{{brand.footer}}` | client footer / legal |
| `{{first_name}}`, `{{company}}` | client variables |

Edit a skeleton here and the change applies to the next sends — no redeploy.
