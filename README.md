# Emergency Repair Cost Estimator — London

MVP static calculator for Emergency Repairs London.

## Stack
- Plain HTML / CSS / JS — zero dependencies
- GitHub Pages ready (just push and enable Pages)
- Fully editable pricing config in `<script>` block at bottom of `index.html`

## How to update pricing
Open `index.html` and find the `CONFIG` object. Edit the values per trade:

```js
plumber: {
  callout_base:   95,   // standard daytime callout £
  callout_emerg:  140,  // out-of-hours callout £
  hourly_base:    85,   // low end hourly rate £
  hourly_high:    115,  // high end hourly rate £
  mult_evening:   1.35, // evening multiplier
  mult_weekend:   1.5,  // weekend multiplier
  mult_night:     1.85, // overnight multiplier
  ...
}
```

## Deploy to GitHub Pages
1. Create a repo (e.g. `erl-calculator`)
2. Push this folder
3. Settings → Pages → Source: main branch / root
4. Done — live at `https://yourusername.github.io/erl-calculator/`

## Integrate into main site
Copy `index.html` content into the site, or serve as `/cost-estimator` page.

## SEO targets
- emergency plumber cost london
- emergency electrician cost london
- blocked drain cost london
- boiler repair cost london
- emergency repair calculator london

## Pricing assumptions
Based on London market research (Checkatrade, MyJobQuote, provider pages). 
Ranges reflect practical London pricing, not UK averages.
All estimates intended to be VAT-inclusive guidance.

Update CONFIG values as real job data accumulates.
