# Quant Models

## Stock Move

Minimum table:

| Ticker | Last Price Date | Last Price | YTD | MTD | 3M | 1Y | Market Cap |
|---|---:|---:|---:|---:|---:|---:|---:|

Formula:

```text
return = last_price / base_price - 1
```

Use the most recent trading date, not calendar today, when the market is closed.

## Revenue Bridge

```text
revenue = shipments x ASP
gross_profit = revenue x gross_margin
operating_profit = gross_profit - opex
net_profit = operating_profit x (1 - tax_rate) + non-operating items
```

When only partial data is available, create scenario tables rather than pretending precision.

## Implied Valuation

```text
trailing_PE = market_cap / trailing_net_profit
annualized_PE = market_cap / (latest_quarter_net_profit x 4)
implied_net_profit = market_cap / target_PE
required_profit_growth = implied_net_profit / current_net_profit - 1
```

Use this to ask: “What profit level is the stock already pricing?”

## Gross Margin Sensitivity

| Revenue | GM 10% | GM 15% | GM 20% | GM 25% | GM 30% |
|---:|---:|---:|---:|---:|---:|
| <scenario revenue> | <gross profit> | ... | ... | ... | ... |

Then apply opex and tax assumptions:

```text
incremental_net_profit = incremental_gross_profit x operating_drop_through x (1 - tax_rate)
```

## Segment Revaluation

For companies with old cash-flow business and new optionality:

```text
base_value = mature_segment_net_profit x mature_segment_PE
option_value = new_segment_revenue x target_margin x target_PE
equity_value = base_value + option_value - net_debt
```

State which assumptions are verified, estimated, or pure scenario.

## Cost Stack

Use two tables:

1. Company-disclosed cost components, if available.
2. Industry-inferred cost stack, clearly labeled as estimate.

For cost-sensitive upstream materials:

```text
unit_cost = raw_material + energy + labor + depreciation + yield_loss + overhead
unit_gross_profit = ASP - unit_cost
```

If yield is a key variable:

```text
effective_unit_cost = pre_yield_cost / yield
```
