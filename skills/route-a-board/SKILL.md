---
name: route-a-board
description: Lay out and route a Cherry Blossom PCB well, from placement that routes cleanly to trace widths sized for their current, every net in one routing call, a ground pour and a clean check. Use when the user asks to lay out, place, route, re-route or finish a board in Cherry Blossom, or when route_pcb leaves connections unrouted or nets narrower than their width.
---

# Lay out and route a board in Cherry Blossom

Most of good routing is placement and order: the router keeps what's already routed, so whatever
goes down first gets the room. If `route_pcb` isn't available, the server isn't connected: send the
user to https://www.trycherryblossom.com/docs/mcp.

What the user fixed stays fixed: the board's size and outline, a part they placed, a connector on
an edge. Never change one to make something fit: say what blocks it and ask.

## Steps

1. **Save.** `get_design`, then `save_version` ("before routing"): there is no undo tool.
2. **Fab and rules.** If the user named a fab (JLCPCB, PCBWay, OSH Park), `set_board fab` first: it
   sets that fab's stackup and limits. Don't pick one for them. Keep high-voltage nets (mains, a
   motor bus) apart with `set_net_class`, never by raising every net's clearance; use
   `set_clearance_rule` for a part whose own pins sit closer (a relay, a fuse holder).
3. **Placement.** `layout_pcb` if parts aren't placed. Then read the positions (`get_design`) and
   `look` at the PCB, and fix with `place_parts` before any trace goes down:
   - connectors on the board edge, the main chip central;
   - a switching regulator's loop tight: input capacitors across VIN and GND at its pins, the
     inductor at SW, the bootstrap capacitor between BST and SW, the feedback divider at FB away
     from SW, output capacitors at the inductor's far end;
   - each decoupling capacitor at the pin it serves (`near` "U1.VDD" with a small `max_gap_mm`,
     and read the gap it reports);
   - parts turned and ordered so ratsnest lines are short and don't cross.

   Lock each part you placed on purpose (`lock: true`), and the part it sits beside (a regulator as
   well as its capacitors). Then `layout_pcb relayout_all` places the rest around them. Locks are
   yours alone: the user never sees one or is asked about one.
4. **Widths.** `set_net_width` for every net that carries more than about 0.5 A (VIN, SW, VOUT,
   GND, motor and battery lines). Work the current out from the parts and say what you assumed.
   1 oz outer copper, 10 °C rise:

   | Current | Width |
   |---|---|
   | 1 A | 0.3 mm |
   | 2 A | 0.8 mm |
   | 3 A | 1.4 mm |
   | 5 A | 2.8 mm |

   For 2 oz copper (`set_board`), halve them.
5. **Ground.** `set_pour` GND on both layers. Pads on a poured net join the pour themselves.
6. **Route in one call.** `route_pcb` with no nets. It holds each net at its width wherever it
   fits, necks down only where there's no room, and tries other orders until it's clean or out of
   time. Never route net by net to order them: the later call can't move what the first laid.
   `priority` puts some nets first; `clear: true` starts again from scratch.
7. **Read the result before changing anything.** It names every open connection and every
   narrower stretch by pins and coordinates:
   - **Narrower:** a few tenths of a millimetre beside a small pad is the pad's own width and fine.
     Draw a longer one with `draw_trace` pin to pin at the width, or make room. Never use a pour in
     place of a trace.
   - **Open:** the router is deterministic, so routing again unchanged gives the same answer. Try
     `route_pcb nets` with those nets (no clear), then move a part near the named pins with
     `place_parts` (a few tenths of a millimetre can open a channel), draw it with `draw_trace` (a
     refusal names what's in the way: go round it, don't nudge the same path), or loosen the rules
     if the fab allows. Grow the board only if the user said its size may change.
   - **After moving parts or changing widths:** `route_pcb` with `clear: true`.
8. **Finish.** `set_pour` GND with `stitch`, then `run_checks`, and fix every error. `look` at the
   PCB once.

## Report

In plain words: what you placed and routed, each power net's width and the current you assumed,
and what's left open or narrower, by its pins (and how long a narrower stretch is). End with the
project's link. `export_files` gives the fabrication files (Gerbers, drill, BOM, pick-and-place,
JLCPCB's zip) as a download link.
