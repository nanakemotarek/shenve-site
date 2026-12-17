# shenve-site

One-page site for SHENVE (شنفي) — brand monitoring and evidence for the Gulf.
Static HTML, no build step, no dependencies except Google Fonts at runtime.

## Deploy (Render, Static Site)

- Build command: none (leave empty)
- Publish directory: `.`
- Entry point: `index.html`

## Structure

- `index.html` — the whole page. Arabic (RTL) is the default; the `EN` button in the header switches to the English copy. Both versions live in this one file, in the two `[data-lang]` blocks.

## Things that were deliberately left out

No prices, no plan tiers, no customer logos, no accuracy percentages, no coverage claims.
Every figure on the page comes from the 14 December 2026 measurement run, and the page says so.

## Contact address

The contact CTA and the address line both point at `nahla.hassanein2011@gmail.com`.
To change it, search for that address in `index.html` (three places: two `mailto:` links and one visible line).
shenve.com has no MX records yet, so a `@shenve.com` mailbox does not exist at the time of writing.
