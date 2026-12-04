# Restaurant platform — roadmap and planning history

**Brainstorm project · 4 December 2026 · Version 1.1**

**Planning checkpoint.** The owner accepted the six-phase roadmap and page ideas below as the baseline for the next discussion. The project is at feature-discovery stage. Detailed requirements, workflow diagrams, navigation, technology choices and delivery dates are still open.

## How the scope evolved

1. **Original vision.** Guests scan a table QR, choose food and pay. Confirmed payments release orders to the kitchen. Waiters focus on serving meals and clearing tables. The broader vision includes online and future mobile ordering, email, loyalty, discounts, videos on different floors, scheduled advertising and front-counter menu boards.
2. **Operational additions.** A runner queue connects each dish to its destination. A shared catalogue keeps prices and availability consistent. Staff can assist guests, handle exceptions and recover interrupted orders.
3. **Owner additions.** A separate QR collects feedback and complaints for a configurable email inbox. The platform will have its own POS and record stock purchases, dine-in and online sales, and advertising income. A dedicated accounting product remains a future option.
4. **Roadmap decision.** Pilot a complete service at one venue first. Capture financial records as each channel launches so the later finance module can use the original transactions.

5. **Phase 1 dashboard addition.** Managers, admins and super admins need a live view of kitchen queues during service.

## Phase 1 — Dine-in service and feedback

| Page or workspace | Capabilities |
|---|---|
| Venue settings and permissions | Configure hours, floors, tables, stations and the feedback email. Define access for super admins, managers, kitchen staff and runners. Audit price changes, refunds and settings updates. |
| Table QR management | Issue an ordering QR per table. Show venue, floor and table before checkout. Let staff correct or transfer a table assignment. |
| Menu catalogue | Categories, photos, descriptions, prices, sizes, required choices, extras, meal deals, dietary and allergen information, and timed menus. Mark an item or modifier sold out across channels. |
| Guest menu, cart and checkout | Allow guest orders, quantities and modifiers. Guests at one table can pay independently and order additional rounds. Show the final total before payment. |
| Confirmation, receipts and refunds | Track pending, failed and successful payments separately from food status. Recover the original order after a refresh. Support receipts, payment lookup and authorised full or partial refunds. |
| Kitchen displays | Route confirmed paid items to grill, fryer, bar or other stations. Show modifiers, notes and waiting time. Track acknowledgement, preparation and readiness. Give the expediter a whole-order view. |
| Live kitchen queue dashboard | Managers, admins and super admins can view queues for venues they manage. Show one row per paid order with its table, order reference, waiting time and dish quantities by stage. Update as kitchen and runner staff record progress. |
| Runner queue and service requests | Show ready dishes, outstanding items and destination table. Mark partial deliveries served. Guests can request water, clearing or help. Staff can assist with ordering and investigate unacknowledged paid orders. |
| Feedback form and inbox | A separate QR opens a short form for food or service complaints, suggestions and compliments. Allow anonymous submissions and optional contact, table or order details. Save the case, issue a reference and email the configured recipient. Track New, In progress and Resolved. Retain cases when email fails and allow retry. Link guests who need help immediately to floor staff. |

### Live kitchen queue filters

| Filter | Dishes included |
|---|---|
| All active orders | Paid orders with at least one dish still to be served. Count each order once. |
| Yet to be sent | Paid dishes awaiting dispatch to the kitchen. |
| Sent to kitchen | Dispatched dishes awaiting preparation. Show whether the station has acknowledged receipt. |
| In preparation | Dishes the kitchen has started and has yet to mark ready. |
| Out of kitchen | Finished dishes ready for a runner to collect. Marking a dish served removes it from the active queue. |

Show a distinct order count and a dish quantity for each filter. An order can appear in several filters when its dishes are at different stages. Count each dish in only one stage. **Outstanding dishes** is the sum of all four active stages, including dishes ready to serve.

**Dashboard check.** Table 12 orders three mains. When two are ready and one is cooking, All active orders shows one order and three outstanding dishes. Out of kitchen shows two dishes and In preparation shows one. Once the runner serves the two ready dishes, one outstanding dish remains.

**Pilot acceptance test.** Two guests at Upstairs Table 12 pay independently. One phone loses Wi-Fi after payment. Refreshing recovers the original order. The kitchen receives each paid order once, drinks can go out before mains, and the runner delivers to Table 12. A guest scans the feedback QR and the manager can find and resolve the case.

## Phase 2 — First-party POS and stock

| Page or workspace | Capabilities |
|---|---|
| Staff POS and tabs | Counter, takeaway and table orders use the same menu and kitchen queue. Support item search, modifiers, notes, open tabs, pay-after-service, transfers, split bills, cash/card, receipts, approved voids and refunds. |
| Shift and till management | Staff sign-in, opening float, cash movements, closing count and discrepancies. Define terminal, printer, cash drawer and internet-outage workflows for the pilot hardware. |
| Purchasing and receiving | Suppliers, purchase orders, units, prices, invoice references, partial deliveries and discrepancies. Record quantities ordered and received separately. |
| Stock and recipes | Opening balances, stocktakes, waste, spoilage, adjustments, reasons and low-stock alerts. Add recipe mappings, unit conversions, yields and portions after receiving and physical counts are reliable. |
| Manager dashboard | Daily sales by channel and payment method, refunds, popular items, preparation time, cash differences and wastage. |

## Phase 3 — Online pickup and customer engagement

| Page or workspace | Capabilities |
|---|---|
| Ordering website and pickup queue | Mobile-friendly guest checkout, pickup now or later, pickup number, promised time, tracking, ready notification and collection. Set holiday hours, capacity and time slots. Pause pickup independently of dine-in. |
| Email settings and history | Registration, order confirmations, receipts, pickup, refunds, rewards and staff alerts. Configure recipients and inspect, retry or resend messages. Reuse pilot email delivery. |
| Customer profiles | Optional accounts, history, favourites, communication preferences and claiming an eligible guest purchase. Recognise identified customers across ordering channels. |
| Discounts and codes | Automatic or code-based offers, fixed or percentage amounts, qualifying items, channels, minimum spend, dates, stacking and usage limits. Show and record the applied discount. |
| Loyalty and rewards | Visit counts, cumulative spend, tiers, expiry, redemption and refund treatment. Decide when multiple orders count as one visit. |

Illustrative rule: spending $300 earns 10% off a future food order. Loyalty tracks progress and issues the reward. Promotions determines where and when it can be redeemed. The amounts remain configurable.

## Phase 4 — Screens, video and advertising

| Page or workspace | Capabilities |
|---|---|
| Screen registry and player status | Assign one player URL or pairing code per display. Group by venue, floor or zone. Preview before publishing, cache content, revoke individual URLs and compare scheduled content with reported playback and last check-in. |
| Menu boards | Assign layouts, menu sections and schedules to each front-counter display. Display live prices and availability from the shared catalogue. |
| Media library and playlists | Upload video, schedule different playlists upstairs and downstairs, and allow temporary manager overrides. |
| Ad campaigns and bookings | Schedule campaigns at restaurants or partner shops by screen, date and time. Define overlap priority, fallback content and partner access. Track advertisers, agreed price, actual playback, invoices and payment status. |

## Phase 5 — Finance and accounting integrations

- **Sales and income.** Trace dine-in, POS and online sales to line items, discounts, taxes, payments, venue and refunds. Track ad invoices, receipts and outstanding balances by campaign.
- **Bills and expenses.** Link supplier invoices, goods received, operating expenses, supporting documents and payment status. A delivery and its invoice represent one purchase.
- **Reconciliation and daily close.** Match card transactions, refunds and fees to payouts, and till counts to expected cash. Link deposits to underlying sales to avoid counting revenue twice.
- **Reporting and export.** Sales by channel, ad revenue, supplier spending, stock valuation, estimated margins and accountant-friendly exports. Choose an accounting integration based on the pilot venues' needs.

## Phase 6 — Expansion options

- **iPhone and Android apps.** Reuse ordering and loyalty services for favourites, repeat orders, balances and push notifications.
- **Multi-venue administration.** Central menus with local prices and availability, venue permissions, stock transfers, consolidated reporting and campaigns across venues.
- **Feedback team workspace.** Assignment, internal notes, escalations, response times and recurring issues by venue, dish or shift.
- **Additional service models.** Delivery and dispatch, reservations and waitlists, kiosks, gift cards and catering pre-orders.
- **Dedicated accounting app.** Evaluate a ledger, bank reconciliation, payables, receivables, adjustments, period closing and accountant review. Define tax-reporting outputs with an Australian accountant before scoping this product.

## Open decisions for the PRD

- Which venue, stations, payment provider and devices will the pilot use? If all orders must appear in one kitchen queue, bring counter ordering or an existing POS connection into Phase 1.
- Is selling advertising a launch objective? If so, move one URL-controlled player, scheduling and playback history into the pilot.
- Who monitors the feedback inbox, handles live service requests and approves refunds?
- Which loyalty thresholds, visit rules and accounting outputs fit the first venues?

## Resume in a new chat

> Use the attached roadmap as our agreed brainstorming baseline. Draft the Phase 1 PRD with actors, pages, workflows, exceptions and acceptance criteria. Use the Table 12 scenario and include diagrams for order-to-kitchen and feedback handling. Preserve later phases and identify decisions that need my input.
