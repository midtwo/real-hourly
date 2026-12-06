# Real Hourly — Life Energy Wage Calculator

A zero-dependency, single-file web calculator for computing your **true net hourly wage** (*life energy* per hour) rather than just nominal pre-tax salary.

- **Live Demo:** [hourly.kaykay.cc](https://hourly.kaykay.cc/)

![Why calculate real hourly wage](./why-real-hourly.png)

## Why Real Hourly?

Nominal hourly pay (`annual gross / working hours`) hides two major realities:

1. **Take-home adjustments**: income tax brackets, special additional deductions, social insurance, and housing provident fund rates vary by city and contribution limits.
2. **Hidden time & money costs**: unpaid overtime, daily commuting, pre-work preparation, post-work recovery, work attire, workday meals/coffee, transit, and stress-relief spending.

Core formula:

```text
Real Hourly = (Annual Net Comprehensive Income - Annual Work-Related Expenses) / Annual Total Time Spent
```

## Features

- **Salary Breakdown**: Compute from base monthly pay, allowances, quarterly bonuses, year-end bonus (combined or separate tax calculation), and other annual income, or enter an annual total directly.
- **City-Aware Social Security & Housing Fund**: Presets for major Chinese cities (Beijing, Shanghai, Guangzhou, Shenzhen, Hangzhou, Chengdu, Wuhan, Nanjing, Chongqing, Xi'an, Dongguan, etc.) with editable contribution floors/ceilings and housing fund ratios.
- **Special Additional Tax Deductions**: Supports current Chinese IIT deductions (infant care, children's education, continuing education, housing loan/rent, elderly care, etc.).
- **Time & Expense Matrix**: Maps every work-related expense category (meals/coffee, attire, transit, decompression, other) alongside the weekly hours spent maintaining them.
- **Single-File & Zero Dependencies**: Pure HTML/CSS/JavaScript in `index.html` — runs directly in any modern browser or deploys as static assets.

## Quick Start

```bash
open index.html
```
