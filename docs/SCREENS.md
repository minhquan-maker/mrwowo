# What each page does

## Product site — `index.html`

Short and clean: header (EN/VI, Shop, Seller console) → hero with a **live lot record** driven by the real engine
(price steps down, stops at the floor, orders post to one ledger, the lot pulls itself at the safety line) →
two entry cards (Seller console / Shop) → portfolio figures computed over the 15 sample lots → 4 steps →
3 guarantees → FAQ + contact form (stored locally, sent nowhere).

## Seller console — `seller.html`

Dark sidebar, one slim time bar (0–60 days, ▶ to play), then one screen at a time:

| # | Screen | Route | Highlights |
|---|---|---|---|
| 1 | **Rules** | `#/luat` | Price floor, discount cap, per-buyer limit, brand display per channel, excluded regions, safety line (dry 30 / chilled 7 days, fresh refused), cost assumptions. Sticky preview: price steps on a sample lot and the effect on net recovery *before* saving |
| 2 | **Lots** ⭐ | `#/lo-hang` | KPI strip; zone filter with counts; search; category; **sortable table** (product, days left, stock, current price, value, action, status — click a header, click again to reverse) or cards. Click a lot for the side sheet: facts, price chart, reasons, rule checks |
| 3 | **Approvals** | `#/duyet` | One compact row per lot: action (★ = recommended), rule state, projected net vs current practice, Reject / Approve. **Details** opens the manual discount, note and every rule check. Anything outside the rules is locked and the attempt is logged |
| 4 | **Channels** | `#/kenh/:lot` | One lot → five doors (mini-mart, Zalo group-buy, partner app *(illustrative)*, **mrwowo shop**, charity). Split bar, editable allocation table, **unified ledger** where shop orders are marked |
| 5 | **Report** ⭐ | `#/bao-cao/:lot` | Headline **net recovery** vs current practice; per-lot bars (sort by uplift / net / days); lot record with tabs (overview, cash, sales, documents, log); CSV / JSON / print; full decision log |

Shared: **operator** picker (two approvers + a view-only chief accountant), **3-minute demo script** (8 steps),
⋮ menu: *reset to the demo scenario*, *start from scratch*, *export CSV*, *high contrast*. On phones the lot table
becomes cards and the sidebar becomes a drawer.

## Shop — `shop.html`

A plain storefront — no seller tools:

- Only lots that are **approved for sale**, above the safety line, past any transfer transit, in a region that is not
  excluded, and with stock left in the **shop allocation** are listed.
- Price = the same engine price for the `shop` channel on the simulated day (never below the floor). Each card shows
  best-before, the **next price drop** or *Lowest price*, and *Only N left*.
- Category chips, search, sort (featured, price ↑/↓, biggest discount, best-before soonest/latest), saved items.
- Product sheet: facts, why it is discounted, the full **price schedule** until it leaves the shop.
- Basket (quantity capped by the per-buyer limit and what is left), checkout (delivery or pick-up, region check —
  excluded regions cannot order), confirmation, order history. Delivery 15,000 ₫, free over 200,000 ₫. No payment.
- The DEMO bar on top moves the shared simulated day, so you can watch prices step down from the buyer side too.
