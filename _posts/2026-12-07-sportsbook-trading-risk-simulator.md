---
layout: post
title: "Sportsbook Trading Risk Simulator"
image: "/projects/sportsbook.svg"
tags: [SQL, PostgreSQL, Python, Risk]
lang: en
ref: sportsbook-simulator
---

This is a personal project. I build a **trading risk monitor for a synthetic sportsbook**: a simulator that plays one football and ice hockey season, and the reports a trading risk analyst works from, computed in SQL on PostgreSQL. The simulator knows the right answers, so every report and every alert can be checked against them.

You can also [play a browser version of the trading desk](/play/sportsbook/). The game is in Finnish for now. You price matches, set stake limits and assess customers, and each evening it shows how much of the result came from your decisions and how much from luck.

The monitor consists of:

* A generator that plays the season and records the answer key
* Risk reports for liability, closing line value, margin against hold and a P&L breakdown
* Rule-based customer scoring and alerts
* Reconciliation that looks for planted data errors
* A desk mode for making daily decisions and seeing what they saved or cost

# Table of Contents

- [00. Project Overview](#overview-main)
    - [Context](#overview-context)
    - [Actions](#overview-actions)
    - [Results](#overview-results)
    - [Growth/Next Steps](#overview-growth)
- [01. Data Overview](#data-overview)
- [02. Risk Reports](#risk-reports)
    - [Liability](#report-liability)
    - [Closing Line Value](#report-clv)
    - [P&L Breakdown](#report-pnl)
- [03. Customer Scoring and Alerts](#scoring)
    - [Indicators](#scoring-indicators)
    - [Alert Rule](#scoring-rule)
    - [Tuning and Testing](#scoring-tuning)
- [04. Reconciliation](#recon)
- [05. Desk Mode and the Browser Game](#desk)
- [06. Growth & Next Steps](#growth-next-steps)

___

# 00. Project Overview <a name="overview-main"></a>

### Context <a name="overview-context"></a>

A sportsbook takes the other side of every bet, much like a market maker. It earns the margin built into the odds and carries two risks: exposure that piles up on one outcome, and customers who price events better than the book does. A trading risk analyst asks questions such as:

* *How much does the book lose on this market if the wrong team wins?*
* *Did the book make money because of its margin, or because the matches went its way?*
* *Which customers keep getting better prices than the market's final price?*

A real book never sees the true probabilities or knows for certain which customers are sharp. It can judge its decisions only against later prices and results. In the simulator I can also compare every alert with the customer types the generator assigned. I built it to learn how the risk work runs day to day, and to test monitoring tools whose answers can be checked.

### Actions <a name="overview-actions"></a>

I built an end-to-end monitor that:

* Generates a season with invented leagues and teams, true probabilities, about 3,000 customers and 50,000 bets
* Computes the daily risk reports in SQL on PostgreSQL
* Scores customers with seven indicators and explains every alert one indicator at a time
* Reconciles the reports against bets, settlements and the finance ledger
* Plays the season one day at a time in desk mode

I tuned the alert thresholds on one season (seed 42) and tested them once on a second season generated with a different seed (2027). Hand-calculated SQL cases, the generator, reconciliation and the alert results are covered by tests that run against a clean PostgreSQL 17.

### Results <a name="overview-results"></a>

On the tuned season:

* The book took €1,529,607 in stakes and kept €68,493 in GGR. Realised hold was 4.48 %, against a theoretical margin of 5.88 %
* The margin brought in €90,016, customer edge cost €59,481 and match outcomes added €37,958
* The 87 customers with a positive CLV score at season end, under 3 % of the customer base, accounted for 96.6 % of the customer edge
* The second divisions of football lost money: €10,394 on match results and €29,763 on over/under
* Reconciliation found all 245 planted data errors and flagged no clean bet

At the end of the held-out season, 82 of the 90 sharps had alert status and no recreational customer did: a precision of 1.00 and a recall of 0.91. The median time from a customer's first bet to the first alert was 91 days. Real betting data would give lower precision, because the synthetic customer groups are unusually easy to tell apart.

In desk mode, an automated policy that restricted every alerted customer cut the stakes of 83 of the 90 sharps and no recreational customer, and still ended €921 below a book that made no decisions.

![Where the money comes from: GGR and hold by sport, market type and tier](/img/posts/sportsbook/profitability.png)

### Growth/Next Steps <a name="overview-growth"></a>

The data is synthetic, so the results show that the queries and checks work, not how a real book behaves. The next steps are customer groups that are harder to tell apart, noisier closing prices, and an English version of the game.

___

# 01. Data Overview <a name="data-overview"></a>

The generator plays one season from 1 August 2025 to 31 May 2026 in four invented leagues, a top division and a second division in both football and ice hockey, about 1,200 matches in all. Each match has two pre-match markets: match result (1X2) and over/under goals.

Prices are built in three steps:

1. Teams get strength ratings, and a Poisson goal model gives the true probability of every outcome
2. The book's opening price adds a pricing error and the margin to the true probability
3. The closing price moves towards the truth: 90 % of the way in the top divisions and 70 % in the thinner second divisions

About 3 % of the customers are sharps who bet when the book's price is wrong. The rest are recreational customers, including lookalikes that make the scoring harder: hunters who bet early in thin markets with bigger stakes, and whales with very large stakes.

The data lives in five PostgreSQL schemas:

* *book*: events, markets, odds at open and at close, customers, bets, settlements and the finance ledger
* *truth*: the answer key, with true probabilities, customer types and the planted data errors
* *risk*: liability limits, scoring thresholds and the alert log
* *recon*: reconciliation breaks
* *desk*: desk mode sessions, decisions and daily results

The reports and the scoring read only *book* and *risk*. The *truth* schema is used to grade them afterwards.

___

# 02. Risk Reports <a name="risk-reports"></a>

All reports are SQL views and functions. The ones the daily pipeline needs can be asked for "as of" a moment in time, so that each morning sees the book as it stood then.

## Liability <a name="report-liability"></a>

Liability is how much the book loses on a market in the worst case. For every outcome, the book keeps all the stakes in the market and pays out stake × odds on the bets that backed that outcome. The query then picks the worst outcome of each market:

```sql
worst_outcome AS (
    -- The outcome where the book's P&L is lowest. Ties: lowest selection_id.
    SELECT DISTINCT ON (market_id)
           market_id, selection_id, code, market_stakes, book_pnl_if_wins
    FROM outcomes
    ORDER BY market_id, book_pnl_if_wins, selection_id
)
SELECT w.market_id,
       GREATEST(0, -w.book_pnl_if_wins)                  AS liability,
       ll.limit_amount,
       GREATEST(0, -w.book_pnl_if_wins) / ll.limit_amount AS pct_of_limit
FROM worst_outcome AS w
JOIN risk.liability_limits AS ll ON ...
```

Compared with the market's limit, it gives the "% of limit" the trader watches. At event level the report adds up the markets of a match. Match result and total goals are correlated, so the sum is an upper bound on the event's liability, not an exact figure. Limits are set per sport, tier and market type, and the thin second divisions get limits that put a handful of markets a week near or over the limit.

## Closing Line Value <a name="report-clv"></a>

Closing line value (CLV) measures whether a customer got a better price than the market's final one. The closing odds are first de-margined so that the fair probabilities of a market sum to one:

```sql
-- p_close    = (1 / closing odds) / sum of (1 / closing odds) over the market
-- CLV of bet = decimal_odds x p_close - 1
```

A customer who bets at random pays the margin, and the recreational customers in the simulator sit around −5 %. CLV that stays positive over many bets is the strongest sign of a customer who knows more than the book.

## P&L Breakdown <a name="report-pnl"></a>

The breakdown answers why the book made or lost money. The gross gaming revenue of every bet splits into three parts that add up exactly:

```sql
SELECT sb.*,
       sb.stake - sb.payout                          AS ggr,
       sb.stake * sb.margin                          AS m_margin,
       -sb.stake * (sb.clv + sb.margin)              AS e_edge,
       sb.stake * (1 - sb.decimal_odds * sb.p_close) AS expected_ggr_at_close
FROM settled_bets AS sb
-- outcome variance = ggr - expected_ggr_at_close
```

* Margin: the expected GGR if customers had no pricing advantage, that is, the margin at the odds taken
* Customer edge: the difference between the expected GGR at fair closing prices and that margin. A customer whose CLV is exactly zero still costs the book the whole margin
* Outcome variance: actual GGR minus the expected GGR at fair closing prices, which is luck in how the matches ended

![P&L breakdown: margin, customer edge and outcome variance](/img/posts/sportsbook/pnl.png)

The breakdown has a limit. The de-margined closing price is only an estimate of the true probability, and in thin markets it reflects the true probability less well, so part of what shows up there as variance is edge the closing price missed.

___

# 03. Customer Scoring and Alerts <a name="scoring"></a>

## Indicators <a name="scoring-indicators"></a>

Customers are scored with rules, not a model, so that every alert can be explained to a trader. Seven indicators in three families each give +1, 0 or −1:

* Price: mean CLV and its t-statistic, from 30 settled bets
* Behaviour: bets soon after the market opens, a share of bets in thin markets, stakes at the limit, and the same selection within an hour as a customer with a positive CLV score
* Results: the result against the expectation at closing prices, as a z-score

All scoring is point in time: a customer's score on a given day uses only bets and settlements that were known at the start of that day.

## Alert Rule <a name="scoring-rule"></a>

```sql
CASE WHEN t.total_score >= cfg.alert_threshold AND t.price_family > 0 THEN 'alert'
     WHEN t.price_family > 0 OR t.behaviour_family > 0 OR t.results_family > 0 THEN 'watch'
     ELSE 'normal' END AS status
```

An alert needs a total score of at least four and a positive combined score from the two CLV indicators. Results alone over a few dozen bets mostly measure luck, and the behaviour patterns come from the generator's own design, so neither can raise an alert on its own. They put the customer on the watch list instead.

Markets have their own alert. A market alerts when its liability reaches 80 % of the limit and at least 25 % of the stakes on its worst outcome come from customers with a positive CLV score.

## Tuning and Testing <a name="scoring-tuning"></a>

The thresholds were chosen by grid search on seed 42 and evaluated once on seed 2027, which was never used for tuning:

| **season** | **precision** | **recall** | **median days, first bet to alert** |
|---|---|---|---|
| 42 (tuned) | 1.00 | 0.97 | 91.5 |
| 2027 (held out) | 1.00 | 0.91 | 91.0 |

<br>
Precision and recall are measured from each customer's status on the last day of the season. Precision is high because the generator's recreational customers sit near −5 % CLV with little spread. Even the luckiest of them, 100 with a result z-score of 2 or more in the held-out season, had no alert at season end. A real book has noisier closing prices.

Recall is below 1.00 mainly because of sharps who bet mostly in the top divisions, where the closing price absorbs most of their information, or who placed fewer than 30 bets. Detection is slow by design: the CLV indicators need 30 settled bets, and a typical sharp gets there in about three months.

___

# 04. Reconciliation <a name="recon"></a>

The generator plants five kinds of error in about 0.5 % of rows:

* Duplicate rows
* Void bets that still appear in results
* Bets settled more than 48 hours after kickoff
* Corrected settlements
* A daily cut-off taken in UTC instead of Finnish time

The reconciliation compares bets, settlements, daily totals and the finance ledger, and writes every difference to a breaks table. In seed 42 it found all 245 planted errors, and a test checks both that none is missed and that no clean bet is flagged.

___

# 05. Desk Mode and the Browser Game <a name="desk"></a>

Desk mode turns the monitor into a daily exercise. Each simulated morning I review the liability and watch lists and decide, with a reason, whether to change a customer's stake factor, shift the odds on a selection, cap a market's liability or take no action. The next morning I compare the result with a passive book that took the same bets without my decisions. The answer key is revealed only at season end.

An automated policy cuts the maximum stake of every alerted customer to 20 %. On seed 42 it restricted 83 of the 90 sharps and no recreational customer, and still ended €921 below the passive book: the stakes it turned away happened to sit on bets the sharps lost more often than their prices predicted. Both books missed their theoretical margin by about a percentage point, which is the scale of noise a single season carries. One season does not grade a decision.

The [browser game](/play/sportsbook/) is a lighter version of the same desk, where a risk system handles the clear cases.

___

# 06. Growth & Next Steps <a name="growth-next-steps"></a>

The customer types are drawn from a handful of rules, so sharp and recreational customers are unusually easy to tell apart, and I would expect lower precision on real betting data. Closing prices move towards the truth by a fixed share instead of with the money placed on them.

Potential future enhancements include:

* Customer groups that are harder to tell apart and noisier closing prices, to see how the alerts hold up
* Closing prices that move with the money placed
* Live betting, bet builders, cash out and promotions
* An English version of the browser game

Built with Python and PostgreSQL, with help from an AI coding agent.
