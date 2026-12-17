# Choga Finance

[Try the browser demo](https://keoramets.github.io/julius-portfolio-website/docs/demos/choga-finance/) · [Portfolio](https://keoramets.github.io/julius-portfolio-website/)

A net worth tracker for exploring accounts, income, expenses and debt repayment. The public demo runs in memory and resets on refresh. Use fictional entries.

![Choga Finance interface](https://raw.githubusercontent.com/keoramets/julius-portfolio-website/main/docs/previews/choga-finance.jpg)

## Try it

Create a sample account, record an expense and compare the dashboard totals. Open **Debts** to explore repayment options.

## Implementation

- [Browser interface](server/public/js/app.js) manages financial entries in local storage in the original app. The hosted demo disables persistence.
- [Express API](server/server.js) implements registration, login and protected routes with bcrypt and JSON Web Tokens. The browser demo works independently of this API.
- [SQLite setup](server/db.js) defines tables for users, accounts, income, expenses and debts.
