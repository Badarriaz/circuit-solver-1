# CircuitLab – prompts and feature status

Author: badarriaz · Roll No. 122

This file lists every prompt given for the simulator and says whether it works.
It covers two single-file apps (open either `.html` file in a browser, no install):

| File | What it is |
|---|---|
| `circuit-lab-dc.html` | **Main file.** DC circuit lab with a results column on the right and mesh, nodal, KCL/KVL, Ohm, power, Thévenin/Norton and superposition tabs. |
| `circuit-simulator-v2.html` | Companion file built for the 28 numbered prompts below (undo, print, screenshot, dependent sources, diode/capacitor/inductor, lamp load, and so on). |

## How to read the status

| Mark | Meaning |
|---|---|
| ✅ | **Verified.** The solver logic was run against known answers in an automated test. |
| 🟢 | **Implemented.** The code is there, but it was checked by reading the code only. Nothing was opened in a real browser. |
| 🟡 | **Partly.** Some of it works and some is missing or different. |
| ❌ | **Not in this file.** |

Anything that depends on how the page looks or feels (colours, dragging, animation) needs a quick manual check in a browser before you rely on it.

---

## 1. Project rules (marked work)

| Rule | `circuit-lab-dc.html` | `circuit-simulator-v2.html` | Evidence |
|---|---|---|---|
| Shorted-source error | ✅ | ✅ | A wire, a closed switch, an ammeter, or both terminals tied to ground across a voltage source all give **"Shorted source"**. The old 1.5 kA reading no longer appears (current is shown as 0 and nothing is solved). |
| Floating-node error | ✅ | ✅ | A separate loop with no link to ground, and a lone current source, both give **"Floating node"**. A circuit that is not joined to the ground symbol is no longer solved. |
| Missing-ground error | ✅ | ✅ | No ground symbol gives **"Missing ground"**. |
| Ground reads 0 V | ✅ | 🟢 | Every node joined to a ground symbol is exactly 0 V. Ground symbols are labelled "0 V". |
| DC answers are correct | ✅ | ✅ | 9 V across 1 kΩ + 2 kΩ gives 3.000 mA and 6.000 V. A 10 V divider (1 kΩ / 3 kΩ) gives 7.500 V. A 2 mA source into 1 kΩ + 2 kΩ gives 6.000 V and 4.000 V. An op-amp inverting amplifier gives −9.999 V for −10 V. |
| AC source | ❌ (not included) | 🟢 (bonus) | AC is a bonus and is not marked, so it does not matter that the main file has none. |

## 2. The 28 numbered prompts

| # | Prompt (short) | `circuit-lab-dc.html` | `circuit-simulator-v2.html` | Notes on the main file |
|---|---|---|---|---|
| 1 | Grid app: place DC source, resistors, ground, wires, set values, **Run** solves with nodal analysis, shows node voltages and branch currents, starts with one source and two series resistors | 🟡 | 🟢 | It solves automatically (the Run button only pauses the dot animation) and starts with a two-loop example, not one source with two resistors. |
| 2 | Black background, white parts, green current dots | 🟡 | 🟢 | Dark theme is near-black with light parts. Dots are sky-blue, arrows are green. |
| 3 | Switch, rotate, delete, undo, save, load, G·V = I, clear errors, live labels, moving dots, flip switch while running | 🟡 | 🟢 | Everything except **undo**. Errors are verified (section 1). |
| 4 | Zigzag resistor as well as box | 🟢 | 🟢 | Two resistor buttons: zigzag and box. |
| 5 | Better heading colours | 🟢 | 🟢 | Subjective. Check by eye. |
| 6 | Better page colours | 🟢 | 🟢 | Subjective. Check by eye. |
| 7 | DC current source | ✅ | 🟢 | Verified: 2 mA through 3 kΩ gives 6 V. |
| 8 | Any part rotates in all four directions | 🟢 | 🟢 | Double-click, **R**, or the editor's Rotate button turns it 90° each time. |
| 9 | Rotate without losing place | 🟢 | 🟢 | The main file rotates about the part's centre. The companion keeps the first terminal fixed. |
| 10 | Hold one end fixed, rotate the other end to match grid dots | 🟢 | 🟢 | Drag a part's end handle: the other end stays put and snaps to the grid. |
| 11 | Fix rotation alignment | 🟢 | 🟢 | Positions are rounded back to grid points after rotating. |
| 12 | Rotate left, right, up, down when clicking **Rotate** | 🟡 | 🟢 | The main file has no Rotate button in the toolbar. Use double-click, **R**, or the button inside the part editor. |
| 13 | Print option | ❌ | 🟢 | |
| 14 | Better main headings and page design | 🟢 | 🟢 | Subjective. Check by eye. |
| 15 | Resistor button with a box / zigzag choice | 🟡 | 🟢 | The main file uses two separate buttons instead of one menu. |
| 16 | Voltage and current sources under one **Source** button | ❌ | 🟢 | |
| 17 | Correct current direction with moving dots | 🟢 | 🟢 | Direction comes from the solved sign. Not checked visually. |
| 18 | Conventional current direction | 🟢 | 🟢 | Current leaves a source's + terminal. Not checked visually. |
| 19 | Show direction arrows only when the simulation starts | ❌ | 🟢 | In the main file, arrows show whenever current flows (it runs from load). |
| 20 | Independent and dependent sources in the menu, and a dot-speed button after Run | ❌ | 🟢 | |
| 21 | Screenshot button | ❌ | 🟢 | |
| 22 | Explain what an MNA nodal solver means | 🟡 | 🟢 | The Nodal tab explains it in a short note. There is no separate "What is MNA?" window. |
| 23 | Footer: all rights reserved | ❌ | 🟢 | The main file has no credit footer. The companion shows "© All rights reserved to badarriaz · Roll No. 122". |
| 24 | Add a load part, remove the old load | ❌ | 🟢 | The companion has a lamp load that glows with power. |
| 25 | Diodes, capacitors and inductors, with buttons | ❌ | 🟢 | |
| 26 | Fix the grid-snap bug | 🟢 | 🟢 | Snapping uses the canvas position and zoom. Not checked in a browser. |
| 27 | Plain **Load** and **Save** buttons, better dragging with a long press | 🟡 | 🟢 | Save/Load buttons and drag-to-pan work. There is no long-press pan. |
| 28 | More advanced dragging | 🟡 | 🟢 | The main file moves parts and has end handles. Attached wires do **not** follow a moved part, and there is no pan inertia or edge scrolling. |

**Totals for `circuit-lab-dc.html`:** 1 ✅ · 11 🟢 · 8 🟡 · 8 ❌ (28 prompts).
**Totals for `circuit-simulator-v2.html`:** 28 🟢 (solver checks in section 1 are ✅).

## 3. Later requests

| Request | `circuit-lab-dc.html` | Notes |
|---|---|---|
| Hide the AC source (DC only) | ✅ | Removed. The instructor note says AC is optional bonus work, so this is fine either way. |
| Add back shorted-source and floating-node errors | ✅ | See section 1. |
| Ground should be zero | ✅ | Exactly 0 V. |
| Change the length of parts (resistors, sources) | 🟢 | Type a length in the part editor, or drag an end handle. Wires attached to the far end follow a typed length change. Logic tested. |
| Change the size of parts | 🟢 | Size 50–300 % in the part editor. The op-amp has no size box because its pins sit on fixed grid points. |
| Results in a separate panel on the right | 🟢 | Always-open Results column with a status badge, summary cards, node voltages and branch currents. |
| Solve by the standard concepts | see below | |

### Concepts shown in the Results column (main file)

| Concept | Status | Notes |
|---|---|---|
| Nodal analysis (G·V = I) | ✅ | Equations per node, solved independently and compared with the simulator. |
| Mesh analysis | ✅ | Clockwise mesh currents with the KVL equations, element currents rebuilt from them, supermesh for a current source shared by two meshes. Not shown for op-amp circuits. |
| KCL | ✅ | Currents leaving each node sum to zero. |
| KVL | ✅ | Voltage drops around each loop sum to zero. |
| Ohm's law | ✅ | V = I·R checked for every resistor. |
| Power balance | ✅ | Supplied power equals absorbed power. |
| Thévenin and Norton | 🟢 | Pick a load resistor. Shows V_th, R_th, I_N and the equivalent circuits. |
| Maximum power transfer | 🟢 | Shown with the Thévenin result. |
| Superposition | 🟢 | One source at a time, then the sum. |

The "Method checks" row in the Results tab shows ✓ when each method agrees with the simulator.
Test circuits that passed all checks: a single loop, a two-loop circuit, a series circuit with a switch, a circuit with a shared current source (supermesh), and a 2 mA source into two resistors.

---

## 4. What is not done (main file)

Not in `circuit-lab-dc.html`: undo, print, screenshot, a single Source menu, dependent sources, dot-speed button, diodes, capacitors, inductors, lamp load, long-press pan, wires following a moved part, and the credit footer.
`circuit-simulator-v2.html` has all of these but not the Results tabs for mesh, nodal, Thévenin, Norton and superposition, nor the length and size editing.

## 5. Limits

- Nothing was run in a real browser. Visual items (colours, animation, dragging feel) need a manual check.
- Mesh and nodal tabs are skipped when the circuit contains an op-amp.
- Wires are modelled as very small resistors so their currents can be animated. Values on wires can differ from ideal by a few microvolts.

© All rights reserved to badarriaz · Roll No. 122
