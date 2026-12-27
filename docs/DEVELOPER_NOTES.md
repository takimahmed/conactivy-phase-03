# Developer notes: Phase 3 (monetisation and expansion)

Scope from the PRD (section 13): paid Heatwaves, sponsored promotions and advertisements, advanced business recommendations, predictive analytics and forecasts, multiple business locations, expanded subscription packages.

## What this repo contains
- `screens/`: 51 new business screens (rows 33 to 36) and the admin screens for Phase 3 controls (sponsored ads, locations, add-ons and trial).
- See `SCREENS.md` and `CLIENT_REQUIREMENTS.md`.

## Requirement to screen map
| PRD item | Design |
|---|---|
| Paid Heatwaves | Planner, repeat, map preview, result (ROI) |
| Sponsored promotions and ads | Goal, creative, audience, budget, review, payment, sent, results, stop, rejected, rules, billing |
| Business recommendations | Tips list, tip detail, done |
| Forecasts | Forecast with a range, by day and month, "not enough data" state, goals, alerts |
| Multiple locations | Switch location, add (3 steps), overview, compare, team and roles per place, edit, remove |
| Subscription packages | Packages and comparison, upgrade with payment, downgrade, usage, add-ons, invoice, limit reached, free trial |

## Rules to implement
- **Ads are always labelled "Sponsored"** and never change organic ranking or score. Every ad is reviewed by admin first and the business is only charged when it is approved. Rules: no health or medical claims, no alcohol ads to under 18, no political ads.
- **Heatwave:** admin approves the plan, the business gets a payment link, the Heatwave goes live once paid. 10 EUR per hour.
- **Forecasts** always show a range, never a single number, and only after enough history (default 60 days). Business package only.
- **Multiple locations:** Business package, up to 5 places. Each place has its own check-in code and ranking. New places are approved by admin first.
- **Packages:** upgrade charges only the difference for the rest of the month. Downgrade and cancellation take effect at the end of the paid month. Limits (locations, employees, ads, forecasts) are enforced per package, with a "limit reached" screen.

## Decisions already made (confirmed with the client's contact)
- **Mobile app only for now.** The business side lives in the same app as a business mode. Business bottom navigation: Home, Stats, + Create, Ranking, More. The admin dashboard is a web page for our team.
- **One point system for businesses: Reward Points.** They replace the old stamp cards. One verified QR check-in earns 1 point, once a day per business (configurable). **XP** is separate, only for guest levels, and is never shown to businesses and never redeemable.
- **Reward wizard:** templates first (percentage, fixed amount, free product, 2 for 1, event access, challenge, special promotion), with "More options" for limits, dates and terms.
- **A visit is a verified visit.** Only a QR check-in counts as a physical visit. Profile views, map taps and story views are digital interactions and are always shown separately. Never label them "visits".
- **Occupancy** is shown only when the business has set a capacity and there are enough check-ins. Otherwise use the words "check-in activity" or "activity indicators".
- **Privacy:** businesses only see aggregated numbers. No names, no private location history. Favorites are shown as a count only. Statistics for groups smaller than 10 people are hidden.
- **Business Score (0 to 100)** uses the client's weights: visitor activity 25%, user interactions 25%, ratings 20%, events and promotions 15%, customer retention 15%. Normalised for business size, recency-weighted, shows "Insufficient data" when there is too little. **Paid promotions, Heatwaves and ads never change the organic score or rank.**
- **Roles in the business app:** Owner / Admin, Manager, Employee, as in the PRD. Admin dashboard roles (our proposal): Owner, Support, Finance, Moderator.
- **Style:** dark theme, violet accent, glass cards, no unnecessary shadows. Fonts: Bricolage Grotesque (headings) and Instrument Sans (text). English only for now.

## Suggested numbers (ours, to confirm with the client)
| Item | Value |
|---|---|
| Packages | Basic 120 EUR, Pro 250 EUR (matches the client's 250 EUR idea), Business 590 EUR, per month |
| Free trial | 14 days |
| Heatwave | 10 EUR per hour (client example: 50 EUR for 5 hours) |
| Sponsored ads | about 12 EUR per 1,000 people reached, smallest budget 20 EUR |
| VAT | 19% |
| Smallest group shown in statistics | 10 people |
| Check-ins needed before occupancy / activity map shows | 30 / 50 a month |
| History needed before forecasts show | 60 days |

All names, numbers and photos in the designs are sample content.

## Backend notes
- **QR check-in:** use a signed, rotating or per-venue token and validate on the server. Rules we designed for: one scan per guest per business per day, scans only while open, guest near the venue, and flag many scans in a short time. Flagged scans are held until the admin decides (see "Scan checks" in the dashboard).
- **Reward redemption QR:** unique and single-use, expires, validated on the server. Prevent reuse, screenshots, expired codes and duplicate transactions.
- **Payments:** the designs show card and PayPal. Package changes are charged fairly (only the difference for the rest of the month). Failed payments are retried 3 times, then the service pauses.
- **Audit log:** every admin action (who, what, target, detail) must be stored and can't be edited.
- **GDPR:** opt-in location, data minimisation, deletion and export requests answered within 30 days, retention policy to be defined with the client.

## Open questions for the client
1. How exactly are physical visits verified at launch (QR only, or also another method)?
2. Business Score: the formula details and the anti-manipulation rules need a final review.
3. Which payment provider? Card and PayPal are shown in the designs.
4. Google Business Profile: should reviews and posts be synced? (asked in the first brief)
5. Data retention periods.
6. Launch city and scale: Frankfurt first, then Germany.
