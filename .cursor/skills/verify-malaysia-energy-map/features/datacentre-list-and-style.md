# Data-centre list and page style

The data-centre list can be searched and filtered by state and status. The page style can switch between magazine, console and illustration.

## Sub-features

- `list-search` filters by name or operator.
- `list-filter` filters by state or status.
- `style-switch` changes the page style.

## How to get to it (user POV)

- Scroll to `数据中心清单`, type in `搜索名称或运营商`, use the selects.
- Choose `杂志`, `控制台` or `插画` near the top.

## Driving it with verify-browser

Preconditions:

- The instance passed `doctor.sh`, and `verify-browser.mjs start` has run.

- **Search.** `node $B goto "$URL/#dclist"`, `node $B fill '#fq' 'Google'`. Only matching rows remain.
- **Style.** `node $B click-text 控制台`. That style button gets `aria-pressed=true`.
- **Proof.** screenshots and row counts.

## Gotchas

- Style choice may persist in localStorage; start from a fresh profile (`start` creates one).
