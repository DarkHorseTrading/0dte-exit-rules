# 48 Exit Rules on the Same 210 0DTE Trades

Data for the working paper by Travis Cralle, Founder, 4C Markets, LLC (December 27, 2026, version 1.1).

- **Paper (web):** https://darkhorsegex.com/exit-rules-study
- **Paper (PDF):** [48-exit-rules-0dte.pdf](48-exit-rules-0dte.pdf)

We took 210 QQQ option trades that expire the same day (0DTE), kept every entry exactly as it was logged live, and changed only the exit. We tested 48 exit rules at 342 indicator settings in all, plus K5, a proprietary exit engine built by the author's firm, over 45 trading days (September 28 to December 23, 2026).

## What we found

1. **Tuning did not carry forward.** The rank correlation between first-half and second-half profit was 0.10. The best first-half setting beat its own rule's median setting in the second half for only 17 of 45 rules.
2. **Higher win rates went with lower totals** (correlation -0.66). A few very large winners made most of the money.
3. **K5 had the highest total** ($876.9K, against $818.6K for the closest rule). K5 was developed on these same trades, and its lead over the closest few rules is not statistically firm on 45 days.

## Files

| File | Rows | What it holds |
|---|---|---|
| `data/exit-rules-342-settings.csv` | 342 | Every indicator setting tested |
| `data/exit-rules-best-48.csv` | 49 | Each rule at its best setting, and K5 |

## Columns

| Column | Meaning |
|---|---|
| `total_usd` | Total profit on the 210 trades, before fees |
| `win_rate` | Share of trades that made money |
| `avg_win_usd`, `avg_loss_usd` | Average winning and losing trade |
| `profit_factor` | Total won divided by total lost |
| `total_without_best_2_days`, `total_without_best_5_days` | Total after removing that setting's best days |
| `first_half_usd`, `second_half_usd` | First 22 days (87 trades), last 23 days (123 trades) |
| `positive_days_of_45` | Days with a profit |
| `k5_minus_rule_usd` | How far the rule finished behind K5 |
| `boot95_low`, `boot95_high` | 95% range for that gap, from resampling days 5,000 times |
| `share_of_resamples_k5_ahead` | Share of those resamples in which K5 was ahead |

## Limits

- Exits are simulated. Some later prices are modeled. Totals are before fees.
- K5 was developed on this sample, so its figures are optimistic.
- One instrument, one set of entries, 45 days. Two days made about half of K5's total.
- Not included: entry times, position sizes, the rules of K5, and the settings of four in-house rules (marked "setting withheld").
- 4C Markets, LLC owns K5 and intends to sell access to it.

## Contact

Questions about the paper or the data: [info@4c-markets.com](mailto:info@4c-markets.com)

## Cite

Cralle, T. (2026). *48 Exit Rules on the Same 210 0DTE Trades*. Working paper, 4C Markets, LLC. https://darkhorsegex.com/exit-rules-study

## License

Data and paper: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Educational research, not investment advice. Hypothetical, simulated results do not guarantee future performance.
