# CircuitLab – prompts and feature status

Author: badarriaz · Roll No. 122

This file lists every prompt given for the simulator and says whether it works in **`circuit-lab-dc.html`**, a single file you open in a browser (no install).

## How to read the status

| Mark | Meaning |
|---|---|
| ✅ | **Verified.** The logic was run against known answers or simulated clicks in an automated test. |
| 🟢 | **Implemented.** The code is there, but it was checked by reading the code only. Nothing was opened in a real browser. |
| 🟡 | **Partly.** Some of it works and some is missing or different. |
| ❌ | **Not in this file.** |

Anything that depends on how the page looks or feels (colours, dragging, animation) needs a quick manual check in a browser before you rely on it.

## How errors work (the rules the simulator follows)

Nothing is solved or shown while you are drawing. Click **▶ Solve**: the circuit is checked first, and only a valid circuit runs. A problem opens a pop-up that names the error, says what it means and how to fix it, and the offending part is drawn in red.

| Error | Concept | When it is raised |
|---|---|---|
| **Missing ground** | Node voltages are measured from a 0 V reference. With no ground symbol there is no reference, so the equations cannot be solved. | The circuit is closed (every part end is attached) but has no ground symbol. |
| **Unconnected terminal** | One end of a part is not attached to any wire or other part. The circuit is open there, so no current can flow through that part. | Any part end is loose, even just one end of one resistor. This is checked before the ground. |
| **Short circuit** (source) | A zero-resistance path (wire, closed switch, ammeter, ground) joins both ends of a voltage source, so the current would be V ÷ 0. | The path across a source is found, or sources form a loop with no resistance. |
| Short circuit (resistor) | A wire across a *resistor* bypasses it. The current is limited by the other resistors, so this is **not** an error. | The circuit still solves. The bypassed part shows 0 A and a red warning appears. |
| Floating node | Part of the circuit has no path back to ground, so its voltages are undefined. | A loop is not linked to ground, or only a switch or current source links it. |

Order of checks: unconnected terminal → missing ground → short circuit → floating node. While the circuit is running, changing a value (or flipping a switch) re-solves it live. Changing the layout stops the run, and you click Solve again.

---

## 1. Project rules (marked work)

| Rule | Status | Evidence |
|---|---|---|
| Short circuit (as in the textbook picture) | ✅ | A wire (or a closed switch or ammeter) across a **resistor** bypasses it. The circuit is still solved correctly: **R2 shows "I = 0 A (bypassed)"**, the rest of the circuit draws more current (12 V, 4 Ω + 2 Ω: 2 A becomes 3 A), the dots and arrows turn red, and a "Short circuit" warning appears. A short across a **voltage source**, or two sources in parallel, cannot be solved and gives the blocking error **"Short circuit — source V1 is shorted"**. |
| Floating-node error | ✅ | A separate loop with no link to ground, and a lone current source, both give **"Floating node"**. A circuit that is not joined to the ground symbol is not solved. |
| Missing-ground error | ✅ | A closed circuit with no ground symbol gives **"Missing ground"**. If it also contains a short, as in the picture drawn without a ground, the message starts with **"Short circuit"** and reminds you to add a ground. |
| Unconnected terminal / ground / wire | ✅ | If even **one end** of a resistor (or any part) is not attached to the circuit, the error is **"Unconnected terminal"** and names the part and the grid position of the loose end. A ground symbol that touches nothing and a wire attached to no part are also errors. The offending item is drawn in red. A ground only counts when it sits on a wire or on a part's terminal. A short dangling wire stub on a connected circuit is still allowed. |
| Ground reads 0 V | ✅ | Every node joined to a ground symbol is exactly 0 V. Ground symbols are labelled "0 V". |
| DC answers are correct | ✅ | 9 V across 1 kΩ + 2 kΩ gives 3.000 mA and 6.000 V. A 10 V divider (1 kΩ / 3 kΩ) gives 7.500 V. A 2 mA source into 1 kΩ + 2 kΩ gives 6.000 V and 4.000 V. An op-amp inverting amplifier gives −9.999 V for −10 V. |
| AC source | ❌ (not included) | AC is a bonus and is not marked, so it does not matter that it is absent. |

## 2. The 28 numbered prompts

| # | Prompt (short) | Status | Notes |
|---|---|---|---|
| 1 | Grid app: place DC source, resistors, ground, wires, set values, **Run** solves with nodal analysis, shows node voltages and branch currents, starts with one source and two series resistors | 🟡 | It solves automatically (the Run button only pauses the dot animation) and starts with a two-loop example, not one source with two resistors. |
| 2 | Black background, white parts, green current dots | 🟡 | Dark theme is near-black with light parts. Dots are sky-blue, arrows are green. |
| 3 | Switch, rotate, delete, undo, save, load, G·V = I, clear errors, live labels, moving dots, flip switch while running | 🟡 | Everything except **undo**. Errors are verified (section 1). |
| 4 | Zigzag resistor as well as box | 🟢 | Two resistor buttons: zigzag and box. |
| 5 | Better heading colours | 🟢 | Subjective. Check by eye. |
| 6 | Better page colours | 🟢 | Subjective. Check by eye. |
| 7 | DC current source | ✅ | Verified: 2 mA through 3 kΩ gives 6 V. |
| 8 | Any part rotates in all four directions | 🟢 | Double-click, **R**, or the editor's Rotate button turns it 90° each time. |
| 9 | Rotate without losing place | 🟢 | Rotation is about the part's centre, so it stays where it is. |
| 10 | Hold one end fixed, rotate the other end to match grid dots | 🟢 | Drag a part's end handle: the other end stays put and snaps to the grid. |
| 11 | Fix rotation alignment | 🟢 | Positions are rounded back to grid points after rotating. |
| 12 | Rotate left, right, up, down when clicking **Rotate** | 🟡 | No Rotate button in the toolbar. Use double-click, **R**, or the button inside the part editor. |
| 13 | Print option | ❌ |  |
| 14 | Better main headings and page design | 🟢 | Subjective. Check by eye. |
| 15 | Resistor button with a box / zigzag choice | 🟡 | Two separate buttons instead of one menu. |
| 16 | Voltage and current sources under one **Source** button | ❌ |  |
| 17 | Correct current direction with moving dots | 🟢 | Direction comes from the solved sign. Not checked visually. |
| 18 | Conventional current direction | 🟢 | Current leaves a source's + terminal. Not checked visually. |
| 19 | Show direction arrows only when the simulation starts | ❌ | Arrows show whenever current flows (it runs from load). |
| 20 | Independent and dependent sources in the menu, and a dot-speed button after Run | ❌ |  |
| 21 | Screenshot button | ❌ |  |
| 22 | Explain what an MNA nodal solver means | 🟡 | The Nodal tab explains it in a short note. There is no separate "What is MNA?" window. |
| 23 | Footer: all rights reserved | ❌ | There is no credit footer in this file. |
| 24 | Add a load part, remove the old load | ❌ |  |
| 25 | Diodes, capacitors and inductors, with buttons | ❌ |  |
| 26 | Fix the grid-snap bug | 🟢 | Snapping uses the canvas position and zoom. Not checked in a browser. |
| 27 | Plain **Load** and **Save** buttons, better dragging with a long press | 🟡 | Save/Load buttons and drag-to-pan work. There is no long-press pan. |
| 28 | More advanced dragging | 🟡 | Parts move and have end handles. Attached wires do **not** follow a moved part, and there is no pan inertia or edge scrolling. |

**Totals:** 1 ✅ · 11 🟢 · 8 🟡 · 8 ❌ (28 prompts).

## 3. Later requests

| Request | Status | Notes |
|---|---|---|
| Hide the AC source (DC only) | ✅ | Removed. The instructor note says AC is optional bonus work, so this is fine either way. |
| Add back shorted-source and floating-node errors | ✅ | See section 1. |
| Ground should be zero | ✅ | Exactly 0 V. |
| Change the length of parts (resistors, sources) | ✅ | Type a length in the part editor, or drag the handle at either end sideways (with Select or any part tool). A "length N" tag follows the pointer. Wires attached to the far end follow a typed length change. Tested. |
| Change the size of parts | 🟢 | Size 50–300 % in the part editor. The op-amp has no size box because its pins sit on fixed grid points. |
| Place a part right next to (or on the end of) another part without its editor opening | ✅ | With a part tool selected, a click always places a new part. Only the Select tool opens the editor. Tested by simulated clicks. |
| Results in a separate panel on the right | 🟢 | Always-open Results column with a status badge, summary cards, node voltages and branch currents. |
| Put the given scenarios in the Examples menu | ✅ | The **Examples** dropdown has two groups. *Working circuits:* series-parallel, two sources, bridge, the 6 mA edit test, normal circuit (12 V, 4 Ω + 2 Ω), short circuit (wire across R2), series loop with switch, op-amp amplifier, two-loop circuit. *Error cases:* no ground, unconnected resistor end, shorted source, short circuit drawn without a ground. Each one loads the circuit and shows a note with the expected result. All 13 were loaded through the menu and checked. |
| Neater interface | 🟢 | Tool palette grouped under headings, a status bar with the tool hint, grid position and zoom, labels on soft backgrounds so they stay readable, and red dots and a "bypassed" label for short circuits. Visual only: check by eye. |
| Solve button: nothing runs until you click it, and errors pop up after clicking it | ✅ | Before Solve there are no results, dots or currents. Solve checks the circuit, then either runs it or opens an error pop-up (no ground, unconnected terminal, short circuit, floating node, stray ground or wire, empty grid). The button turns into Stop while it runs. Flipping a switch or editing a value while it runs re-solves it live, and a switch that creates a short stops the run with the pop-up. Checked with simulated clicks, 36 checks, none showing NaN or a crash. |
| Solve by the standard concepts | see below | |

### Concepts shown in the Results column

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

## 3b. Worked test circuits

Each circuit was built on the grid and solved by the simulator, and the answers were compared with hand calculations. All of them also passed the Method checks (KCL, KVL, Ohm, Mesh, Nodal, Power).

| Circuit | Expected | Simulator | Result |
|---|---|---|---|
| Series-parallel: 12 V → 1 kΩ → (1 kΩ ∥ 1 kΩ) | 8 mA total, 4 mA per branch, 4 V across the pair | 8.000 mA, 4.000 mA and 4.000 mA, 4.000 V | ✅ |
| Two sources: 10 V –1 kΩ– A –1 kΩ– 15 V, 1 kΩ from A to ground | A = 8.33 V, 1.67 mA and 6.67 mA | A = 8.333 V, 1.667 mA and 6.667 mA | ✅ |
| Bridge: 12 V, 1 kΩ/2 kΩ and 2 kΩ/1 kΩ sides, 1 kΩ across | 6.86 V, 5.14 V, 1.71 mA across, 8.57 mA total | 6.857 V, 5.143 V, 1.714 mA, 8.571 mA | ✅ |
| No ground symbol | Clear error | "Missing ground" | ✅ |
| One resistor end unattached | Clear error | "Unconnected terminal" with the grid position | ✅ |
| Source shorted (wire, closed switch, ammeter) | Clear error | "Short circuit" | ✅ |
| Two sources in parallel | Clear error | "Short circuit" | ✅ |
| Loop with no link to ground | Clear error | "Floating node" | ✅ |
| Normal circuit: 12 V, R1 = 4 Ω, R2 = 2 Ω in series | 2 A through both | 2.000 A and 2.000 A, no warning | ✅ |
| Short circuit: wire across R2 (the picture) | R2 = 0 A, current rises to 3 A | R1 = 3.000 A, R2 = 0 A, "Short circuit" warning, red dots | ✅ |
| Same short circuit drawn with no ground | Clear message | "Short circuit — R2 is bypassed…" plus a reminder to add a ground | ✅ |
| Edit: change one 1 kΩ to 2 kΩ in the 6 mA circuit (12 V, 1 kΩ + 1 kΩ) | 4 mA | 4.000 mA (typed "2k" into the part editor), back to 6.000 mA on "1k" | ✅ |
| Delete a part or a wire from that circuit | Clear error | "Unconnected terminal" | ✅ |
| Bad value typed in the editor ("-5", "abc") | Ignored | Value unchanged | ✅ |

In every error case there was no NaN, no crash, and all results panels (Results, Mesh, Nodal, KCL/KVL, Ohm/Power) rendered without NaN.
Wires are modelled as 1 µΩ resistors, so values on wires can differ from the exact answer by a few microvolts, even at 3 A.

---

## 4. What is not done

Undo, print, screenshot, a single Source menu, dependent sources, a dot-speed button, diodes, capacitors, inductors, a lamp load, long-press pan, wires following a moved part, and the credit footer.

## 5. Limits

- Nothing was run in a real browser. Visual items (colours, animation, dragging feel) need a manual check.
- Mesh and nodal tabs are skipped when the circuit contains an op-amp.
- A voltmeter does not count as a path to ground, so a node held only by a voltmeter reports "Floating node".
- Wires are modelled as 1 µΩ resistors so their currents can be animated. Values on wires can differ from ideal by a few microvolts.

© All rights reserved to badarriaz · Roll No. 122
