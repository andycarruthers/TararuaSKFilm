# Tararua S-K — Film Sales Site

Static site to sell *Tararua S-K: 60 Years in the Making* directly, replacing the VHX checkout
page. No backend, no build step — just HTML/CSS deployed as-is, with a [Stripe Payment
Link](https://buy.stripe.com/14A9AV0QK8hsfGK13i3Ru01) handling checkout.

## Files

- `index.html` — the sales page (trailer, synopsis, awards, buy button)
- `thank-you.html` — shown after a successful purchase, links to the film
- `styles.css` — shared styling
- `netlify.toml` — deploy config (no build command needed, publishes the repo root as-is)

## Deploying to Netlify

1. Go to [app.netlify.com](https://app.netlify.com) → **Add new site** → **Import an existing
   project**.
2. Choose GitHub and select the `TararuaSKFilm` repo.
3. Build settings: leave **Build command** empty and set **Publish directory** to `.` (this is
   already set in `netlify.toml`, so Netlify should pick it up automatically).
4. Deploy. Netlify will give you a `*.netlify.app` URL immediately; add a custom domain afterwards
   under **Domain settings** if you want (e.g. `tararuask.co.nz`).

No environment variables or Netlify Functions are required — the Buy button links straight to
your Stripe Payment Link, and Stripe hosts the entire checkout.

## Connecting the Stripe redirect

By default, Stripe's Payment Link sends buyers to a generic Stripe confirmation page after
payment. To send them to `thank-you.html` on this site instead:

1. In the [Stripe Dashboard](https://dashboard.stripe.com/payment-links), open the Payment Link
   used on this site.
2. Click **Edit** → **After payment** → choose **Redirect customers to your website**.
3. Enter your deployed site's thank-you URL, e.g. `https://<your-netlify-site>.netlify.app/thank-you`
   (or your custom domain equivalent).
4. Save.

## Updating content

- **Price**: shown in two places — `index.html`'s `.buy-price` text (`$9`) and the Stripe Payment
  Link itself. If you change the price in Stripe, update the text in `index.html` to match.
- **Trailer**: currently embeds the YouTube trailer (`GeQrNlJ0e5s`). Swap the video ID in the
  `<iframe src>` in `index.html` if you replace it.
- **Delivery link**: `thank-you.html` currently links to a Google Drive file. Swap this for
  whatever hosting you use to serve the film to buyers (Drive works for casual delivery, but a
  dedicated video host — e.g. private Vimeo, Bunny.net — gives buyers a proper watch page and
  keeps the file harder to redistribute).
- **Poster/cover image**: none is used yet — the YouTube trailer thumbnail serves as the hero
  visual. Drop a key-art image into the repo and swap it in if you'd prefer a static poster.

## Local preview

No build tooling needed. Either open `index.html` directly in a browser, or serve the folder
locally, e.g.:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.
