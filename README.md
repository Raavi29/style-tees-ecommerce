# Style Tees

A one-page T-shirt shop: browse shirts, pick a size, fill a cart and place an order. HTML, CSS and JavaScript in front, Express and SQLite behind.

## Run it

```
npm install
npm start        # http://localhost:3000
```

Orders are saved in `ecommerce.db`, which is created on the first run.

## What it does not do

This is an early project from November 2025 and it is not ready for real customers:

- Payment is only a dropdown. No money moves.
- `GET /api/orders` shows every order to anyone, because there is no admin login.
- The server saves the total that the browser sends and does not work it out again.

It used to sit inside my [intrusion detection project](https://github.com/Raavi29/Network-Intrusion-Detection-System) by accident and now has its own repository.
