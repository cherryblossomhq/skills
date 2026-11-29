---
name: review-a-design
description: Review an existing Cherry Blossom schematic or PCB for mistakes without changing it, from wiring and pinouts to support circuits, ratings, drawing quality and layout, and report what to fix. Use when the user asks to review, check, audit or sanity-check a board or schematic in Cherry Blossom, or asks whether a design is ready to order.
---

# Review a design in Cherry Blossom

A review reads the project and changes nothing until the user says so. If `list_projects` isn't
available, the server isn't connected (steps at https://www.trycherryblossom.com/docs/mcp).

Use only tools that read: `list_projects`, `get_design`, `get_wiring`, `run_checks`,
`search_parts`, `find_part`, `get_part_data`, `read_datasheet` and `look`. `verify_parts` updates
the parts it checks, so offer it rather than run it.

## Steps

1. **Find it.** `list_projects`, and ask which one if several could be meant. `get_design`, every
   sheet.
2. **Checks.** `run_checks`. Every error is a finding. Weigh each warning and say why one that
   isn't a mistake is fine. Skip warnings the user has ignored.
3. **Parts.** For every IC, regulator, sensor and module:
   - unverified or contradicted in `run_checks`: a finding, its pins or footprint may be wrong;
   - pins and package against `get_part_data`;
   - the support circuit against the datasheet's recommended one (`read_datasheet`: decoupling per
     supply pin, input and output capacitors, feedback values, pull-ups, crystal load capacitors,
     enable, reset and boot pins), citing the page;
   - ratings against the design: supply voltage, input range, output current, dissipation;
   - a module wired by pad number where a name was meant (an ESP32's pad 19 is CMD, not GPIO19),
     or anything on its flash pins.
4. **Nets.** Every IC has its supply and ground. Rails carry the voltage their name says. No net
   joins two outputs. Connectors put the right signal on the right pin.
5. **Drawing.** `look` at the schematic with detail "high". A drawing a new engineer can't read
   in minutes is a finding (Consider): generated net names (NET6, U1_STDBY_), labels on nets that
   should be wires inside a block, capacitors far from the pin they serve, ports printed over each
   other or pointing sideways, flow running right to left, a small drawing on a big page.
6. **Board, if laid out.** `look` at the PCB and read its numbers: unrouted connections, parts off
   the board, overlaps. Then: decoupling capacitors at their pins, a switching regulator's loops
   short, power nets wide enough for their current (the table in `route-a-board`), a ground pour,
   clearance for high-voltage nets.

## Report

Findings worst first, in three groups: **Must fix** (won't work, or could be damaged), **Should
fix** (works, but marginal or fragile) and **Consider**. For each: the parts, pins or net, why it
matters, the datasheet page where one applies, and the fix. Briefly, what you checked and found
fine. End with the project's link, and offer to make the fixes: that changes the design, so wait
for a yes.
