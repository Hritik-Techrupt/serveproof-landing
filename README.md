# Landing page

A static, Netlify-ready validation page. No build step, no dependencies.

**Live:** <https://hritik-techrupt.github.io/serveproof-landing/>
**Repo:** <https://github.com/Hritik-Techrupt/serveproof-landing>

The GitHub Pages deploy uses a client-side mailto fallback for the form. It currently points at `hello@serveproof.app`; replace it before sharing the link.

## Deploy

1. Replace `hello@serveproof.app` in `index.html` and `thanks.html` with a real inbox.
2. Check the product name and domain. If `serveproof` is taken, change the working name and update both pages.
3. Drag the `landing` folder into [Netlify Drop](https://app.netlify.com/drop).
4. Open the deployed URL and submit the form with your own email.
5. In Netlify, open **Forms** and confirm the `founding` submission appears.
6. Optional: add a custom domain in Netlify's domain settings.

## Form behavior

- The form uses Netlify Forms (`data-netlify="true"`), so it only works when the page is hosted on Netlify.
- Form name: `founding`. Confirmation page: `/thanks.html`.
- Honeypot field: `bot-field`.
- If you deploy to GitHub Pages, Vercel, or another static host, the form will not submit. Replace the `action` with a Formspree or Tally endpoint, or point the CTA at the `mailto:` link in the footer.

## Before sending traffic

- [ ] Email address replaced in both pages.
- [ ] Form tested end to end.
- [ ] Page checked on a phone at 390 px.
- [ ] No fake customers, revenue, or testimonials anywhere.
- [ ] Product name and domain checked.
- [ ] Pricing and refund terms match `../outreach/offer.md`.

## What to watch

- Visitors (Netlify Analytics, Plausible, or DataFast).
- Form submissions.
- Replies from outreach.
- Calls booked.
- Founding deposits paid.

The page is a research invitation, not a live product. Keep it that way until the MVP is ready.
