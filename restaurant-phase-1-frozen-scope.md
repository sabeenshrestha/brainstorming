# Restaurant platform · Phase 1 frozen scope

**Dine-in service and feedback | Frozen 4 December 2026 | Version 1.0**

This file is the agreed Phase 1 baseline for the pilot at one venue. It incorporates the live kitchen dashboard from roadmap v1.1 and the final service exceptions agreed during brainstorming. Use it as the starting point for the Phase 1 PRD.

**Pilot outcome.** Guests can order and pay at their table, receive their food and leave feedback without creating an account. Kitchen staff know what to prepare, runners know where each dish goes, and managers can see where service needs attention.

## Pages and capabilities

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

## Live kitchen queue filters

| Filter | Dishes included |
|---|---|
| All active orders | Paid orders with at least one dish still to be served. Count each order once. |
| Yet to be sent | Paid dishes awaiting dispatch to the kitchen. |
| Sent to kitchen | Dispatched dishes awaiting preparation. Show whether the station has acknowledged receipt. |
| In preparation | Dishes the kitchen has started and has yet to mark ready. |
| Out of kitchen | Finished dishes ready for a runner to collect. Marking a dish served removes it from the active queue. |

Show a distinct order count and a dish quantity for each filter. An order can appear in several filters when its dishes are at different stages. Count each dish in only one stage. **Outstanding dishes** is the sum of all four active stages, including dishes ready to serve. Served and cancelled quantities leave the active queues. A pending refund does not keep a cancelled dish in the outstanding total.

**Dashboard check.** Table 12 orders three mains. When two are ready and one is cooking, All active orders shows one order and three outstanding dishes. Out of kitchen shows two dishes and In preparation shows one. Once the runner serves the two ready dishes, one outstanding dish remains.

## Pilot acceptance checks

**End-to-end service.** Two guests at Upstairs Table 12 pay independently. One phone loses Wi-Fi after payment. Refreshing recovers the original order. The kitchen receives each paid order once, drinks can go out before mains, and the runner delivers to Table 12. A guest scans the feedback QR and the manager can find and resolve the case.

**Immediate help and anonymous feedback.** A guest reporting a missing dish can request help at the table. After the meal, a guest can leave anonymous feedback and receive a reference. If the email fails, the saved case remains available in the manager’s inbox for follow-up and the email can be retried.

## Service exceptions included in the freeze

| Situation | Agreed behaviour | Pilot check |
|---|---|---|
| Manager pauses dine-in ordering | A manager can pause and resume new orders. Show the pause on the guest menu and at checkout. Existing paid tickets continue through service and guests retain access to their confirmations. | Pause while one guest has a cart and another has paid. The first sees the pause before paying. The second order reaches the runner. Resume and verify new orders can be placed. |
| An item sells out or its price changes | Recheck availability and price before taking payment. Identify the affected item, preserve the rest of the cart and show the revised total for the guest to confirm. | Mark the last special sold out while it is in a cart. The guest can remove it and pay for the remaining dishes. A price change likewise requires confirmation of the new total. |
| The kitchen cannot fulfil a paid dish | Authorised staff can cancel an individual dish, record who cancelled it and why, and notify the relevant kitchen station and runner. Track any partial refund separately from preparation. | Cancel one of three outstanding mains. Two remain outstanding immediately, and staff can see whether the refund is pending or complete. |
| A kitchen screen disconnects | Show the station’s connection status and last update on the dashboard. Flag paid tickets awaiting acknowledgement. Restore outstanding tickets once when the screen reconnects. | Disconnect a station before it acknowledges a paid ticket. The manager sees the waiting order. After reconnection, the cook sees one ticket and the guest keeps the same order reference. |
