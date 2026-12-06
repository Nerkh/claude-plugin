# Nerkh Plugin for Claude Code

Live Iranian Toman exchange rates, historical rate charts, and city exchange shop (sarafi) comparison boards powered by [Nerkh](https://nerkh.org).

## Included Tools

- `get_all_rates` — Live Toman buy/sell rates for all 28 currencies plus Tehran market open/closed status.
- `get_currency_rate` — Single-currency rate with optional conversion (`to_toman` or `from_toman`, handling multi-unit quotes like JPY/10, AMD/10, IQD/100).
- `get_rate_history` — Historical series (`1d`, `1w`, `1m`, `1y`, `all`) with high/low/change summary stats.
- `get_exchange_board` — Live city exchange shop (sarafi) comparison quotes (e.g., Toronto CAD remittance board).

## Installation

Add this marketplace and install the plugin in Claude Code:

```bash
/plugin marketplace add Nerkh/claude-plugin
/plugin install nerkh@nerkh-marketplace
```

## Privacy

Read-only public exchange rate queries with no user accounts or tracking. See the [Privacy Policy](https://nerkh.org/privacy.html).
