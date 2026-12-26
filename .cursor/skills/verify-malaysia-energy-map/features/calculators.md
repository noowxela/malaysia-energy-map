# Data-centre and bill calculators

Calculators estimate extra demand from data centres and a household's electricity bill.

## Sub-features

- `dc-preset` preset buttons set the data-centre load.
- `dc-inputs` changing load, load factor or household use updates the result.
- `bill-inputs` changing monthly kWh or AFA updates the bill.
- `bill-preset` `小公寓 200 kWh` / `一般家庭 400 kWh` set usage.

## How to get to it (user POV)

- Scroll to `计算器` or `电费`.
- Move sliders, type numbers, or choose presets.

## Driving it with verify-browser

Preconditions:

- The instance passed `doctor.sh`, and `verify-browser.mjs start` has run.

- **Preset.** `node $B goto "$URL/#calc"`, `node $B click-text '加上排队中的 3.8 GW'`. `#gw` and the result text update.
- **Bill.** `node $B goto "$URL/#bill"`, `node $B click-text '小公寓 200 kWh'`. The bill changes.
- **Proof.** result text before and after.

## Gotchas

- Range inputs do not respond to `fill`; use presets or keyboard arrows after focusing.
