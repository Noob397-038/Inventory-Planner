# Inventory Planner

A free, fast calculator that answers two questions for any stocked item: **how much to order** and **when to order it**. It also shows what the plan costs each year and what a different service level would change.

**Live:** https://noob397-038.github.io/Inventory-Planner/

![Inventory Planner, item planner tab](docs/shot-item-desktop.png)

## What it does

| Tab | What you get |
| --- | --- |
| **Item planner** | Economic order quantity (EOQ), reorder point, safety stock, orders per year, average stock, fill rate, yearly cost split, a cost-against-quantity chart, a stock-over-time chart, and a service level comparison table. Optionally compares your current order quantity with the best one. |
| **Price breaks** | Enter a supplier's quantity discounts and see which price and order quantity give the lowest total yearly cost. |
| **ABC analysis** | Paste or load a list of items (name, annual demand, unit cost) and get a ranked list, Pareto chart and A/B/C classes. |
| **Method** | The formulas and the assumptions behind them, in plain language. |

Other things worth knowing:

- Safety stock accounts for variation in both demand and lead time.
- Fill rate is worked out with the normal loss function, so you see the share of units served from stock, not only the chance of avoiding a stockout.
- Plans can be shared with a link (your numbers are stored in the page address), exported as CSV, or printed.
- Runs entirely in the browser. Nothing is uploaded and there is no tracking.
- Works on phones, keyboard friendly, no dependencies, no build step.

![ABC analysis](docs/shot-abc.png)

## The maths

```
EOQ              Q  = sqrt(2 * D * S / H)
Safety stock     SS = z * sqrt(L * sd^2 + d^2 * sL^2)
Reorder point    R  = d * L + SS
Yearly cost      D/Q * S  +  (Q/2 + SS) * H  +  D * unit cost
Fill rate        1 - sigma * G(z) / Q       (G = normal loss function)
```

D annual demand, S cost per order, H holding cost per unit per year, d average daily demand, L lead time in days, sd daily demand standard deviation, sL lead time standard deviation in days, z the normal score for the service level.

The normal score uses Acklam's inverse normal approximation (relative error about 1e-9). The normal distribution uses the Abramowitz and Stegun erf approximation (error below 1.5e-7).

**Assumptions:** steady average demand with roughly normal variation, constant costs over the year, continuous review with a fixed order quantity (a Q, R policy), holding cost charged on safety stock as well as cycle stock, and no stockout cost in the totals.

## Run it

It is plain HTML, CSS and JavaScript modules.

```bash
git clone https://github.com/Noob397-038/Inventory-Planner.git
cd Inventory-Planner
npm start            # serves http://localhost:8000 (needs Python 3), or use any static server
npm test             # runs the calculation tests (Node 18 or newer)
```

The calculations are in [`js/calc.js`](js/calc.js) with no browser code, so they can be reused in other projects. The tests in [`tests/calc.test.js`](tests/calc.test.js) check them against textbook values, brute-force searches for the price-break optimum, and edge cases.

## Project layout

```
index.html        page
css/style.css     styles
js/calc.js        calculations (pure functions)
js/charts.js      small SVG chart helpers
js/app.js         page logic
tests/            node:test suite
assets/fonts/     self-hosted fonts
```

## Publish it yourself

Settings, Pages, deploy from the `main` branch, root folder.

## Next

A Windows desktop version with more detailed features (multi-item plans, saved scenarios, Excel import and export) is planned. A companion tool, [Freight Planner](https://github.com/Noob397-038/Freight-Planner), covers container fit and transport mode comparison.

## Licence

MIT. See [LICENSE](LICENSE).

Built by [Syed Hasibul Alam Siam](https://noob397-038.github.io/Hasibul_Alam_Siam/).
