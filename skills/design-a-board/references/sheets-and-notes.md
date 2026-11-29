# Sheets, notes and hand-drawn wiring

## Sheets

- Split a big design (about 40+ parts) or standalone sections (POWER, MCU, IO) into sheets with
  `add_sheet`. Build a repeated channel once, then `add_sheet reuse`. Small circuits stay on one
  sheet.
- Fill a sheet with `add_component`, `connect` and `group_parts` (each takes `sheet`), export its
  nets with `add_hier_label`, wire them on the parent with `wire_sheet_pin`.
- A net crosses sheets only through a sheet pin and a hierarchical label of one name, or a global
  label or power symbol. A sheet used twice has the same wiring in each use.
- Each sheet is a page with a frame and a title block. Keep the drawing inside the frame and clear
  of the title block (bottom right).

## Notes and drawings

- `draw` adds text, lines, arrows and shapes; `edit_drawings` changes them. Draw them after the last
  `tidy_schematic`: Tidy moves blocks, and a drawing inside a block's frame moves with it.
- Add a short note (size small or normal) only where a reader needs what the symbols can't say: a
  jumper's purpose, a part not to fit, an input range, a test point. No title (the title block has
  it), no rectangles round blocks (their frames are drawn). Keep drawings about 0.3 units clear of
  symbols, wires and labels. Drawings connect nothing.

## Drawing wires by hand

When the drawing itself matters (matching channels, a wire onto a wire, a label's side), read
`get_wiring` and draw with `draw_wiring`; otherwise `connect` and let Tidy draw. To move a block
whole, `edit_block move_by`; to order blocks, `arrange_blocks`.

Schematic coordinates are units on a 0.1 grid, y up. Keep resistors and capacitors about 1 to 1.5
units from their chip and blocks about 2 units apart.
