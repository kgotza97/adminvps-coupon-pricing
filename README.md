# adminvps coupon: which codes are still live, what Promo VPS really costs, and the prepay discount that needs no code

No coupon site can prove that an adminvps coupon will clear at checkout today, and the biggest claims on those pages contradict each other by a factor of two. The discount that does exist, and that shows up in AdminVPS's own billing tables, is the prepay one: **10% off a 6-month term, 15% off 12 months, 20% off 24**. On the Promo VPS that turns ₽499 a month into **₽9,581 for two years**, about ₽399 a month.

Below are the plans I could tie to a real price, the specific reason the 60% and 50% codes don't survive a second look, and the clauses that decide whether the cheap number holds at renewal: AdminCoin expiry, the migration bonus exclusions, and the automatic charge 14 days before your term ends.

> **Quick pick**
> - Running one production server and want the lowest verified monthly cost: **Promo VPS, ₽499/month, or ₽9,581 prepaid for 24 months** (≈₽399/month).
> - One small site or a test box: **Lite VPS from ₽349/month**.
> - Windows or a heavier workload: price it in the configurator first. The entry Windows plan is listed at ₽1,499/month.
> 👉 [See the current Promo VPS price and the 24-month total](https://my.adminvps.ru/aff.php?aff=33601)

## What the plans cost, and where the price list stops

Every figure below is in rubles, because that is the only currency AdminVPS bills in. The prepaid column is the total for the whole term, not a monthly rate.

| Plan | Configuration | Monthly | Prepaid total (6 / 12 / 24 months) | Order |
| --- | --- | --- | --- | --- |
| Lite VPS | 1 vCPU, 1 GB RAM, 15 GB NVMe | from ₽349 | varies by location and clock speed | [ Lite VPS](https://my.adminvps.ru/aff.php?aff=33601) |
| Promo VPS | 1 vCPU, 2 GB RAM, 30 GB NVMe | ₽499 | ₽2,695 / ₽5,090 / **₽9,581** | [ Promo VPS](https://my.adminvps.ru/aff.php?aff=33601) |
| Micro | 2 vCPU, 2 GB RAM, 60 GB NVMe | ₽1,299 | ₽7,015 / ₽13,250 / ₽24,941 | [ Micro](https://my.adminvps.ru/aff.php?aff=33601) |
| Start | 2 vCPU, 4 GB RAM, 80 GB NVMe | ₽1,699 | ₽9,175 / ₽17,330 / ₽32,621 | [ Start](https://my.adminvps.ru/aff.php?aff=33601) |
| Standart | 4 vCPU, 8 GB RAM, 120 GB NVMe | ₽3,299 | ₽17,815 / ₽33,650 / ₽63,341 | [ Standart](https://my.adminvps.ru/aff.php?aff=33601) |
| Custom configurator | set by your spec | set by your spec | 5% off 6 months, 10% off 12 months | [ Build a custom VPS](https://my.adminvps.ru/aff.php?aff=33601) |

The ₽349 Lite figure is the cheapest configuration on the list. Lite is sold in several locations and at different CPU clocks, and other locations cost more, so treat ₽349 as the entry point rather than a universal price.

I could not verify complete official pricing for the Windows line, the Powerful series, dedicated servers, or the individual Web Hosting tiers, so those rows aren't in the table. A few leads from current listings, all worth confirming in the configurator before you rely on them:

| Lead | What's listed | Caveat |
| --- | --- | --- |
| Windows entry plan (WIN1) | ₽1,499/month, 2 vCPU / 2 GB / 40 GB NVMe | From price trackers that mirror the tariff pages; the rest of the Windows range isn't published in a form I could check |
| Dedicated servers, Finland | from ₽8,149/month | Undated third-party listing, a starting point only |
| ispmanager lite | first month of the panel licence free on the 3.6 GHz and 5.0 GHz tariff rows | Covers the licence, not the server rent |

## Three discounts, one invoice

AdminVPS runs three discount mechanisms, and they don't all stack.

**Term discount.** Choosing a 6-, 12- or 24-month billing period applies the discount automatically when you pick the cycle. Standard VPS plans get 10%, 15% and 20%. The custom configurator gets less: 5% at 6 months and 10% at 12 months, with no 24-month rate published.

**Promo code.** A separate field on the Review and Payment page. Coupon sites call these coupons, promo codes or promo actions; the checkout treats them as one thing.

**AdminCoin.** Loyalty rubles, 1 AdminCoin = ₽1. It cannot share an invoice with a promo code, it has to cover the entire invoice (no partial payment, no combining with account credit), it expires **90 calendar days** after it's credited, and it doesn't apply to domain registration or renewal, dedicated servers, or balance top-ups. Ruble invoices only.

That third mechanism is where people lose money without noticing. If you're holding AdminCoin from a migration bonus or a referral, applying a promo code on the same order fails, and a balance that can't cover a full invoice in one go is unusable on that invoice. Other discounts get calculated before the system checks whether AdminCoin can cover what's left.

## The 60% and 50% codes: what the coupon sites claim

Here is what five coupon pages currently say about the same brand, and what undermines each one.

| Page and date | Biggest claim | What weakens it |
| --- | --- | --- |
| Dated 9 Nov 2026, checked 1 Dec | 60% off sitewide; 50% off Web Hosting and VPS | Only two offers, no conditions explained |
| Updated 7 Dec 2026 | 60% on hosting and VPS, 30% on all tariffs, 30% first month, second month free | Code strings are masked in the table (`ADM*****`, `VDS*****`) and don't match the codes shown elsewhere on the page |
| Dated 18 Nov 2026 | 60% sitewide, 50% on any plan, 30% on web hosting | All three are filed under "expired 25 Oct 2026", which is the useful part of the page |
| No date, everything marked ongoing | 60% one-time, 32% first order, 30% exclusive plans | No verification date on any row |
| Verified Dec 2026 | 30% off first month | Its own terms say monthly billing only, not valid on 6- or 12-month terms |

Three things are wrong with this picture beyond the obvious disagreement. The percentages don't match across pages. The code strings differ from site to site. And at least one page masks the codes it lists, which means even the site publishing them isn't showing you what to paste.

Then there's the arithmetic problem. A 60% sitewide code would undercut the provider's own 20% prepay discount so heavily that nobody would ever prepay, and the prepay table is the offer AdminVPS puts on its own tariff pages. The one page that separates live offers from dead ones puts the 60%, 50% and 30% sitewide codes in the expired column with a 25 October 2026 date.

Treat any code you find as a lottery ticket. Try it if you like, don't budget around it, and don't pay for a longer term on the assumption that a 60% code will apply at checkout.

## Entering a code, and the conditions attached

The mechanics are simple and the same for every code:

1. Pick the plan and the location.
2. Choose the billing period. The term discount is applied at this step, with no code needed.
3. Continue to the Review and Payment page.
4. Paste the code into the promo-code field, click Apply, and wait for the confirmation that the discount has been applied.
5. Place the order.

Conditions that show up in the terms of the offers actually being advertised:

- First-month discounts are typically limited to monthly billing. Once you move to a 6- or 12-month term, the term discount replaces them rather than stacking on top.
- The "second month free" style offers are restricted to new customers in specific countries (Russia, Belarus, Kazakhstan, Ukraine in the version I checked).
- The panel code gives you the first month of ispmanager lite free on the 3.6 GHz plans. It covers the licence, not the server rent, so it doesn't change the ₽499 figure.
- A code and AdminCoin can't sit on the same invoice, so decide which one you're using before you reach checkout.

If you'd rather skip the code hunt and price the term discount directly: 👉 [open the Promo VPS order page and switch the billing period](https://my.adminvps.ru/aff.php?aff=33601).

## What the terms do to month two and beyond

**Renewal timing.** The invoice is issued **14 days before** the service expires, with a first charge attempt at that point. If the charge fails, it's retried weekly, three more times.

**Card verification.** Attaching a card triggers a temporary ₽15 charge, returned within 3 banking days. Russian-issued Visa, MasterCard and MIR are accepted.

**Withdrawals.** Eligible balance withdrawals are transferred within **14 banking days**, back to the card used for payment. Past 350 days from payment you need a written application and your own bank account. Business accounts need full account-holder details and a signed reconciliation statement. Any part of a bill covered by AdminCoin is never paid out as cash, and refunds are calculated on the money you actually paid.

**Cancellation.** Immediate cancellation takes effect within 24 hours, with the remaining refundable amount returning to your account balance the next day. You can withdraw the request until 07:00 the following day.

**Plan changes.** Upgrades are billed for the difference in the current period and require any outstanding invoice to be cleared first. Hosting upgrades activate automatically after payment. A VPS upgrade needs a ticket, and the restart can take 5 to 10 minutes. A VPS downgrade means a new service and moving your data across.

**Payment fees.** Zero commission is listed for Russian and foreign cards, SBP, YooMoney, bank transfer and cash. Sberbank Online carries 1.5% and is for individuals only.

**What's free.** A 7-day trial, an SSL certificate, a .ru or .рф domain with eligible hosting orders, and migration handled by support except on the Lite plan.

## The migration bonus excludes the two plans you're most likely to buy

The migration offer gives two free months when you move in and pay for eligible hosting or VPS for at least a year. Promo hosting, **Lite VPS and Promo VPS are excluded**. Those are the two cheapest plans on the list above, which makes the headline "two months free" irrelevant if you're buying the plan most readers should buy.

The rest of the conditions are just as tight. Compensation for unused balance at your old host is paid in AdminCoin, capped at **₽1,000**. Your previous account must have been registered at least 15 days before the migration request. One transferred service and one balance transfer per AdminVPS account. Bonus Club has to be activated before anything is credited. Self-managed migrations need the bonus request within 10 days of the transfer. And the migration promotion can't be combined with other promotions.

## Who should skip AdminVPS

Three groups, honestly.

If you want a single small site with a control panel and a bundled domain, the VPS route is more machine than you need, and I couldn't verify the Web Hosting tier pricing well enough to recommend a specific tier here. Look at shared hosting instead, from this provider or another.

If ruble billing is a problem, stop. Every transaction is processed in rubles, refunds go back to the original card, and withdrawals after 350 days need paperwork and a bank account in your name. Businesses need signed statements.

If you need a firm quote for Windows, the Powerful series or a dedicated server before you commit, the public pages don't give you enough. Build the configuration and read the live price, and don't take a third-party listing as the number you'll be charged.

## What to do at checkout

- One small project, lowest risk: **Lite VPS, from ₽349/month**, monthly billing, no long commitment.
- A production server you intend to keep: **Promo VPS, ₽9,581 for 24 months**, which is ₽399/month equivalent.
- More RAM than that: **Micro at ₽1,299** or **Start at ₽1,699** monthly, with roughly 20% off at the 24-month term.
- Windows: open the configurator first. WIN1 is listed at ₽1,499/month, and the rest of the range needs a live quote.

Two things to confirm on the payment page before you press the button. First, whether the code you're trying replaces the term discount or stacks with it, since on longer terms the code usually loses. Second, whether an AdminCoin balance is sitting on your account, because that will block the promo-code field and force you to choose one or the other.

👉 [Price your term on the AdminVPS order page](https://my.adminvps.ru/aff.php?aff=33601) and check the prepaid total against the monthly rate before you commit.
