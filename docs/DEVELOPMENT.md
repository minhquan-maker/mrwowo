# Development notes: mrwowo

## Code structure

```
mrwowo/
├── index.html              Product site (landing)
├── seller.html             Seller console — 5 screens (hash routing)
├── shop.html               Buyer storefront
├── app.html                Redirect to seller.html (old links)
├── assets/
│   ├── css/
│   │   ├── base.css        Design tokens (zinc + emerald), reset, buttons, badges, forms, segmented control, sheet/modal, toast
│   │   ├── landing.css     Product site
│   │   ├── seller.css      Seller console + print styles
│   │   └── shop.css        Storefront
│   ├── js/
│   │   ├── data.js         Sample data (bilingual): owner, 15 lots, 5 channels, 8 actions, default rules, price steps
│   │   ├── engine.js       Pure business logic: price, recommendation, guard, simulation (incl. real orders), storefront, baseline, ledger
│   │   ├── i18n.js         EN/VI dictionaries, t()/tm(), locale formatting, DOM translation, language switch
│   │   ├── ui.js           SVG icons, product pack art, toast, count-up, safe localStorage, high contrast, downloads
│   │   ├── store.js        Shared demo state + localStorage + cross-tab sync (rules, decisions, splits, orders, log, day)
│   │   ├── seller.js       The 5 seller screens, lot sheet, chart, exports, demo script
│   │   ├── shop.js         Storefront: listing, product sheet, basket, checkout, orders
│   │   └── landing.js      Live lot record, figures, contact form
│   └── img/favicon.svg
├── docs/
│   ├── DEMO-SCRIPT.md      3-minute talk track + Phase 0 interview questions
│   ├── BUSINESS-RULES.md   What the engine enforces
│   └── vi/                 Vietnamese versions of both
├── tests/
│   ├── engine.test.js      32 engine tests (node:assert, no dependencies)
│   └── i18n.test.js        8 dictionary / rendering tests
├── package.json            Convenience scripts only — no dependencies
└── vercel.json             Static-site config
```

**Principles**

- `engine.js` and `data.js` are **pure** and run in the browser (`window.Mrwowo.*`) and in Node (`require`) — testable without a browser.
- The engine never produces text: reasons and checks are `{ key, vars }` messages translated by `i18n.js`.
- `seller.js` and `shop.js` hold no business rules; every price and number comes from the engine. The landing calls the same engine, so its figures match the console.
- The seller and the shop share one state (`store.js`); a `storage` event re-renders the other tab when something changes.
- No framework, no bundler. Script order: `data → engine → i18n → ui → store → seller | shop`, and `data → engine → i18n → ui → landing`.
- `localStorage` is always wrapped in `try/catch` (`ui.storage`) — the pages still work in private mode.

### Browser storage

| Key | Content |
|---|---|
| `mrwowo.demo.v1` | `{ v, anchor, day, persona, rules, decisions, allocations, orders, log, ui, shop, tour }` — shared by seller and shop |
| `mrwowo.lang` | `en` or `vi` |
| `mrwowo.leads` | Contact requests from the landing form |
| `mrwowo.contrast` | High contrast on/off |

`anchor` is the date the demo was first opened; expiry = `anchor + days left`, so dates always look current.
Reset from the ⋮ menu or by clearing `mrwowo.demo.v1`.

## Internationalisation

- Default language is **English**; `?lang=vi` or the **EN / VI** switch changes it, and the choice is stored in `mrwowo.lang`.
- Static HTML uses `data-i18n="key"`, `data-i18n-html="key"` (dictionary content only) and `data-i18n-attr="aria-label:key;…"`.
- Dynamic UI uses `I.t(key, vars)`; engine messages use `I.tm({ key, vars })`, which resolves lots, warehouses, channels, units and money.
- Money: `8,500 ₫` / `343.8M ₫` in English, `8.500 đ` / `343,8 tr đ` in Vietnamese. Dates: `27 Nov 2026` / `27/11/2026`.
- The decision log stores message keys, not sentences — switching language re-renders the whole history.
- `tests/i18n.test.js` fails if EN and VI keys or `{placeholders}` diverge, if a key used in HTML/JS is missing, or if any engine message renders with a leftover placeholder.

To add a string: add the key to **both** `DICT.en` and `DICT.vi` in `assets/js/i18n.js`, then run `npm test`.

## Sample data

15 dry lots (snacks, packaged drinks, personal care, household), VND prices, 24 to 120 days left,
four lots just past the safety line. Default proposals cover all 8 actions: hold & monitor, sell via channels,
step markdown, bundle, transfer stock, return to supplier, donate, documented disposal.

Five sample channels: **mini-mart chain**, **Zalo group-buy**, **partner app (illustrative)**, **mrwowo shop** (the buyer
storefront in this demo) and **charity partner**.

To use a real owner's data: edit `LOTS` in `assets/js/data.js` (each lot needs `qty`, `base`, `daysLeft`, `demand`,
`bulk`, `practice`, bilingual `name` / `unit` / `story`, …) and run `npm test` to confirm every invariant still holds.

## Deploy

It is a static site — push the folder to any static host (Vercel, Netlify, GitHub Pages, S3).
`vercel.json` sets `framework: null` and `outputDirectory: "."`.
