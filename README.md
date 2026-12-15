# Loan Calculators

Two simple loan calculators that run in your web browser. You don't need to install or sign up for anything.

**Try them here: https://dot-matrix-2.github.io/loan-calculators/**

## The calculators

### Home Loan Calculator

[Open the Home Loan Calculator](https://dot-matrix-2.github.io/loan-calculators/home-loan-calculator.html)

Estimates the monthly payment on a **30-year fixed-rate mortgage**.

| You enter | Starts at |
| --- | --- |
| Purchase price | (blank) |
| Down payment | (blank) |
| Interest rate | 6.5% |
| Annual property taxes | $4,000 |
| Annual homeowners insurance | $6,000 |

It shows the estimated monthly payment, broken down into:

- loan amount (purchase price minus down payment)
- principal and interest
- monthly taxes (annual taxes ÷ 12)
- monthly insurance (annual insurance ÷ 12)

### SBA 7(a) Loan Calculator

[Open the SBA 7(a) Loan Calculator](https://dot-matrix-2.github.io/loan-calculators/sba-7a-calculator.html)

Estimates payments on an **SBA 7(a) small-business term loan**. These loans charge simple interest on the remaining balance and are paid off in equal monthly payments.

| You enter | Starts at |
| --- | --- |
| Loan amount | (blank) |
| Term (years) | 10 |
| Interest rate | 10% |

It shows:

- monthly payment
- annual payments (monthly payment × 12)
- loan amount
- total interest over the life of the loan
- total repaid
- number of payments

## How the payment is calculated

Both calculators use the standard formula for a fully paid-off (amortizing) loan with equal monthly payments:

```
payment = loan × r × (1 + r)^n / ((1 + r)^n − 1)
```

- `r` = annual interest rate ÷ 12 (the monthly rate)
- `n` = number of monthly payments (360 for the 30-year mortgage, or the term in years × 12 for the SBA loan)

If the interest rate is 0%, the payment is simply the loan amount ÷ number of payments. Results are rounded to the nearest dollar.

## Limitations

These are **estimates for planning only**, not loan offers or financial advice. Real loans may differ because the calculators do not include:

- variable or adjustable rates (the rate is assumed fixed for the whole term)
- private mortgage insurance (PMI), HOA dues or closing costs
- SBA guarantee fees, packaging fees or other lender fees

Check exact numbers with your lender.

## Files

| File | What it is |
| --- | --- |
| `index.html` | Front page with a link to each calculator |
| `home-loan-calculator.html` | Home Loan Calculator |
| `sba-7a-calculator.html` | SBA 7(a) Loan Calculator |

Each calculator is a single HTML file with its styling and code built in. Nothing needs to be built or installed. To use them offline, download the files and open one in any web browser. The only thing loaded from the internet is the Roboto Mono font from Google Fonts. Without a connection the pages fall back to a built-in monospace font.

The site is hosted for free with [GitHub Pages](https://pages.github.com/) from the `main` branch of this repository.
