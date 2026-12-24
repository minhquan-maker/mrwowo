# mrwowo

**Clear short-dated stock, protect the price, keep a record for every lot.** A clickable demo for brand owners and distributors of packaged goods in Vietnam. It was built to be shown in interviews with one question: *"Would you pay for this?"*

![JavaScript](https://img.shields.io/badge/plain_JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![No dependencies](https://img.shields.io/badge/dependencies-none-10B981?style=flat-square)
![Languages](https://img.shields.io/badge/interface-EN_·_VI-18181B?style=flat-square)
[![Live demo](https://img.shields.io/badge/live_demo-059669?style=flat-square)](https://mrwowo.vercel.app)

![Seller console: every lot with days left, stock, current price and proposed action](docs/images/seller-lots.png)

> Every figure is sample data or an estimate. The brands, the distributor and the approvers are fictional, and the "partner app" channel is only an illustration: there is no partnership.

## The idea

Packaged goods close to their best-before date are usually dumped to jobbers or destroyed. mrwowo lets the owner set the rules once, then handles each lot inside them:

```mermaid
flowchart LR
    A["Owner sets rules<br/>price floor, discount cap,<br/>regions"] --> B["System proposes<br/>an action per lot"]
    B --> C["An authorised<br/>person approves"]
    C --> D["Stock goes out<br/>through 5 channels"]
    D --> E["Every order returns to<br/>one lot record"]
    E --> F["Report: money recovered<br/>vs. current practice"]
```

Three rules always hold: the price never goes below the floor, dry goods leave every sales channel 30 days before the date, and blocked attempts are logged too.

## Three pages, one shared state

| Page | For | What it does |
|---|---|---|
| `index.html` | Everyone | Product site with a live lot record |
| `seller.html` | Brand owner, distributor | Rules, lots, approvals, channels, report |
| `shop.html` | Shoppers | Browse approved lots, see when the price drops next, check out |

Buy something in the shop and the order appears in the seller's record within a second, even across tabs.

| Seller report | Shop |
|---|---|
| ![Report: net recovery against current practice, lot by lot](docs/images/seller-report.png) | ![Shop: approved lots with their discount](docs/images/shop.png) |

## Run it

No build step and nothing to install.

```bash
python3 -m http.server 8090
```

Then open `http://localhost:8090`. Add `?lang=vi` for Vietnamese. For the demo, open `seller.html` and `shop.html` side by side and follow the [3-minute script](docs/DEMO-SCRIPT.md).

**Tests** (40, Node.js 18+):

```bash
npm test
```

They check, among other things, that the price stays between the floor and the list price across 4,000 random combinations, that no unit is sold twice, and that the English and Vietnamese texts stay in step.

## Limits

- No backend, login or payment. Everything lives in the visitor's browser.
- Sell-through, costs and CO₂e are assumptions. A pilot has to replace them with the owner's real figures.
- One goods owner only, and no real channel is connected.

## Documents

| Document | Content |
|---|---|
| [Business rules](docs/BUSINESS-RULES.md) | Everything the engine enforces, and how net recovery is calculated |
| [Screens](docs/SCREENS.md) | What each page and screen does |
| [Development](docs/DEVELOPMENT.md) | Code structure, translations, sample data, deployment |
| [Demo script](docs/DEMO-SCRIPT.md) | 3-minute talk track and interview questions |
| Tiếng Việt | [Kịch bản demo](docs/vi/KICH-BAN-DEMO.md) · [Quy tắc nghiệp vụ](docs/vi/QUY-TAC-NGHIEP-VU.md) |

---

**Tiếng Việt.** mrwowo giúp hãng và nhà phân phối xử lý hàng cận date mà vẫn giữ giá và có hồ sơ từng lô. Đây là bản demo bấm được, mọi số liệu là dữ liệu mẫu hoặc ước tính. Chạy `python3 -m http.server 8090`, mở `http://localhost:8090/?lang=vi`.
