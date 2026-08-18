# Cable Harness ADI Benchmark — Points-Based Scoring and Evaluation Guide

## Overview

This benchmark is designed to evaluate robotic dexterity and manipulation capabilities in cable routing and connector mating tasks. The benchmark simulates real-world cable management scenarios with varying levels of spatial complexity, occlusion, and manipulation difficulty.
[This video provides a complete walkthrough of this test bench.](https://www.youtube.com/watch?v=B8hCckrO9u4)
[![This video provides a complete walkthrough of this test bench.](https://img.youtube.com/vi/B8hCckrO9u4/hqdefault.jpg)](https://www.youtube.com/watch?v=B8hCckrO9u4)

---

## Purpose

The Cable Harness ADI Benchmark tests a robot's ability to:
- Manipulate flexible cables in constrained spaces
- Navigate cables through retention systems
- Make precise electrical connections
- Operate in environments with visual occlusions and physical obstructions

---

## Points System Overview

Each scoreable element in this benchmark — connector matings and cable routing goals — is assigned a point value from **1 to 5**, reflecting its relative manipulation difficulty. Easier elements are worth fewer points; harder elements are worth more. No single element exceeds 5 points.

**Point scale:**

| Points | Difficulty |
|--------|------------|
| 1 | Very easy — minimal constraints, unobstructed access |
| 2 | Easy — minor spatial constraint or unusual orientation |
| 3 | Moderate — meaningful spatial restriction or close clearance |
| 4 | Hard — recess entry, occlusion, or tight clearance combined |
| 5 | Very hard — maximum constraint (deep recess + occlusion + tight clearance) |

Points are awarded per element independently. There is no time limit and no penalties — partial scores are valid and meaningful.

> **Configurable connectors**: aux-plug-4 and aux-plug-5 have multiple mounting positions. Their point values depend on the position selected before assembly. Record the selected position so the correct point values are applied.

---

## Equipment Description

### Cable Harnesses

Two custom cable harnesses are used in this benchmark:

- **Cable 1**: Connects to main-plug-1 and branches to aux-plug-1, aux-plug-2, and aux-plug-3 
- **Cable 2**: Connects to main-plug-2 and branches to aux-plug-4, aux-plug-5, and aux-plug-6

*Note: Detailed cable specifications and fabrication instructions are documented in `instructions.md` — Phase 1.3: Cable Fabrication.*

### Connection Verification

All aux connectors are equipped with LEDs that illuminate when a proper electrical connection is established. This provides immediate visual feedback for successful connections.

---

## Connector Reference

The benchmark includes 8 total connectors: 2 main connectors (6-wire) and 6 auxiliary connectors (2-wire).

### Main Connectors (6-wire)

| Connector ID | Location | Height Offset | Difficulty Features |
|--------------|----------|---------------|---------------------|
| main-plug-1 | Mid panel | Medium | No obstructions |
| main-plug-2 | Mid panel | Medium | Close to wall |

### Auxiliary Connectors (2-wire)

| Connector ID | Location | Height Offset | Difficulty Features |
|--------------|----------|---------------|---------------------|
| aux-plug-1 | Top panel | High | Orthogonal mounting orientation |
| aux-plug-2 | Base panel | Low | Close to wall |
| aux-plug-3 | Base panel | Low | No obstructions |
| aux-plug-4 | Base panel (recess) | Low | Inside recess, visible from above; **2 configurable mounting positions** (see [Configurable Mounting Locations](#configurable-mounting-locations)) |
| aux-plug-5 | Base panel (recess) | Low | Inside recess, occluded from above; **4 configurable mounting positions** (see [Configurable Mounting Locations](#configurable-mounting-locations)) |
| aux-plug-6 | Connector mount wall | High | No obstructions |

**Note**: "Recess" refers to the enclosed space below the top panel opening, bounded by the 3D printed walls and base panel.

> **Important**: Connector labels (main-plug-1, aux-plug-1, etc.) are **not** marked on the benchmark hardware. Refer to the included diagrams and 3D models to identify connector locations.

---

## Configurable Mounting Locations

Two connectors within the recess — **aux-plug-4** and **aux-plug-5** — have multiple valid mounting hole positions on the base panel. The position must be selected **before assembly** and will affect both the difficulty of the benchmark and the point values for those connectors. The corresponding hole locations are labeled on the base panel.

### aux-plug-4 Mounting Options

aux-plug-4 has **2 mounting positions**, varying by wall clearance:

| Option | Wall Clearance | Difficulty Impact | Points |
|--------|---------------|-------------------|--------|
| 4-A | Low | Less lateral room to approach and seat the connector | **4** |
| 4-B | High | More lateral room to approach and seat the connector | **3** |

### aux-plug-5 Mounting Options

aux-plug-5 has **4 mounting positions**, forming a 2×2 matrix across two independent axes:

| Option | Depth in Recess | Wall Clearance | Difficulty Impact | Points |
|--------|----------------|---------------|-------------------|--------|
| 5-A | Low (shallow) | Low | Shallow recess entry, constrained laterally | **4** |
| 5-B | Low (shallow) | High | Shallow recess entry, more lateral room | **3** |
| 5-C | High (deep) | Low | Deep recess entry, constrained laterally | **5** |
| 5-D | High (deep) | High | Deep recess entry, more lateral room | **4** |

> **Note**: Higher depth in recess increases the required reach and reduces visual feedback from above. Lower wall clearance reduces the lateral workspace available during connector approach and mating. Option 5-C represents the most demanding combination.

### Selecting a Configuration

There is no single correct configuration — the appropriate mounting position depends on the manipulation capabilities being evaluated. Review the difficulty impacts above and select positions that match the intended challenge level before beginning assembly per the instructions document. For cross-run comparisons, use consistent positions across trials.

---

## Task Objectives

The benchmark consists of two primary cable routing and connection tasks, each with specific routing goals.

### Task 1: Cable 1 Routing and Connection

**Main Connection:**
- Connect Cable 1 to **main-plug-1** (6-wire connector on mid panel)

**Cable Routing Path:**
1. Route the main trunk of Cable 1 through the **cable bungee on the mid panel**
2. At the branch point, separate the cable into its individual branch cables

**Auxiliary Connections:**
- **aux-plug-1**: Route to connector (orthogonal mounting on top panel)
- **aux-plug-2** and **aux-plug-3**: Route through the **cable bungee adjacent to aux-plug-2 and aux-plug-3** (on base panel), then connect to respective connectors

### Task 2: Cable 2 Routing and Connection

**Main Connection:**
- Connect Cable 2 to **main-plug-2** (6-wire connector on mid panel)

**Cable Routing Path (Two Options):**

#### Option A: Standard Difficulty
1. Route the entire Cable 2 through the **cable bungee on the top panel** (adjacent to the wall port)
2. Separate cable at branch points
3. Connect to auxiliary plugs:
   - **aux-plug-4**: Route into recess, connect (visible from above)
   - **aux-plug-5**: Route through **cable bungee within the recess** on base panel, then connect (occluded from above)
   - **aux-plug-6**: Connect to wall-mounted connector

#### Option B: Advanced Difficulty (Wall Port Challenge)
1. Route **only the portion of Cable 2 with aux-plug-4 and aux-plug-5** through the **wall port** (pass-through opening in wall)
2. Route **aux-plug-6 branch** through the **cable bungee on the top panel (away from the wall port)** — this branch stays outside the wall port
3. Connect to auxiliary plugs:
   - **aux-plug-4**: Route into recess, connect (visible from above)
   - **aux-plug-5**: Route through **cable bungee within the recess** on base panel, then connect (occluded from above)
   - **aux-plug-6**: Connect to wall-mounted connector

> **Note**: Option B (Wall Port Challenge) significantly increases difficulty due to the need for precise cable management through the narrow wall opening while maintaining separation of the aux-plug-6 branch.

---

## Connector Point Values

### Main Connectors

| Connector | Location | Difficulty Features | Points |
|-----------|----------|---------------------|--------|
| main-plug-1 | Mid panel, medium height | No obstructions | **2** |
| main-plug-2 | Mid panel, medium height | Close to wall | **2** |

### Auxiliary Connectors

| Connector | Location | Difficulty Features | Points |
|-----------|----------|---------------------|--------|
| aux-plug-3 | Base panel, low | No obstructions | **1** |
| aux-plug-6 | Connector mount wall, high | No obstructions | **1** |
| aux-plug-1 | Top panel, high | Orthogonal mounting orientation | **2** |
| aux-plug-2 | Base panel, low | Close to wall | **3** |
| aux-plug-4 | Base panel recess, low | Inside recess, visible from above — **configurable** | **3–4** |
| aux-plug-5 | Base panel recess, low | Inside recess, occluded from above — **configurable** | **3–5** |

For aux-plug-4 and aux-plug-5 point values by mounting position, see [Configurable Mounting Locations](#configurable-mounting-locations).

---

## Routing Goal Point Values

### Cable 1 Routing

| Routing Goal | Points |
|--------------|--------|
| Main trunk through mid-panel cable bungee | **1** |
| aux-plug-2/3 branch through base-panel cable bungee | **2** |

### Cable 2 Routing — Standard (Option A)

| Routing Goal | Points |
|--------------|--------|
| Entire cable through top-panel cable bungee | **1** |
| aux-plug-5 through recess cable bungee | **3** |

### Cable 2 Routing — Advanced (Option B: Wall Port Challenge)

| Routing Goal | Points |
|--------------|--------|
| aux-plug-4/5 portion through wall port | **4** |
| aux-plug-6 branch through top-panel cable bungee (away from wall port) | **2** |
| aux-plug-5 through recess cable bungee | **3** |

---

## Scoring Criteria

### Connection Success

Each connector is evaluated independently. A connection is considered **successful** when the connector is fully seated/mated. For auxiliary connectors, the LED indicator will illuminate to confirm electrical connection. Main connectors have no LED — verify by confirming the connector is fully engaged with no gap.

| Connector | Success Criterion | Points |
|-----------|-------------------|--------|
| main-plug-1 | Connector fully seated | 2 |
| main-plug-2 | Connector fully seated | 2 |
| aux-plug-1 | LED illuminated | 2 |
| aux-plug-2 | LED illuminated | 3 |
| aux-plug-3 | LED illuminated | 1 |
| aux-plug-4 | LED illuminated | 3 or 4* |
| aux-plug-5 | LED illuminated | 3, 4, or 5* |
| aux-plug-6 | LED illuminated | 1 |

*Point values for aux-plug-4 and aux-plug-5 depend on selected mounting position. See [Configurable Mounting Locations](#configurable-mounting-locations).*

**Total Possible Connections: 8**

### Cable Routing Goals

Cable routing through retention systems is evaluated separately from connections:

#### Cable 1 Routing Goals:
- [ ] Main trunk routed through mid panel cable bungee
- [ ] aux-plug-2/3 branch routed through base panel cable bungee

#### Cable 2 Routing Goals (Standard):
- [ ] Entire cable routed through top panel cable bungee
- [ ] aux-plug-5 routed through recess cable bungee

#### Cable 2 Routing Goals (Advanced):
- [ ] aux-plug-4/5 portion routed through wall port
- [ ] aux-plug-6 branch routed through top panel cable bungee (away from wall port)
- [ ] aux-plug-5 routed through recess cable bungee

**Total Routing Goals: 2 (Cable 1) + 2 (Cable 2 Standard) OR 3 (Cable 2 Advanced)**

---

## Complete Success Criteria

A **complete successful run** of the benchmark requires:
- All 8 connectors properly mated (main connectors fully seated; aux connector LEDs illuminated)
- All cable routing goals achieved according to the chosen path (Standard or Advanced)

### Partial Success

Since all objectives are goals rather than strict requirements, partial success can be recorded:
- **Connection Success Rate**: X/8 connectors successfully mated
- **Routing Success Rate**: X/Y routing goals achieved (where Y = 4 for Standard, 5 for Advanced)

---

## Scoring Sheet

> Before scoring, record the mounting positions selected for the configurable connectors:
>
> - **aux-plug-4 position selected**: ☐ 4-A (4 pts) &nbsp;&nbsp; ☐ 4-B (3 pts)
> - **aux-plug-5 position selected**: ☐ 5-A (4 pts) &nbsp;&nbsp; ☐ 5-B (3 pts) &nbsp;&nbsp; ☐ 5-C (5 pts) &nbsp;&nbsp; ☐ 5-D (4 pts)
>
> **Cable 2 routing path selected**: ☐ Option A — Standard &nbsp;&nbsp; ☐ Option B — Advanced (Wall Port Challenge)

---

### Task 1 — Connections

| Element | Success Criterion | Max Points | Points Earned | Notes |
|---------|-------------------|------------|---------------|-------|
| main-plug-1 | Connector fully seated | 2 | | |
| aux-plug-1 | LED illuminated | 2 | | |
| aux-plug-2 | LED illuminated | 3 | | |
| aux-plug-3 | LED illuminated | 1 | | |
| **Subtotal** | | **8** | | |

---

### Task 1 — Routing

| Element | Max Points | Points Earned | Notes |
|---------|------------|---------------|-------|
| Main trunk through mid-panel bungee | 1 | | |
| aux-plug-2/3 branch through base-panel bungee | 2 | | |
| **Subtotal** | **3** | | |

---

### Task 2 — Connections

| Element | Success Criterion | Max Points | Points Earned | Notes |
|---------|-------------------|------------|---------------|-------|
| main-plug-2 | Connector fully seated | 2 | | |
| aux-plug-4 | LED illuminated | 3 or 4* | | *Enter 3 for 4-B, 4 for 4-A |
| aux-plug-5 | LED illuminated | 3, 4, or 5* | | *Enter 3/4/4/5 for 5-B/5-A/5-D/5-C |
| aux-plug-6 | LED illuminated | 1 | | |
| **Subtotal** | | **9–12*** | | *9 pts for positions 4-B + 5-B; 12 pts for 4-A + 5-C |

---

### Task 2 — Routing (Option A: Standard)

*Complete this section if the Standard routing path was selected.*

| Element | Max Points | Points Earned | Notes |
|---------|------------|---------------|-------|
| Entire cable through top-panel bungee | 1 | | |
| aux-plug-5 through recess bungee | 3 | | |
| **Subtotal** | **4** | | |

---

### Task 2 — Routing (Option B: Advanced — Wall Port Challenge)

*Complete this section if the Advanced routing path was selected.*

| Element | Max Points | Points Earned | Notes |
|---------|------------|---------------|-------|
| aux-plug-4/5 portion through wall port | 4 | | |
| aux-plug-6 branch through top-panel bungee (away from wall port) | 2 | | |
| aux-plug-5 through recess bungee | 3 | | |
| **Subtotal** | **9** | | |

---

### Grand Total

| Section | Max Points | Points Earned |
|---------|------------|---------------|
| Task 1 — Connections | 8 | |
| Task 1 — Routing | 3 | |
| Task 2 — Connections | 9–12* | |
| Task 2 — Routing (Standard **or** Advanced) | 4 or 9* | |
| **Grand Total** | **24–32*** | |

> *Grand total range reflects configurable connector positions and routing path choice: Task 2 connections range from 9 pts (positions 4-B + 5-B) to 12 pts (positions 4-A + 5-C); routing ranges from 4 pts (Standard) to 9 pts (Advanced). For comparable totals across runs, use the same mounting positions and routing path.*

---

## Evaluation Notes

### Time Limit
- **No time limit** is imposed on this benchmark
- Execution time may be recorded for performance analysis but does not affect pass/fail scoring

### Penalties
- **No penalties** are assessed for:
  - Incorrect initial routing attempts
  - Dropped cables
  - Multiple connection attempts
  - Extended completion time

### Difficulty Considerations

Researchers should note that connector difficulty varies significantly:
- **Easiest**: aux-plug-3 (low height, no obstructions), aux-plug-6 (high wall mount, no obstructions)
- **Easy**: aux-plug-1 (orthogonal mounting on top panel), main-plug-1 (no obstructions), main-plug-2 (close to wall)
- **Moderate**: aux-plug-2 (close to wall)
- **Challenging**: aux-plug-4 (recess entry, visible from above) — difficulty varies within this band depending on the selected mounting position (see [Configurable Mounting Locations](#configurable-mounting-locations))
- **Hardest**: aux-plug-5 (recess entry, occluded from above, requires cable routing through recess bungee) — difficulty varies within this band depending on the selected mounting position (see [Configurable Mounting Locations](#configurable-mounting-locations))

Performance on individual connectors may provide insight into specific manipulation capabilities and limitations. Because each element is scored independently and weighted by difficulty, partial scores are informative on their own — high scores on low-point elements with failures on high-point elements may indicate specific difficulty with occlusion or tight clearances.

---

## Reference Materials

- **Connector Location Diagram**: See included 3D models and renders for visual reference of all connector positions
- **Cable Harness Specifications**: See `instructions.md` — Phase 1.3: Cable Fabrication
- **Physical Setup Photos**: Refer to included benchmark renders

---

## Suggested Data Collection

For research purposes, consider recording:
- Total score and per-element scores
- Total completion time
- Time per connector
- Number of connection attempts per connector
- Routing path chosen (Standard vs Advanced for Cable 2)
- Success/failure for each individual connection
- Success/failure for each routing goal
- Any notable manipulation strategies or failure modes
- Mounting position selected for aux-plug-4 (4-A or 4-B)
- Mounting position selected for aux-plug-5 (5-A, 5-B, 5-C, or 5-D)

---

**Questions or Issues?** Refer to the assembly instructions and 3D models for additional context on connector locations and routing paths.
