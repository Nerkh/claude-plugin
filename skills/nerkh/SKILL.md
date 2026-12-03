---
name: nerkh
description: Use when the user asks about live Iranian Toman or Rial exchange rates, currency conversions to/from Toman, historical rate trends, or Iranian exchange shop (sarafi) quotes in cities like Toronto.
---

# Nerkh Exchange Rates

Use the `nerkh` MCP server tools (`get_all_rates`, `get_currency_rate`, `get_rate_history`, `get_exchange_board`) to answer currency and sarafi rate questions with live data.

## Key Semantics

- **Toman vs Rial:** All Nerkh quotes are in **Iranian Toman** (`1 Toman = 10 Rials`). State Toman explicitly; include Rial when helpful or requested.
- **Buy vs Sell:**
  - `sell_rate` (higher): the exchange's selling price — what a user **pays** in Toman to buy foreign currency.
  - `buy_rate` (lower): the exchange's buying price — what a user **receives** in Toman when selling foreign currency.
- **Multi-unit quotes:** `JPY` and `AMD` are quoted per **10 units** and `IQD` per **100 units** in raw market feeds. Always use `per_unit_buy_toman` / `per_unit_sell_toman` or pass `amount` + `direction` to `get_currency_rate` rather than multiplying raw rates directly.
- **Market status:** Tehran's active market session is `09:30–22:30 Asia/Tehran` (UTC+03:30). When `market.is_open` is `false` (overnight or public holidays), note that the board reflects the last active session.
- **City exchange boards (sarafi):** Use `get_exchange_board` (e.g. `city: "toronto"`, `code: "cad"` or `"usd"`). Call out shops marked `stale: true` (common on Sundays/holidays) and `derived: true` (computed cross-rates rather than directly posted quotes).
