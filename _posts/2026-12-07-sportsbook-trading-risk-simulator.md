---
layout: post
title: "Sportsbook Trading Risk Simulator (in development)"
image: "/posts/sportsbook-simulator-title.webp"
tags: [SQL, PostgreSQL, Python, Risk]
lang: en
ref: sportsbook-simulator
---

This project is in development, and the first release is planned for January 2027. This page describes what I am building and how I will test it. Code and results will follow in a public repository.

You can already [play an early version of the trading desk](/play/sportsbook/) in your browser. The game is in Finnish for now. You price matches, set stake limits and assess customers, and each evening it shows how much of the result came from your decisions and how much from luck.

![A drawing of the betting kiosk from the game](/img/projects/sportsbook-kiosk.svg)

A sportsbook takes the other side of every bet, much like a market maker. It earns the margin built into the odds and carries two risks: exposure that piles up on one outcome, and customers who price events better than the book does. I am building a simulator of a sportsbook trading desk to learn how its risk work runs day to day, and to test the monitoring tools I would build for it.

### What it does

- The data is one synthetic pre-match season of football and ice hockey: events, odds at open and at close, about 3,000 customers and 50,000 bets. The generator knows the true probabilities, which customers are sharp and which data errors were planted, so every alert and every check can be scored against the right answer.
- The reporting runs in PostgreSQL: views for liability by outcome, theoretical margin against realised hold, closing line value (CLV) by customer, and a breakdown of results into margin, outcome variance and sharp customers.
- Customers are scored on three groups of signals: price (CLV), behaviour (bet timing, thin markets, stakes at the limit) and results. Each indicator adds +1, 0 or −1, so every alert can be explained to a trader one indicator at a time. An alert needs a positive price signal, because results alone over a few dozen bets mostly measure luck.
- Reconciliation checks the reports against the source data for duplicate rows, voided bets counted in results, late and corrected settlements, and the cut-off between UTC timestamps and a Finnish daily report.
- In desk mode I play the season one day at a time, set stake limits or liability caps, and see the next day what each decision saved or cost, both in margin and in recreational customers restricted by mistake.

### Why this design

In a risk signal model I built for tactical allocation, a single indicator gave too many false signals. The model worked better when measures from different sources had to agree, and the customer score uses the same idea. Reconciliation comes from my monitoring work, where portfolio figures are checked against the managers' own data before they reach a client.

### Limits

The data is synthetic. It shows that the queries and checks work, not how a real book behaves. The behaviour signals are partly circular, because the generator creates the behaviour that the score later detects, which is why price has to confirm them. The first release does not cover live betting or bet builders.

Built with Python and PostgreSQL, with help from an AI coding agent.
