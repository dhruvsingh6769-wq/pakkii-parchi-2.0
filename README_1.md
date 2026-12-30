# Pakki Parchi
Job slips for tailors, painters, caterers and other small businesses, shared on WhatsApp. Static site, no server, no database.

## Before going live
Fill in `config.js` with your UPI ID, name, WhatsApp number and price.

## Code on GitHub
1. Create a new public repository named `pakki-parchi`.
2. Add file > Upload files > drag in all these files > Commit.

## Hosting (free)
GitHub Pages does not allow running an online business, so host on Cloudflare:
1. Cloudflare dashboard > Workers & Pages > create a Pages project > connect the GitHub repo.
2. No build command. Output directory: `/`.

## Earning
Sell a shop page at the yearly price. Each shop gets a link like
`app.html?shop=Sharma%20Tailors&upi=sharma@bank`
Print it as a QR for their counter. Collect payment by UPI.

## Limits
- A parchi is a record, not a legal contract or proof of payment.
- Anyone with the link can read it, and can make an edited copy (the parchi code will differ).
- Shop links are not locked: you are selling setup, the QR and support.
