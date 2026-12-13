# FactoryFlow — Manufacturing Profit Leak Calculator

Responsive React + Tailwind landing page with an operational cost calculator and optional lead-capture webhook.

## Run locally
1. Install Node.js 18+.
2. Run `npm install`.
3. Copy `.env.example` to `.env` and configure `VITE_LEAD_WEBHOOK_URL` only after setting up your CRM/webhook endpoint.
4. Run `npm run dev`; build with `npm run build`.

## Lead capture
Without `VITE_LEAD_WEBHOOK_URL`, the page clearly states that submissions are not sent or saved. Connect a CRM, Zapier, Make, n8n or a server-side endpoint before collecting leads. Add a privacy policy, consent language, spam protection and retention policy before launch. Never put private API keys in VITE variables.

## Calculation note
Estimates use visitor-entered assumptions. Administrative time value is not necessarily a cash expense, categories may overlap, and the selected 0–60% opportunity rate is hypothetical—not guaranteed savings or financial advice.
