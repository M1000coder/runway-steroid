# 🛫 Runway Steroid

![Runway Steroid hero](assets/hero.svg)

**Know your cash-out date before it knows you.**

> Proof: compounding revenue/burn projection, exact cash-out month, hiring-freeze lever and a fundraise deadline derived from runway minus raise time and buffer.
> **Try it: open `index.html`, enter cash and burn, read your deadline.**

## Problem
Founders guess their runway, hire on optimism, and start fundraising three months too late. Spreadsheets hide the one number that matters: **when does cash hit zero, and what changes it?**

## Result
Runway Steroid turns cash, burn, revenue growth and a hiring freeze into a month-by-month projection with a cash chart, a five-scenario shoot-out (base / freeze / faster growth / burn cut / combined) and a fundraise start-by deadline that includes raise duration plus a safety buffer.

## Try it
Open `index.html` in any browser — that's it. No build, no sign-up, no server. Sample data is pre-loaded; replace it with your numbers, export JSON to share with co-founders, import it back anywhere.

## Features
- Real projection engine: compounding revenue and burn, fractional runway, exact cash-out month
- Hiring-freeze lever with configurable burn saving
- Scenario comparison table + cash/revenue/burn chart (hand-drawn canvas, zero dependencies)
- Fundraise deadline = runway − raise duration − buffer, with an urgent state
- Auto-save to localStorage, JSON import/export, sample data, reset
- Mobile responsive, keyboard accessible, empty/error states, works fully offline

## Run the tests
```bash
node tests/test.js
```

## Honest limits
- This is an **educational planning tool, not financial advice**. It models smooth monthly averages — real cash flow is lumpy (payroll dates, annual contracts, taxes, churn spikes).
- Growth percentages compound forever in the model; reality doesn't. Use conservative inputs and re-run monthly.
- One currency, no tax/VAT, no debt or credit lines, no cohort-level revenue detail.
