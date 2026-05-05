# Loan Calculator

A self-contained, mobile-friendly loan calculator that uses the **annuity method** to compute monthly payments and visualises the principal/interest split month-by-month over the life of the loan.

**Live demo:** https://tatutomp.github.io/loan_calculator/

## Features

- **Three currencies** — kronor (kr), US dollar ($), euro (€). Loan-amount cap auto-adjusts (20 M for kr, 2 M for $/€).
- **Three sliders** — loan amount, interest rate (0–15 %), loan period (1–30 years).
- **Live payment summary** — monthly payment, total payment, total interest, principal.
- **Amortisation chart** — one bar per month (up to 360 bars for a 30-year loan), stacked into red interest at the bottom and green principal on top. As the loan matures the red shrinks and the green grows — exactly the behaviour of an annuity loan.
- **No build step, no dependencies.** A single `index.html` (~16 KB) with inline CSS and vanilla JS. Works offline once loaded.

## How it works

Monthly payment uses the standard annuity formula:

```
M = P · r · (1 + r)ⁿ / ((1 + r)ⁿ − 1)
```

where `P` is the principal, `r` is the monthly interest rate (annual ÷ 12 ÷ 100), and `n` is the number of months. The schedule is computed by stepping month-by-month: each month's interest is the remaining balance times `r`, and the principal portion is whatever is left of the monthly payment after interest.

## Run locally

```
open index.html
```

Or just double-click the file. There is nothing to install.

## Origin

Ported from a HarmonyOS ArkTS app (which was itself ported from a Figma Make design). The HarmonyOS source lives in `entry/src/main/ets/pages/Index.ets` of the parent project; the math, layout and colour palette are 1:1.
