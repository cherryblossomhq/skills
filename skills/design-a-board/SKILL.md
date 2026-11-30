---
name: design-a-board
description: Design a circuit board in Cherry Blossom, from an idea or a spec to a clean, checked schematic that reads like a professional drawing and, when asked, a routed PCB. Also for redrawing or tidying an existing schematic. Use when the user wants to design, build, draw or clean up a schematic, PCB or electronics project (a sensor board, a power supply, an LED or motor driver, a microcontroller board), or names Cherry Blossom.
---

# Design a board in Cherry Blossom

Cherry Blossom is a schematic and PCB editor in the browser. Its MCP server gives you the tools of
its own copilot, Sakura, on the user's projects. This skill is the order of work and the drawing
standard. Each tool's description holds that tool's own rules.

If `list_projects` and `create_project` aren't available, the server isn't connected: tell the user
to add `https://www.trycherryblossom.com/api/mcp` to their assistant
(https://www.trycherryblossom.com/docs/mcp). It works on every plan, Free included, with no API key.

## Done means

A schematic is done when a new engineer reads it in minutes. Don't report until all of these hold:

- [ ] Every part asked for is drawn, every pin is connected or marked no-connect, `run_checks` is clean.
- [ ] No label shows a generated name (NET3, J2_2, U1_STDBY_). Every label is a name a reader
      understands (IN1, CHRG_N, LED_N).
- [ ] Inside a block, parts are joined by wires; a label appears only where a net leaves its block.
- [ ] Supplies are power ports pointing up, ground points down, never sideways, never net labels.
- [ ] Blocks run left to right in signal order, as a compact rectangle centred on its page (A4 for
      under about 40 parts), clear of the title block.
- [ ] You looked at the finished sheet with detail "high" at least twice (step 5), and the last look
      found nothing to fix.

## 1. Ask, then start

- Ask only what changes the circuit: how it's powered (USB-C, a battery, a 12 V jack), what it
  connects to, and any part the user already chose. Assume the rest and say what you assumed.
- `create_project` for a new design and give the user its link at once, so they watch it being
  built. For an existing one: `list_projects`, `get_design`, and `save_version` before a big
  rework. Edits save as they land and there is no undo tool.

## 2. Parts

- Basic parts come from `search_parts` (resistors, capacitors, inductors, crystals, LEDs, diodes,
  transistors, connectors, switches). Put the value in props.
- Chips, regulators, sensors and modules: `create_part` with the name the user gave (ADS1115,
  AMS1117-3.3) and no pins. It builds pins and land from supplier data and says which LCSC part it
  chose. Never write a pin map from memory when a supplier has the part.
- Read [references/parts.md](references/parts.md) when `create_part` answers with a list of
  packages, refuses your pins, or can't find the part, and before you take support values from a
  datasheet.
- Every IC gets its supply, its ground and 100 nF per supply pin; a regulator gets its input and
  output capacitors. Take feedback, pull-up and crystal values from `read_datasheet` and cite the
  page. An LED gets a series resistor for about 5 mA unless the user says otherwise.
- Name a module's or MCU's pins by name, as `get_design` lists them (U1.GPIO4, U1.PA5): a bare
  number is a pad, and on an ESP32 module pad 19 is a flash pin. Never wire flash pins (CMD, CLK,
  SD0 to SD3).

## 3. Plan the nets before the first connect

For each net, decide which block each of its pins will be in. That decides how it is drawn:

| The net | Draw it as | How |
|---|---|---|
| Stays inside one block (a switch node, feedback node, LED and its resistor, a pull-up into its pin, a gate resistor, CC resistors at a USB connector, a crystal and its load capacitors, an RC on a reset pin) | **Wire** | `connect` its pins two at a time, no `net_name`, in the order the signal runs (three pins = two connects) |
| A decoupling, input or output capacitor | **Wire to the pin it serves** | its top pin straight to the chip's pin, no `net_name`; its other pin to GND by name. Several on one pin: chain them |
| A supply or ground (VIN, VBUS, 3V3, VBAT, GND) | **Power ports** | `net_name`, by function, on every chip's supply pin |
| Runs between blocks (SDA, SCL, USB_DP, EN) | **Named net** | `net_name`, by function |

- Never name a net that stays in one block: Tidy draws its label on every piece and scatters a
  small circuit into flags (SW, FB, LED, CC1 labels are the most common ugliness).
- Two pins of one part on the same rail side by side (a connector's GND and shield, a chip's two
  GND pins): wire them to each other first, then give only one the rail. One port, not two printed
  over each other.
- Make one `connect` call for the named nets and another for the wired pairs.

## 4. Build and lay out

1. `add_component` every part in one call, then the two `connect` calls.
2. `group_parts` by function into blocks named in short capitals: `USB-C INPUT`, `3.3V POWER`,
   `MCU`, `SENSOR`, `STATUS LED`. A path's parts go in one block (a driver and its motor
   connector, a USB connector and its ESD chip). A connector that is the board's output (a VOUT
   header) gets a block of its own, so it lands at the right end of the flow.
3. Supplies are drawn as ports when Tidy knows them: by name (VIN, VBUS, VBAT, 3V3, 5V, +12V, VCC,
   VM, VSYS and the like) or as a converter's output past its diode or inductor once named (VOUT).
   For any other supply (an LDO's output named VOUT, a VLOGIC), `edit_net draw_as "port"` now.
4. `tidy_schematic whole_sheet` on a new design; on an existing one, `blocks` with only the blocks
   you made or changed (with neither it tidies nothing). Tidy the whole sheet of a user's
   drawing only when they ask.
5. `arrange_blocks` in signal order: input and power entry, conversion and regulation, the main
   chip, then peripherals and outputs. Four or more blocks go in two or three rows: the main path
   along the top, supporting blocks (reset and boot, LEDs, sensors, battery) below the block they
   connect to. Repeated stages (channels, identical drivers) side by side in one row, drawn alike.
   Aim for a compact rectangle about 1.4 times as wide as tall, `gap` 0.6.
6. `edit_sheet fit_page`, last. It picks the smallest page that holds the drawing, and packs the
   blocks onto A4 in your order rather than growing to A3. If it still says A3 for a design under
   about 40 parts, a block is too big: split it. A small drawing on a big page prints too small to
   read.
7. `update_project` with revision "A" and a one-line description (the title block shows both).

Big designs (about 40+ parts) or standalone sections go on sheets of their own: see
[references/sheets-and-notes.md](references/sheets-and-notes.md), which also covers notes,
arrows and drawing wires by hand.

## 5. Review like a strict checker (required)

This step is what separates a professional drawing from a passable one: never skip it.
`look` at the schematic with detail "high" and write down every defect, naming parts and labels:

| Defect | Fix |
|---|---|
| A generated name on a label (NET6, U1_STDBY_, J2_1) | note it; rename last (step 6) |
| A label on a net that is wired inside one block, or one label repeated in a block | `remove_wiring` those pins, `connect` them in pairs with no `net_name`, `tidy_schematic` that block |
| A part floating away from the pin it serves, joined only by matching labels | the same: wire it straight to the pin, tidy the block |
| A part wired but far from its pin (a capacitor alone at the top of a big block) | `update_component` x and y beside the pin (`get_wiring` gives the pin's place) |
| Two ports or labels printed over each other (GNDGND), text over a symbol or wire | wire the two pins together and keep one port, or move the part |
| Flow running backwards (output connector on the left, the battery between input and charger) | move parts to the right blocks, `arrange_blocks` |
| A power port pointing sideways | `update_component rotation` on the part it hangs from, supply up and ground down; don't tidy that block again |
| A supply drawn as net labels | `edit_net draw_as "port"`, tidy its blocks |
| The drawing small on its page, big gaps, rows of very uneven height | `arrange_blocks` into a compact rectangle, then `edit_sheet fit_page` |

Also `look` at each block up close once (`refs`: its main part and neighbours, detail "high"):
crowded labels, a value on a wire, ports over each other are too small to see whole.

Fix every defect, then look again. Repeat until a look finds none: at least two looks, at most six.

## 6. Finish

1. Rename every generated name a label shows with `edit_net rename_to` a name a reader
   understands (FB, CHRG_N, LED_N, IN1). They come from `connect` calls made before Tidy (NET3)
   and from nets Tidy had to label (J2_2, U1_STDBY_). Leave a net `get_design` lists as
   `Net-(R1-2)` alone: it has no name and is drawn as wire, and naming it draws labels on it. Do
   this last: a tidy after a rename draws the new name on every piece. Then `look` once more to
   confirm.
2. `run_checks`. Fix every error you introduced; `set_no_connect` a pin left open on purpose. Fix
   real electrical warnings, or say why one is fine.
3. The board, only when the user asks: follow the `route-a-board` skill.

## Report

In plain words: what you built, the main parts and the LCSC numbers `create_part` chose, every
assumption, anything unverified (a part from memory, a failed lookup), and what the review found
and fixed. End with the project's link. `export_files` gives Gerbers, BOM, pick-and-place, STEP or
a KiCad project as a download link when the user asks for files.
