# Emergency Repair Cost Estimator — London

**🔧 Live tool:** [emergencyrepairslondon.co.uk](https://emergencyrepairslondon.co.uk) | 📞 **07456 975436** (24/7)

A free, instant cost estimator for emergency home repairs in London. Built by [Emergency Repairs London](https://emergencyrepairslondon.co.uk) — 24/7 emergency plumbers, electricians, drain engineers and boiler repair across all London boroughs.

---

## 🚀 Use the tool

**👉 [Try the live estimator here](https://fspecii.github.io/erl-calculator/)**

No login. No ads. Instant results on mobile or desktop.

---

## What it estimates

| Service | Coverage |
|---|---|
| 🚿 Emergency Plumber | Burst pipes, leaks, water damage |
| ⚡ Emergency Electrician | Power loss, consumer unit faults, sparks |
| 🔩 Blocked Drains | Drain unblocking, jetting, CCTV survey |
| 🔥 Boiler / Heating Repair | Boiler breakdown, no hot water, heating faults |

**Pricing factors covered:**
- Standard vs out-of-hours callout fees
- Evening, weekend, bank holiday and night uplifts
- Diagnosis-only vs diagnosis + repair
- Job duration (under 1hr → 4hrs+)
- Parts and materials
- CCTV drain survey add-on
- Boiler parts estimate

---

## Why this exists

Emergency repair pricing in London is notoriously opaque. Callout fees, hourly rates, and out-of-hours uplifts vary significantly — and most people have no frame of reference when calling an engineer at 2am with a burst pipe.

This tool gives homeowners, tenants and landlords a realistic ballpark **before** they call, so they can:
- Understand what drives the cost
- Know what questions to ask
- Avoid getting overcharged
- Make a faster decision

It is transparent about what it is: **an estimator, not a fixed quote**. The exact price always depends on what an engineer finds on site.

---

## Pricing model

Pricing is based on London market research across multiple sources (Checkatrade, MyJobQuote, provider rate pages). All figures are intended as VAT-inclusive estimates reflecting current Greater London pricing.

The estimation logic is **openly editable** in the `CONFIG` object at the bottom of `index.html`:

```js
const CONFIG = {
  plumber: {
    callout_base:   95,    // standard daytime callout £
    callout_emerg:  140,   // out-of-hours callout £
    hourly_base:    85,    // low-end hourly rate £
    hourly_high:    115,   // high-end hourly rate £
    mult_evening:   1.35,  // ×multiplier for evening
    mult_weekend:   1.5,   // ×multiplier for weekend / bank holiday
    mult_night:     1.85,  // ×multiplier for overnight (11pm–8am)
    parts_low:      50,    // parts estimate low
    parts_high:     200,   // parts estimate high
  },
  electrician: { ... },
  drains: { ... },
  boiler: { ... }
}
```

Anyone running a similar service can fork this and update the values for their own market.

---

## Tech stack

- Plain HTML / CSS / JS — zero dependencies, zero frameworks
- Single file (`index.html`) — easy to embed anywhere
- Works offline (no external API calls)
- GitHub Pages compatible out of the box

---

## Deploy your own copy

```bash
git clone https://github.com/fspecii/erl-calculator
cd erl-calculator
# Edit CONFIG values in index.html for your market
# Push to your own repo
# Settings → Pages → main branch → root folder
```

---

## Integrate into your site

Copy `index.html` into your own project, or serve it as a subpage (e.g. `/cost-estimator`). The CSS is fully self-contained.

---

## SEO targets

This page is designed to rank for London emergency repair cost queries:

- `emergency plumber cost london`
- `plumber callout fee london`
- `emergency electrician cost london`
- `electrician hourly rate london`
- `blocked drain cost london`
- `boiler repair cost london`
- `emergency repair calculator london`
- `how much does an emergency plumber cost uk`

---

## About Emergency Repairs London

This tool is built and maintained by **Emergency Repairs London** — a 24/7 emergency home repair service covering all London boroughs.

**Services:**
- Emergency Plumber London
- Emergency Electrician London
- Blocked Drains & Drain Jetting London
- Boiler Repair & Heating London
- Leak Detection London
- Locksmith London

**Contact:**
- 🌐 [emergencyrepairslondon.co.uk](https://emergencyrepairslondon.co.uk)
- 📞 [07456 975436](tel:+447456975436) — available 24/7
- 📧 info@emergencyrepairslondon.co.uk
- 📍 70 Gracechurch Street, London, EC3V 0HR

---

## Disclaimer

Estimates are for guidance only and are not a fixed quote. Actual costs depend on what the engineer finds on site, parts required, access, and other factors. Emergency Repairs London provides a clear price after on-site diagnosis before any work begins.

---

*Built with ❤️ in London by [Emergency Repairs London](https://emergencyrepairslondon.co.uk)*
