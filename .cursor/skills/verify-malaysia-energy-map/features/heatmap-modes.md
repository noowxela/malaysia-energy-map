# 3D heat-map modes, timeline and camera

The 3D heat map switches between data centres, generation capacity, carbon emissions and solar potential, plays a timeline, and offers camera presets.

## Sub-features

- `mode-switch` each content button updates the legend and pressed state.
- `timeline` the slider and play change the stage.
- `columns` `显示柱子` toggles columns.
- `camera-preset` `看柔佛`, `看巴生谷`, `全国` move the camera.

## How to get to it (user POV)

- Scroll to `热力地图`.
- Choose `数据中心`, `发电装机`, `碳排放` or `太阳能潜力`.
- Use the timeline slider or play button.
- Choose `看柔佛`, `看巴生谷` or `全国`.

## Driving it with verify-browser

Preconditions:

- The instance passed `doctor.sh`, and `verify-browser.mjs start` has run.

- **Mode.** `node $B goto "$URL/#map3d"`, wait about 4 s, `node $B click-text 发电装机`. That button gets `aria-pressed=true` and the legend changes.
- **Camera.** `node $B click '#zj'`. The view moves to Johor.
- **Columns.** `node $B click '#cols'`. `aria-pressed` flips.
- **Proof.** screenshots and `node $B aria`.

## Gotchas

- The map renders with SwiftShader; allow a few seconds after each change.
- Buttons generated from templates use `data-m`; use `click-text`.
