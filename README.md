# Prediction Market Arbitrage Monitor

Watches the same real-world event on two prediction markets and flags when buying both sides locks in a profit.

**Status:** built and tested. Code and recorded data are private.

## The idea

Kalshi and Polymarket price many of the same events separately. When the prices of opposite outcomes on the two exchanges add up to less than the payout, buying both sides pays out whatever happens.

## What I built

- A recorder and detector that ran for **4.5 days with zero errors**.
- **305 opportunities flagged in 24 hours** across 3 matched events.
- An extension that scans **7 venues**.

## What I found

- **4 of 4 settled baskets paid exactly as calculated**, so the maths holds.
- Most gaps **close within about 4 seconds**, so the profit goes to the fastest traders. Knowing that before putting money in is the real result.

## What is not in this repo

No event matching, detector code, fee or sizing logic, or recorded market data.
