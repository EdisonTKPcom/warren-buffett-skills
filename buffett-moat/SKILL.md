---
name: "buffett-moat"
description: "Judge or build a moat (护城河) Buffett's way: franchise and pricing-power tests, moat sources with evidence, great/good/gruesome economics, trend, widen-the-moat plan. Use for stocks, startups, products."
---

# 护城河 Moat — what stops the next competitor?

High returns attract attackers; capitalism sends a competitor to every profitable corner. Buffett's question was never "is it growing?" but "what protects these returns, and is that protection getting wider or narrower?" Most moat claims are adjectives — "strong brand", "first mover", "proprietary AI" — with no number behind them. This skill demands the number, grades the moat, finds its direction, and for your own business turns it into a plan to widen it.

> A great business needs "an enduring 'moat' that protects excellent returns on invested capital." — Buffett, 2007 letter

## Method (proceed, don't ask — state each assumption in one line)

1. **Name the castle.** One line: the business or product, its customer, the profit being protected (gross margin, return on capital), the rivals and the substitutes. Investment target or your own business? (Your own → steps 7–9 carry the weight.)

2. **Franchise or business? (1991 letter).** Buffett's franchise test has three parts: customers need or want the product, they see no close substitute, and nobody regulates its price — so it can raise prices. Without all three you have an ordinary business, which out-earns rivals only by being the cheapest producer or during a shortage, and shortages end. Classify: **Franchise / Low-cost operator / Commodity**. Commodity → no moat; the only plays are becoming the low-cost operator or changing the game.

3. **Pricing-power test.** Buffett told the Financial Crisis Inquiry Commission (2010) that pricing power was the most important single thing he judged in a business — can you lift prices without customers defecting to a rival? Evidence:
   - Price history against inflation over 5–10 years, and volume or churn after each rise.
   - How often discounts run; whether gross margin held through cost spikes.
   - Your own business → run the test: raise the price X% for new customers in one segment for four weeks, then measure conversion and churn. An untested moat is a hypothesis.

   Grade: **Strong / Some / None**.

4. **Moat sources — a number or it doesn't count.**

   | Source | Buffett-era example | Evidence that counts | How it erodes |
   |---|---|---|---|
   | Brand / share of mind | See's Candies, Coca-Cola | price premium held, repeat rate, unprompted recall | quality slips; "good enough" gets cheaper |
   | Low-cost operator | GEICO, Nebraska Furniture Mart | unit cost against rivals, and its trend | rivals copy the model; scale catches up |
   | Switching costs / habit | — | churn, contract terms, migration effort | data portability, import tools, AI migration |
   | Network / local dominance | local newspapers before the internet — a moat technology later drained | share gains as the network grows, falling CAC | platform shifts, multi-homing |
   | Irreplaceable assets / licences | BNSF's rail network | replacement cost, licence scarcity | regulation caps returns; rules change |

   Each claimed source gets one number. No number → label it "hypothesis".

5. **Great, good or gruesome (2007 letter).** Compute in code:
   - Return on tangible capital = after-tax operating profit ÷ (net working capital + net fixed assets).
   - Incremental return = Δ operating profit ÷ Δ tangible capital over five years.
   - **Great:** high returns, and growth needs little extra capital (See's). **Good:** high returns, but growth eats capital. **Gruesome:** grows fast, needs heavy capital, earns little (airlines).

6. **Trend — direction beats width.** Buffett's view: a business's competitive position shifts a little every day, and the shifts compound. Delighted customers and lean costs widen the moat; neglect and bloat narrow it. Track 3–5 years of market share, price premium, gross margin, churn or retention, CAC and complaints, then mark **↑ / → / ↓**.
   Red flags: buying growth with price cuts; turnaround plans (1979: turnarounds seldom turn); star managers sent into bad economics, where the business's reputation usually wins (1980); a chronically leaking boat (1985: change boats rather than patch).

7. **Clone test (AI era).** Assume a competent team with AI coding tools rebuilds the product in two weeks; cloning is now cheap. What still stops customers switching? If nothing, the product surface was never the moat. What survives a clone: distribution you own, data that compounds with use (and that you may lawfully keep), workflow embedding and integrations, trust in a high-stakes category, licences and certifications, network density, a structural cost edge.

8. **Verdict.** Width: **Wide** (10+ years of evidence, strong pricing power) / **Narrow** / **None** / **Hypothesis** (too young to have evidence). Trend: ↑ / → / ↓. A narrow moat trending up can beat a wide one trending down.

9. **Widen-the-moat plan (your own business).** Berkshire named widening the moats around its businesses as a standing goal.
   - Pick 1–2 sources to invest in. Spreading across five widens none.
   - Keep a weekly moat ledger, one line: what widened it this week, what narrowed it.
   - Stop-doing list: discounts that train customers to wait, features copied from rivals that add no lock-in, growth that needs heavy capital at low returns.
   - Put a pricing test on the calendar every quarter.
   - Plant trees: moat work pays back over years, not quarters. Judge each moat investment on a 5–10 year horizon; Buffett's 1991 line about sitting in the shade of a tree planted long ago is the test.
   - Moat KPIs: price premium, gross margin, retention, CAC payback, share in the target segment.
   - Fund moat work like capital, not expense — but only where step 5 shows high incremental returns (→ `buffett-capital-allocation`).

10. **Boundary — moats built fairly.** Lock customers in by being better, not by trapping them. Out: hidden exit fees, holding data hostage, dark patterns, agreeing prices or markets with rivals and abusing dominance (Competition Act 2010), comparative claims you can't prove (Trade Descriptions Act 2011), unfair terms (Consumer Protection Act 1999), data moats without a lawful basis (PDPA 2010 → `pdpa-my-audit`). Test: would customers still choose you if they could see exactly how the lock-in works? Laws named are Malaysian; check the local equivalent. Not legal advice.

## Mini example — AI clinical-notes SaaS (hypothetical)

RM2.4M ARR, 80% gross margin, 600 clinics.
- **Franchise test:** needed — yes; no close substitute — no (three rivals plus general AI tools); price not regulated — yes → a business, not a franchise.
- **Pricing power:** a 15% rise last year lifted monthly churn from 2% to 4.5% → **None**.
- **Sources claimed:** "proprietary AI" → fails the clone test (rivals ship the same model within weeks); "brand" → no premium, no recall data → hypothesis; integration with the leading clinic-management system → clinics using it churn 1% a month against 5% without → **a real switching cost**.
- **Economics:** great on capital (little needed). **Trend:** ↓ — two rivals 30% cheaper; win rate down from 40% to 25%.
- **Verdict: Narrow, ↓.** The only evidenced moat is the integration.
- **Plan:** integrate with the top three clinic systems; make the integration the onboarding default; report churn by integration status monthly; stop matching rivals' discounts.

## Output — 护城河 card

| Field | Content |
|---|---|
| Castle | business · customer · profit protected · rivals and substitutes |
| Franchise test | needed · no close substitute · price not regulated → Franchise / Low-cost / Commodity |
| Pricing power | Strong / Some / None + evidence |
| Moat sources | each with one number, or "hypothesis" |
| Economics | return on tangible capital, incremental return → Great / Good / Gruesome |
| Trend | ↑ / → / ↓ with the signals |
| Clone test | what survives a two-week rebuild |
| Verdict | Wide / Narrow / None / Hypothesis · trend |
| Widen plan | 1–2 sources · KPIs · stop-doing list · next pricing-test date |
| Boundary | PASS / moves redesigned |

Close with one line: **moat ___ · trend ___ · the one number to watch: ___**.

## Quoting Buffett

Primary sources only (berkshirehathaway.com/letters, the Owner's Manual, meeting transcripts, verified interviews), with the year cited. Keep quotes short and rare and paraphrase the rest. Never invent his words.

## Hand-offs

- Value the business → `buffett-investment-memo`
- Fund the moat against other bets → `buffett-capital-allocation`
- A rival is attacking the moat → `sun-tzu-estimate`
- Mine rivals' public reviews for gaps → `replica-entrepreneur`
- Pricing and recurring revenue → `mrr-growth-engine`
