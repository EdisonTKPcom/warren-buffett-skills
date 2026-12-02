---
name: "buffett-investment-memo"
description: "Buffett's test for a stock, private business or property: competence gate, four filters, owner earnings, intrinsic value, margin of safety, verdict, plus a viral-quote check. Use for 巴菲特, 价值投资, 安全边际, is X a buy."
---

# 巴菲特 Investment Memo — value the business, then the price

Buffett bought a share the way he would buy the whole company, and asked four things: can I understand it, will its economics hold for decades, are the people running it able and honest, and is the price sensible (1977 letter). Most losses come from skipping one of the four: a story nobody can explain, a cheap business that stays bad, a manager who serves himself first, or a great business priced for perfection. This skill runs all four on one asset and ends in a verdict with a price.

> "Price is what you pay; value is what you get." — Ben Graham's line, as Buffett quoted it (2008 letter)

Analysis to inform the user's own decision, never a buy or sell instruction. Say once, plainly, that you are not a licensed investment adviser.

## Method (proceed, don't ask — state each assumption in one line)

1. **Frame and legitimacy gate.** One line: the asset, today's price, currency, holding horizon, and the share of the user's net worth it would be. Then check it is real. Anything that arrived through an ad, a group chat, a guaranteed or fixed high return, or a "Buffett-endorsed" or AI-Buffett video gets checked first against the regulator's lists and licensing (Malaysia: SC Investor Alert List, BNM Financial Consumer Alert List). Guaranteed high return or unlicensed seller → **Pass**, no valuation needed.

2. **能力圈 Circle of competence (1996 letter).** Write five plain sentences: who pays, why they choose this over the alternatives, what it costs to deliver, what the business looks like in ten years, what would kill it. Any sentence that needs jargon or "it's complicated" → **Too hard**. Buffett's point: a small circle is fine; what matters is knowing exactly where it ends. The competence being tested is the user's, not Claude's — if the user can't explain it in their own words, record that as a gap.

3. **Filter 2 — durable economics (护城河).** Evidence, not adjectives:
   - Ten-year record from filings: revenue, operating margin, return on equity and on tangible capital, debt. Buffett wanted demonstrated, consistent earning power — no projections, no turnarounds (1979: turnarounds seldom turn).
   - Working bar: ROE ≥15% in most of the last ten years without leaning on debt. Elite bar: in 1987 Buffett cited a study in which only 25 of 1,000 large companies averaged over 20% ROE for ten years with no year below 15%.
   - Pricing power and capital needs: prices raised above inflation without losing share? Does growth need heavy capital?
   - Deep read → `buffett-moat`.

4. **Filter 3 — able and honest managers.**
   - Candour: do reports explain mistakes plainly, in an owner's language?
   - The $1 test (Owner's Manual): over 5–10 years, at least RM1 of market value created per RM1 of retained earnings. Compute it.
   - Owner orientation: insider ownership, pay against results, dilution from share schemes, related-party transactions (Bursa RRPT circulars), empire-building acquisitions (the institutional imperative, 1989 letter).
   - Accounting smell: EBITDA as the headline number (Buffett mocked it in 2000 and called depreciation a real cost in 2013), "one-off" charges that recur, a long run of guidance beats.
   - Any integrity breach → **Pass** at any price. His standard from Salomon (1991): losing money can be forgiven; losing reputation cannot.

5. **所有者盈余 Owner earnings (1986 letter).** Compute in code:
   `OE = net profit + depreciation & amortisation (and other non-cash charges) − maintenance capex ± extra working capital needed`
   - Maintenance capex = what the business must spend just to hold its competitive position and unit volume. Rarely disclosed: estimate it (D&A as a proxy, or capex in flat-revenue years) and carry the range through.
   - Cyclical business → average a full cycle. "One-offs" that recur are costs.
   - Owner-run SME → subtract a market salary for the owner's role; unpaid owner hours aren't profit (→ `business-to-asset`).
   - Property → rent × realistic occupancy − maintenance fee and sinking fund − quit rent and assessment − insurance − repairs reserve − management. Buffett judged his farm and his New York retail property by what they produced, not by price quotes (2013 letter).
   - Produces no cash (gold, most crypto tokens, collectibles) → **Outside the framework**: its value depends on what the next buyer pays (the 2011 letter's three asset classes). Say so and stop.

6. **内在价值 Intrinsic value — a range, not a point.** The present value of all the cash the business can hand its owners over its remaining life (the Owner's Manual's definition, paraphrased). In code, three cases:
   - Discount rate = the user's opportunity cost: default 10% nominal, never below the 10-year government bond yield (MGS for ringgit assets, US Treasuries for dollar ones). Keep the risk in the margin of safety, not in a padded rate.
   - **Bear:** no growth, OE ÷ r. **Base:** the growth the record supports for 10 years, then terminal growth ≤3% (0% if there is no moat). **Bull:** only if the moat evidence carries it. Terminal growth stays below r.
   - Equity value = present value + net cash (− minorities), divided by fully diluted shares.
   - Cross-checks: OE yield (OE ÷ market cap) against the bond yield; what a rational private buyer would pay for the whole business; property → net yield against the financing cost and recent *transacted* prices (NAPIC data, not listings).
   - Show the sensitivity: r ±2 points, growth ±2 points.

7. **安全边际 Margin of safety.** Graham's central idea (*The Intelligent Investor*, ch. 20 — with ch. 8, the two chapters Buffett singled out). `Buy-below = base value × (1 − MoS)`.

   | Business | MoS (heuristic) |
   |---|---|
   | Wonderful: wide moat, predictable, honest managers | 20–25% — a wonderful company at a fair price beats a fair company at a wonderful price (1989) |
   | Good, some cyclicality | 30–40% |
   | Average, cyclical, or a turnaround story | 50%+ or pass |
   | Too hard | no price works |

   If the price only works in the bull case, there is no margin of safety.

8. **市场先生 Mr. Market check (1987 letter).** Why is the price here? Write the crowd's story in one line, then judge it: temporary (a bad quarter, a sector panic, a fixable mistake) or permanent (the moat is breached)? Buffett leaned in when the crowd panicked and held back when it was euphoric (1986). Two more checks: would the user hold it if they couldn't sell for ten years (1996)? Is any of it bought with borrowed money? Berkshire's own shares fell 37–59% four times, and Buffett called that the strongest case against owning stocks on borrowed money (2017).
   - **Temperament.** Buffett held that beyond ordinary intelligence, temperament decides investing results. Write down the price at which the user would panic-sell; if a 50% fall would force a sale, the position is too big.
   - **Think for yourself.** Write the thesis before reading anyone else's view. Being agreed with doesn't make it right; the facts and the reasoning do (Buffett, after Graham).

9. **Kill list and sizing.** 3–5 thesis-breakers, each a metric with a trigger (e.g. gross margin down 3 points two years running; ROE below 15% twice; a related-party deal above 5% of revenue; a debt-funded deal outside the core). In Buffett's frame you sell when the economics break, trust in management breaks, or a clearly better use of the money appears — not because the price fell. "Forever" (1988) was reserved for outstanding businesses run by outstanding managers. Size: concentrate only where competence and margin are both high — the 20-slot punch card (→ `buffett-capital-allocation`). For anyone who can't pass step 2 on individual businesses, Buffett's stated default was a low-cost index fund (1993, 2013 letters); present that as his view, not as advice.

10. **Verdict — one of five.**
    - **Buy zone below RM X** — passes all four filters and the price is at or below buy-below. Phrase it as "meets Buffett's criteria below RM X"; the decision stays with the user.
    - **Watch at RM X** — a good enough business at too high a price. Set the alert at buy-below.
    - **Too hard** — outside the circle, or unpredictable. Most things belong here.
    - **Pass** — fails on economics or managers. No price fixes it.
    - **Outside the framework** — no owner earnings, or failed the legitimacy gate.

## Data rules

- Primary sources first: annual reports and quarterly results (Bursa Malaysia announcements, company IR), 10-K/10-Q/20-F (SEC EDGAR), HKEX and SGX filings. Use `Firecrawl:markets-and-filings` when it's available.
- Every figure carries its source and fiscal year. Never fill a number from memory; if it's missing, say so, use a range and flag it in the memo. Do the maths in code.
- Berkshire's 13F holdings are facts, not signals: filed up to 45 days after quarter-end, and decided by Berkshire's current managers.
- Property maths includes stamp duty, legal fees, RPGT on exit, and the gap between a bank valuation and value. Check current rates.
- Malaysia: publishing buy/sell calls on named securities can count as regulated investment advice under the Capital Markets and Services Act 2007. Keep public content educational and run `content-publish` before posting. Not legal advice.

## Mini example — Contoh Bakeries Bhd (hypothetical)

Price RM4.00 · 1,000m shares · net cash RM200m.
- **Legitimacy:** listed, audited → PASS. **Circle:** sells bread through 9,000 outlets; customers buy on habit and freshness; flour, sugar and fleet fuel are the costs; the same business in ten years; killed by a food-safety scandal or lost shelf space → IN.
- **Economics:** ROE 18–24% for ten years, never below 15%, no debt; prices raised above inflation in 8 of 10 years with volume flat to up → PASS.
- **Managers:** family owns 51%; plain-English reports that name mistakes; RRPTs under 1% of revenue; $1 test RM1.40 of market value per RM1 retained → PASS.
- **Owner earnings:** 260 net profit + 90 D&A − 100 maintenance capex (est. 80–120) = **RM250m** (range 230–270).
- **Value at r = 10%:** bear (no growth) RM2.70 · base (5% for 10 years, then 3%) RM4.46, or RM4.12–4.80 across the OE range · bull (8%, then 3%) RM5.53 per share.
- **Margin of safety:** wonderful business → 25% → buy-below RM3.35. Today's price leaves a 10% margin; OE yield 6.25%.
- **Mr. Market:** priced as a safe compounder; no panic to use.
- **Verdict: Watch at RM3.35.** Kill list: gross margin down 3 points for two years; ROE below 15% twice; RRPTs above 5% of revenue; a debt-funded deal outside bakery.

## Output — memo card

| Field | Content |
|---|---|
| Asset · price · date | name, ticker, currency, price, date |
| Legitimacy gate | PASS / FAIL + the check run |
| Circle of competence | five sentences → IN / TOO HARD |
| Four filters | understandable · economics · managers · price — PASS/FAIL, one line of evidence each |
| Owner earnings | table by year, with sources and the maintenance-capex range |
| Intrinsic value | bear / base / bull per share, rate, growth, sensitivity |
| Margin of safety | buy-below price · margin at today's price |
| Mr. Market | the crowd's story · temporary or permanent |
| Kill list | 3–5 metric triggers |
| Verdict | Buy zone below X / Watch at X / Too hard / Pass / Outside the framework |
| Sources | filings with dates |
| Note | analysis to inform the user's decision; not investment advice; not a licensed adviser |

Close with one line: **price RM__ · value RM__–__ · margin __%**, and what would change the verdict.

## Quoting Buffett

- Quote only primary sources: Berkshire shareholder letters (berkshirehathaway.com/letters), the Owner's Manual, partnership letters, annual-meeting transcripts or video, verified interviews. Cite the year.
- Keep quotes short and rare; paraphrase the rest. The letters are copyrighted.
- Many viral "Buffett quotes" have no source, and quote cards from other accounts are not sources. Check every line against the viral quote check below, or find the primary source, before posting.
- Never put invented words in his mouth, even in "what would Buffett say" role-play — label that as reasoning in his framework.

### Viral quote check (December 2026)

| Viral line | What the record shows | Use it as |
|---|---|---|
| "Be fearful when others are greedy…" | Buffett, 1986 letter; repeated in his October 2008 New York Times op-ed | Quote it, with the year |
| "Price is what you pay; value is what you get" | Ben Graham's line; Buffett credited him (2008 letter) | Credit Graham |
| "Someone's sitting in the shade today…" | Buffett, January 1991, as quoted in Kilpatrick's *Of Permanent Value*; the image is an old proverb | Quote it, with the date |
| "The best investment… in yourself" | Buffett said versions of this often, e.g. at the 2022 annual meeting; the add-on "the more you learn, the more you'll earn" has no source | Quote the first idea only |
| "I just sit in my office and read all day" | Widely reported; the lead-in "make reading a habit" was a journalist's caption, not his words | Use the reading line alone, or his own estimate of five to six hours a day (Time interview) |
| "You can't look around for people to agree with you…" | From an interview; the closing line about detaching from the crowd paraphrases a different talk | Quote only the interview part |
| "Rule No. 1: Never lose money…" | Widely attributed and long repeated in Buffett compilations; no primary source pinned | Say "widely attributed to Buffett" |
| "Until you can manage your emotions…" | No primary source found | Paraphrase his view on temperament |
| "…more disciplined than the rest" | No primary source found | Paraphrase; don't quote |

## Hand-offs

- Deep moat read → `buffett-moat`
- Which bet this money comes from → `buffett-capital-allocation`
- Buying an owner-run SME → `business-to-asset`
- Pre-mortem the thesis → `inversion-thinking`
- Check the numbers → `make-sense-score`
- Turning a memo into a public post → `content-publish` first
