# Deals found

This file is a review queue, not a purchase list. It should contain only evidence-backed findings from an explicitly ordered search.

## Campaign metadata

- Campaign: `MuseAi-Black-Monday`
- Search date: `2026-12-03`
- Event phase: `Cyber Monday comparison`
- Category or item: `Software / SaaS · productivity & AI`
- Workers ordered: `0` (vendor-listed promo; human review)
- Reviewer: `pending`

## Ranked findings

### Taskade — yearly plans (`CYBER`)

- Product and exact variant: Taskade yearly subscription (Pro and other yearly plans; see vendor terms)
- Merchant, seller, and URL: Taskade · https://www.taskade.com/pricing
- Current price and estimated total cost: **30% off the first invoice** on yearly plans with code `CYBER` (example: Pro billed yearly lists at $120/year before code)
- Comparison or historical price: Standard yearly list pricing at https://www.taskade.com/pricing
- Discount/value calculation: 30% off first invoice (meets 15% minimum in `config.json`)
- Stock status: In stock (self-serve checkout)
- Promotion terms and expiry: New subscribers only. Yearly plans qualify. Max monthly also meets the $70 minimum. Monthly Starter, Pro, and Business do not. Enterprise and one-time license do not. Code `CYBER`. Ends **December 31, 2026** (2027-01-01 08:00 UTC). Limited uses (500).
- UTC verification timestamp: `2026-12-03T22:50:00Z`
- Evidence links or excerpts: Vendor pricing page; machine-readable record at `data/deals/taskade-cyber.json`
- Verification status: `needs_live_check` (promo applied at checkout; run `python3 scripts/main.py verify --deal-json data/deals/taskade-cyber.json` locally)
- Score and unresolved risks: Strong value on qualifying yearly plans; confirm eligibility at payment page
- Human review decision: `pending`