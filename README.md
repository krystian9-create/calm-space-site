# Calm Space Conversations

Website for Calm Space Conversations - safe, non-judgemental listening sessions based in Perth, WA.

## Stack

- Static HTML + Tailwind CSS (compiled)
- Hosted on Cloudflare Pages
- Bookings via [Tidycal](https://tidycal.com)
- Payments via [Stripe](https://stripe.com) (through Tidycal)

## Pages

- `index.html` - Main site (services, FAQ, booking, disclaimer)
- `privacy-policy.html` - Privacy policy (Australian Privacy Principles)

## Rebuilding CSS

If you edit the HTML and need to regenerate the Tailwind CSS:

```bash
npm install
npx tailwindcss -i src/input.css -o assets/style.css --minify
```

## Deployment

Push to `main` branch. Cloudflare Pages auto-deploys on every push and handles DNS and SSL.
