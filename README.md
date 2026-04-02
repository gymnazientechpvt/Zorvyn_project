# Finio — Finance Dashboard

A clean, interactive finance dashboard built as a **single-file HTML application** — no build tools, no dependencies to install, works instantly in any browser.

---

## Quick Start

```bash
# Option 1 — just open the file
open index.html

# Option 2 — serve locally
npx serve .
# or
python3 -m http.server 3000
```

That's it. No `npm install`. No build step.

---

## Live Demo

Open `index.html` in any modern browser.

---

## Features

### Dashboard Overview
- **4 Summary Cards** — Total Balance, Income, Expenses, Monthly Savings
- **Bar + Line Chart** — Monthly income vs expenses with savings trend (Chart.js)
- **Donut Chart** — Spending breakdown by category (top 6)
- **Recent Transactions** — Last 8 transactions at a glance

### Transactions Section
- Full transaction table with **search**, **filter by type/category/month**, and **sort by date/amount/category**
- Pagination (12 per page)
- **Admin only** — Add, Edit, Delete transactions via modal
- **Viewer** — Read-only access, no action buttons shown

### Role-Based UI (RBAC)
- Switch roles via the **sidebar dropdown** — Admin or Viewer
- **Admin** → full access: add, edit, delete, export
- **Viewer** → read-only: all data visible, no mutation controls
- No backend — roles simulated entirely on frontend state

### Insights Section
- Top spending category with percentage
- Savings rate for current month with target indicator (20%)
- Month-on-month expense comparison
- Average monthly expense (6-month average)
- Category progress bars (proportional spend)
- Full monthly summary table (income / expenses / savings per month)

### State Management
- **Pure vanilla JS** state object — single source of truth
- All UI re-renders from `state` via `render()` function
- Filters, sort, pagination, role, modal all tracked in state
- Clean `setState(patch)` pattern — similar to React's setState

### Data Persistence
- Transactions saved to **localStorage** on every add/edit/delete
- Data survives page refresh
- Reset anytime by clearing localStorage

### Export
- **CSV Export** — downloads all transactions as `finio_transactions.csv`

---

## Tech Stack

| Layer | Choice | Reason |
|-------|--------|--------|
| Framework | Vanilla JS (no framework) | Zero setup, runs anywhere, demonstrates raw JS skills |
| Charts | Chart.js 4.4 (CDN) | Lightweight, beautiful, well-documented |
| Fonts | Sora + JetBrains Mono (Google Fonts) | Distinctive, modern, readable |
| Styling | Custom CSS with variables | Full control, no utility class overhead |
| State | Single state object + render() | Simple, predictable, easy to trace |
| Storage | localStorage | Persistence without a backend |

---

## Project Structure

```
finance-dashboard/
├── index.html          # Complete app — all HTML, CSS, JS in one file
└── README.md           # This file
```

---

## Design Decisions

### Single File Architecture
Chosen deliberately for this evaluation. Benefits:
- Zero setup friction for reviewer
- Demonstrates ability to structure code without framework scaffolding
- Everything is readable and traceable in one place

### Dark Theme
- Reduces eye strain for finance apps (long sessions)
- Higher visual contrast for numbers and charts
- Professional, modern aesthetic

### Seeded Random Data
Mock data uses a seeded random function — so data is **consistent** across page loads (same every time) but looks realistic.

### Role Simulation
Roles are stored in JS state. Switching roles immediately re-renders the entire UI, showing/hiding action buttons and controls. This mirrors how a real app would conditionally render based on auth context.

---

## Mock Data

- **6 months** of transactions: Nov 2024 — Apr 2025
- **85,000/month** salary base
- Random freelance + investment income
- Realistic expense distribution across 7 categories
- ~15–20 transactions per month = ~100+ total transactions

---

## How Requirements Are Met

| Requirement | Implementation |
|-------------|----------------|
| Summary cards | ✅ Balance, Income, Expenses, Savings |
| Time-based visualization | ✅ Bar chart — monthly income/expense/savings |
| Categorical visualization | ✅ Donut chart — spending by category |
| Transaction list | ✅ Full table with all fields |
| Filtering | ✅ Search + Type + Category + Month filters |
| Sorting | ✅ Sort by date, amount, category |
| Role-based UI | ✅ Admin vs Viewer with dropdown toggle |
| Insights | ✅ Top category, savings rate, MoM comparison, avg expense |
| State management | ✅ Centralized state object with setState pattern |
| Responsive design | ✅ Sidebar collapses on mobile, cards reflow |
| Empty states | ✅ "No transactions" shown when filters return nothing |
| Dark mode | ✅ Full dark theme by default |
| Data persistence | ✅ localStorage sync on every mutation |
| Export | ✅ CSV download |
| Animations | ✅ Modal fade-in, toast slide-up |

---

## Screenshots

Open `index.html` to see:
1. **Dashboard** — summary cards + charts + recent transactions
2. **Transactions** — filterable/sortable table with admin actions
3. **Insights** — category breakdown + monthly comparison table

---

## Author

Shubham Rajput — built for Cyncly frontend evaluation assignment.
