# Handsontable Theme Switcher

A small React + Vite demo that renders a Handsontable grid and lets you switch the table theme at runtime.

## What you can do

- Display a Handsontable grid (sample data, `readOnly: true`, header filters + dropdown menus)
- Switch between these themes using a dropdown:
  - `Main` (light/dark)
  - `Horizon` (light/dark)
  - `Classic` (light/dark)
- Sorting is enabled (`multiColumnSorting`), but the grid remains non-editable (`readOnly: true`)
- The Handsontable theme is updated live via `hot.updateSettings(...)`
- Theme color swatches are shown using Handsontable theme CSS variables (e.g. `--ht-foreground-color`)

## Dark mode behavior

On initial load, the app checks whether `document.documentElement` has the `theme-dark` class:

- If present, it defaults to `horizon-dark`
- Otherwise, it defaults to `horizon-light`

You can always override it from the dropdown.

## Setup

`npm install`

`npm run dev`

## Notes

Handsontable is configured with `licenseKey: "non-commercial-and-evaluation"`.
