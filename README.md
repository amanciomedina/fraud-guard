# Fraud Guard

Fraud screening for Stripe payments. A small Flask service that receives Stripe webhooks, scores each payment for fraud risk, and keeps an audit log of every event.

I built it to cut chargebacks on my own online store.

## What it does

- Verifies and receives Stripe webhook events (`payment_intent.*`, `charge.*`) in real time.
- Runs a rules engine that flags disposable email domains, missing customer email and high-value payments.
- Combines the rules score with a second, amount-based scorer into one 0–1 risk score. The second scorer is a simple heuristic, a stand-in for a trained model.
- Logs every event to SQLite with its score and the reasons behind it.
- Prints alerts for medium-risk (0.5+) and high-risk (0.8+) payments.
- Has a status page (`/`) and a table of the latest 50 scored events (`/recent`).

## Stack

Python, Flask, Gunicorn, Stripe Webhooks API, SQLite.

## How it works

1. A customer pays through Stripe.
2. Stripe sends a signed webhook to `/webhook`. The signature is checked with the webhook secret.
3. The service pulls out email, IP, amount and currency from the event.
4. `rules_engine.py` and `scorer.py` each return a score. The final score is the average of the two, or the rules score alone if the second scorer doesn't apply.
5. The event, its score and the reasons are saved to `transactions.db`.

## Run it locally

You need Python 3.11+ and the [Stripe CLI](https://docs.stripe.com/stripe-cli) for local webhooks.

```bash
git clone https://github.com/amanciomedina/fraud-guard.git
cd fraud-guard
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Set your Stripe test keys:

```bash
export STRIPE_API_KEY=sk_test_...
export STRIPE_WEBHOOK_SECRET=whsec_...   # printed by `stripe listen` below
```

Start the app, forward Stripe events to it, and send a test payment:

```bash
python app.py
stripe listen --forward-to localhost:5000/webhook
stripe trigger payment_intent.succeeded
```

Then open `http://localhost:5000/recent` to see the scored events.

## Endpoints

| Route      | Method | Purpose                          |
|------------|--------|----------------------------------|
| `/`        | GET    | Status page (mode, webhook setup) |
| `/recent`  | GET    | Latest 50 scored events          |
| `/health`  | GET    | Health check                     |
| `/webhook` | POST   | Stripe webhook receiver          |

## Deploy

The `Procfile` runs the app with Gunicorn, so it works on Heroku-style hosts such as Render or Railway. Set `STRIPE_API_KEY` and `STRIPE_WEBHOOK_SECRET` in the host's environment and point a Stripe webhook endpoint at `https://<your-host>/webhook`.

## Next steps

- Replace the heuristic scorer with a model trained on labeled transaction data.
- Add IP geolocation and VPN/proxy checks.
- Send high-risk alerts to Slack or email.
