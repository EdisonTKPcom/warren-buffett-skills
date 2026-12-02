# Warren Buffett Skills

Three free Claude skills built on the principles Warren E. Buffett set out in six decades of Berkshire Hathaway shareholder letters.

Published on 2 December 2026, the day after Berkshire Hathaway announced his death at 96. Thank you for the letters.

| Skill | What it does | Use it for |
|---|---|---|
| [`buffett-investment-memo`](buffett-investment-memo/SKILL.md) | Circle-of-competence gate, four filters, owner earnings, intrinsic value range, margin of safety, Mr. Market check, verdict with a price | A listed stock, a private business, an income property |
| [`buffett-moat`](buffett-moat/SKILL.md) | Franchise and pricing-power tests, moat sources with evidence, great/good/gruesome economics, trend, AI-era clone test, widen-the-moat plan | Judging a company's moat, or building one for your own product |
| [`buffett-capital-allocation`](buffett-capital-allocation/SKILL.md) | Inventory every bet, set the hurdle, $1 test, triage, punch card, balance-sheet rules, feed/harvest/kill plan | Deciding where the next dollar and founder hour go |

## Install

Each folder is a standard Agent Skill: one `SKILL.md` with YAML frontmatter.

- **Claude Code:** copy a folder into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project).
- **Claude apps:** add the folder as a custom skill (see Anthropic's Agent Skills documentation).

Then ask in plain words:

- "Run a Buffett memo on [company]"
- "Does my SaaS have a moat?"
- "Where should my next RM100k go?"

## Principles, not quotes

The skills paraphrase Buffett's ideas and cite the letter year so you can read the original at [berkshirehathaway.com/letters](https://www.berkshirehathaway.com/letters/letters.html). Direct quotes are short and attributed. Many viral "Buffett quotes" have no source, so the skills tell Claude to check before quoting. [QUOTES.md](QUOTES.md) checks nine lines from a widely shared quote carousel: which are his, which is Ben Graham's, and which have no source.

## Disclaimer

Educational frameworks for thinking, not investment, legal or tax advice. The author is not a licensed investment adviser. Not affiliated with or endorsed by Warren Buffett, his estate or Berkshire Hathaway Inc. Examples use hypothetical companies and numbers.

## Changelog

- **v1.1 (2 Dec 2026):** temperament and think-for-yourself checks, a "you" row for learning time, a plant-trees horizon for moat work, a permanent-loss rule, and a viral-quote check.
- **v1.0 (2 Dec 2026):** first release.

## License

MIT © 2026 Edison Tan Khai Ping ([EdisonTKP](https://edisontkp.com))

*In memory of Warren E. Buffett, 30 August 1930 – 1 December 2026.*
