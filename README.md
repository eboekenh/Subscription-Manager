# SubManager

An overview of subscriptions and what they cost per month and per year. The interface is in German.

**Live demo:** https://abonnement-manager.netlify.app

## Why

Some subscriptions are billed monthly, others once a year. That makes them hard to compare, and the total is easy to underestimate.

## Features

- Add a subscription with price, billing cycle and status: active, cancelled or expiring
- Yearly prices are converted to a monthly amount, so all subscriptions can be compared
- Monthly total, estimated yearly total and number of active subscriptions
- CSV export and import
- Dark mode

## Decisions

- **No account and no server:** the entries never leave the browser.
- **CSV instead of hidden storage:** entries last for the current session. The CSV file keeps them, and the user decides where it is stored.

## Run it locally

```bash
python3 -m http.server 8000
```

Open http://127.0.0.1:8000. Everything is in `index.html`.
