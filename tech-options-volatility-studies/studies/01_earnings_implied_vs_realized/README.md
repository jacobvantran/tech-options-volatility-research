 # Earnings Implied vs Realized Move in Mega-Cap Technology Equities

## Why this matters
Options markets price expected post-earnings movement through implied volatility and straddle pricing. This study tests whether short-dated options in mega-cap technology names systematically overprice or underprice realized earnings moves.

## Hypothesis
Pre-earnings implied move exceeds subsequent realized move on average in large-cap technology equities, though the relationship may vary by ticker and volatility regime.

## Universe
- AAPL
- MSFT
- NVDA
- AMD
- META
- TSLA

## Data and Assumptions
- ATM or nearest-ATM straddle used as implied move proxy
- Realized move measured from pre-earnings close to post-earnings close
- Quarterly earnings events only
- Basic liquidity and quote-quality filters applied

## Method
1. Identify earnings dates
2. Select nearest short-dated option structure before the event
3. Estimate implied move from straddle price
4. Compare with subsequent realized move
5. Summarize by ticker and regime

## Results
Results and figures will be added as the study develops.

## Risk Considerations
Average overpricing of move does not imply free short-vol profits. Tail events, spread costs, poor fills, and concentration risk can dominate expected edge.

## Limitations
- Sample size constraints
- Quote quality and liquidity assumptions
- Simplified fill assumptions
- Regime dependence

## Next Steps
- Segment by market regime
- Compare by IV percentile
- Test post-cost strategy variants
- Extend to calendar and skew structures