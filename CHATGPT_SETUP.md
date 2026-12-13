# ChatGPT setup guide — trader-skill

This repository contains Claude-oriented skill folders and Python scripts. Connecting GitHub to ChatGPT makes repository content available for reading where the GitHub connection is enabled; it does **not** install Claude skills as executable ChatGPT tools, run the Python scripts, schedule scans, or connect a brokerage account.

## User profile for this setup

- Agent: ChatGPT
- Objective: learn and evaluate short-term/day-trading ideas
- Starting test capital: USD 10
- Mode: research and paper-trading simulation only
- Live trading: disabled
- Leverage, margin, options, short selling, and crypto: disabled

## Important scope limitation

The supplied skills are primarily designed for US equity research using SEC filings, company fundamentals, public news feeds, and portfolio workflows. They are not a dedicated intraday trading engine. In particular:

- `trader-analyst` reads SEC company fundamentals and earnings; it is not an intraday signal generator.
- `trader-screener` screens fundamental metrics and optional prices; it is not a real-time technical scanner.
- `trader-news` reads public headlines and SEC filings; headlines must be verified at source.
- `trader-budget` sizes portfolio allocations; its example minimum order is USD 5, so a USD 10 account leaves little room after costs.
- `trader-risk` checks proposed orders from local JSON files; ChatGPT cannot run that Python checker merely by reading this repository.
- `trader-broker` describes Claude-specific broker workflows and must not be treated as an available ChatGPT execution connector.

## ChatGPT operating instructions

When using this repository as reference material in a ChatGPT conversation:

1. Treat all analysis as educational research, not personalized financial advice or a promise of profit.
2. Use only current, verifiable market data for any price-sensitive analysis. State source, timestamp, timezone, and whether data is delayed. If current data is unavailable, do not fabricate it or produce a live entry signal.
3. Start with a watchlist and a paper-trading journal. Do not place live orders or request brokerage credentials/API keys.
4. For each simulated setup, state: ticker, exchange, data timestamp, market context, setup rationale, hypothetical entry trigger, invalidation/stop level, target, estimated spread/fees if known, and reward-to-risk ratio.
5. Skip the setup if liquidity, price data, spread, or risk cannot be verified. Never force a trade.
6. Keep the daily-trading limit to at most three simulated trades and stop the day's simulation after two consecutive losses.
7. With USD 10, do not assume fractional-share support or that a broker accepts tiny orders. Check minimum order sizes, fees, FX conversion, and withdrawal costs before considering any real-money use.
8. Do not use leverage, margin, options, short selling, or crypto in this starter configuration.
9. Record hypothetical results separately from real account balances. Include fees and slippage when known; otherwise label results gross and incomplete.
10. Require the user to make every decision. Never describe a paper-trading PASS as an instruction to buy or sell.

## Suggested learning workflow

- First: read `trader-risk/SKILL.md`, `trader-news/SKILL.md`, and `trader-analyst/SKILL.md` as reference rules.
- Second: create a small watchlist of liquid US-listed stocks/ETFs; do not choose candidates solely from old 13F filings.
- Third: review market context and verified news, then describe a hypothetical setup only when fresh price/volume data is available.
- Fourth: log the setup before the outcome is known, then record the result after the session.
- Fifth: evaluate at least 30–50 logged paper trades, including costs and losing trades, before considering any real-money activity.

## What this guide does not do

It does not install skills into ChatGPT, execute repository Python scripts, provide a live market-data feed, create alerts in the background, or connect a broker. Those capabilities require a separately supported execution/data environment and explicit setup. Keep all broker credentials out of GitHub and chat messages.
