# Growth Audit — The Independent

**Live:** https://bterzic123.github.io/independent-flow-rebuild/

Five ranked ideas, plus a clickable prototype of The Independent's first launch and its Become a member screen, rebuilt in the app's own design. Three phones, one per ad group: Meta's £1 feed, Google's membership-perks video and Google's puzzles ad.

## The five ideas

| # | Idea | Screen | Expected effect |
| :-- | :-- | :-- | :-- |
| 1 | Turn “Personalise your feed” into the real picker | Topics | CR +8–20% |
| 2 | Name their topics on Become a member | Membership | CR +15–20% |
| 3 | Open on the tier the ad sold | Membership | ARPU +5–10%, CR +5–12% |
| 4 | Tick Annual and show the 45 € it saves | Membership | ARPU +10–15% |
| 5 | Put your 4.5 stars next to the plans | Membership | CR +10–15% |

Impact ranges are Adapty's expected effect from teardowns and A/B tests across subscription apps, not measured lift for The Independent.

## Grounding

Screens, copy, prices and the membership list come from The Independent iOS app as recorded in November 2026 (euro storefront). The rating (4.5 from 9K ratings) is from the UK App Store listing. “Most popular” on All Access and the member quote come from independent.co.uk/subscribe. Ads and dates are as seen by Atlas (AppMagic ad intelligence). Savings arithmetic: 12 × 12,00 € − 99,00 € = 45,00 €; 12 × 17,00 € − 149,99 € = 54,01 €.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/ (add `?view=proto` to land on the prototype).

Prepared by Adapty · [Book a demo](https://calendly.com/d/cty4-37z-zqj)
