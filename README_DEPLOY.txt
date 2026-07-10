# YourBabalawo.com Client Workflow Files

Upload these files to the root of the YourBabalawo.com repository:

- intake.html
- payment.html
- prepare.html
- thank-you.html

Keep `SwamiG.gif` in the same repo root if you want the logo to display.

## Update the landing page buttons

On `index.html`, change the main buttons so they point to the new intake page:

```html
<a class="btn" href="intake.html">Request Consultation</a>
<a class="btn" href="intake.html">Book Reading</a>
```

## Current form behavior

The `intake.html` page is a static no-backend form. When the client submits it, the page opens the client's email app with the intake details addressed to:

baba@swamiginstitute.com

This works immediately on a static Cloudflare Pages site without a Worker, Formspree, Google Form, or database.

## Later upgrade options

When ready, the same intake form can be connected to:

- Cloudflare Worker
- Google Forms
- Formspree
- Airtable
- Google Sheets
- Stripe / Square checkout
- Picktime / Calendly scheduling
