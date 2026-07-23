# Cable Harness ADI Benchmark - Assembly Instructions

## Overview

This document provides step-by-step instructions for assembling the Cable Harness ADI Benchmark. The benchmark consists of three acrylic panels (base, mid, and top) connected by standoffs, with various connectors and cable retention systems mounted throughout.

---

## Required Tools and Equipment

### Manufacturing Equipment
- **3D Printer**: Minimum build volume of 130x130x130mm
- **Laser Cutter**: Minimum cutting area of 500x500mm
  - **Alternative**: Parts can be ordered pre-cut and pre-printed from online services if you don't have access to these tools

### Hand Tools
- Phillips head screwdriver (#2)
- Crimp tool (compatible with AT connector contacts)
- Wrench or socket set for M4 hardware (optional, but helpful)

---

## Materials Required

Refer to `BOM.csv` for the complete bill of materials, including part numbers and quantities.

### Summary:
- 43× M4x16mm bolts and M4 nuts
- 40× Plastic self-tapping screws
- 4× 50mm M4 standoffs
- 9× Rubber bumper feet
- 6mm thick matte white acrylic sheets (500×500mm base, 250×500mm top, 200×200mm mid)
- 2× Main connector kits, 6-wire (AT6PS-CKIT)
- 6× Aux connector kits, 2-wire (AT2PS-CKIT)
- 6× Aux LED receptacles (AT06-2S-LED1201)
- 5× Bungee cable retention clips
- 3D printed components (see BOM for complete list)

---

## Benchmark Configuration

### Connector Mounting Choices

Two connectors on the base panel (labeled **"aux connector (choice)"**) have multiple valid mounting hole locations. Different locations result in different benchmark metrics — there is no single correct position. **Before assembly, consult [scoring_metrics.md](scoring_metrics.md)** to understand how each location affects the measured outcomes, and select the location that matches your intended benchmark configuration.

Additionally, **all base panel aux connectors can be rotated in 90° increments** (0°, 90°, 180°, 270°). The default orientation for each connector is indicated by the **laser-etched graphic on the base panel** — align the connector to match before bolting.

---

## Phase 1: Preparation

### 1.1 Laser Cutting the Acrylic Panels

You will cut three panels from 6mm matte white acrylic:

1. **Base Panel** (500×500mm):
   - Use the file `base_panel.dxf`
   - Black lines = vector cutting (cut through)
   - Red lines = raster etching (surface marking/text)

2. **Mid Panel** (200×200mm) and **Top Panel** (250×500mm):
   - Use the file `raised_panels.dxf`
   - Black lines = vector cutting (cut through)
   - Red lines = raster etching (surface marking/text)

> **Note**: The etched text and labels will help you identify mounting locations during assembly.

### 1.2 3D Printing the Components

Print all components in PLA using the following files:

- `corner_wall.3mf` — 4× Corner wall brackets
- `plain_wall.3mf` — 2× Plain wall brackets
- `pt_wall.3mf` — 1× Pass-through wall (with cable opening)
- `connect_wall.3mf` — 1× Connector mount wall
- `2-pin-housing.3mf` — 6× 2-wire connector mount bases
- `2-pin-retention.3mf` — 6× 2-wire connector mount covers
- `6-pin-housing.3mf` — 2× 6-wire connector mount bases
- `6-pin-retention.3mf` — 2× 6-wire connector mount covers

> **Tip**: If visual references are needed, refer to the 3D models or renders included with this project.

### 1.3 Cable Fabrication

Two cable harnesses must be fabricated before assembly. Each harness consists of one **6-wire main connector (AT04-6P)** branching into three **2-wire aux connectors (AT04-2P)**. Each branch carries one positive and one negative wire — 3 branches × 2 wires = **6 wires per harness**, **12 wires total** across both harnesses. All conductors are terminated using crimped wire contacts and 18 AWG stranded wire.

**Per Harness Materials:**
- 1× AT04-6P plug housing + 6× wire contacts (included in AT6PS-CKIT)
- 3× AT04-2P plug housing + 2× wire contacts each, 6 total (included in AT2PS-CKIT)
- 6× 18 AWG stranded wire, 500mm (3 positive, 3 negative — 1 of each per branch)

**Cable Lengths (per harness):**

| Branch | Wires | Length |
|--------|-------|--------|
| Branch 1 (to AT04-2P #1) | 1× positive, 1× negative | 500mm |
| Branch 2 (to AT04-2P #2) | 1× positive, 1× negative | 500mm |
| Branch 3 (to AT04-2P #3) | 1× positive, 1× negative | 500mm |

**Fabrication Steps (repeat for each of the 2 harnesses):**

1. **Cut wires** — Cut 6 wires to 500mm each (2 per branch: 1 positive, 1 negative)
2. **Strip wire ends** — Remove approximately 6mm of insulation from both ends of each wire
3. **Crimp contacts** — Using a crimp tool, crimp one wire contact onto each stripped wire end (12 contacts per harness total)
4. **Assemble aux connectors** — For each AT04-2P housing:
   - Insert the two crimped wire ends for that branch into the housing until each contact clicks securely into place
   - Press in the wedgelock to lock the contacts
5. **Assemble the main connector** — Insert all 6 remaining crimped wire ends into the AT04-6P housing, keeping wires grouped by branch
   - Press in the wedgelock to lock the contacts
6. **Verify continuity** — Use a multimeter to confirm each pin on the AT04-6P connects correctly to its corresponding pin on the intended AT04-2P, and that there are no shorts between any pins

---

## Phase 2: Attach Components to Individual Panels

In this phase, you'll attach connectors, cable retention clips, and bumpers to each panel **before** assembling the panels together.

> **Note on connector sides**: Each connector kit includes two sides — a plug (AT04-xP, used on the cable harness in Phase 1.3) and a receptacle (AT06-xS, mounted to the panels in this phase). For aux connector locations, use the **AT06-2S-LED1201** LED receptacles rather than the standard AT06-2S receptacles included in the AT2PS-CKIT.

### 2.1 Base Panel Assembly

#### Attach Aux Connectors (2-wire) to Base Panel

> **Before proceeding:** Consult [scoring_metrics.md](scoring_metrics.md) and review the [Benchmark Configuration](#benchmark-configuration) section to determine the correct mounting location and orientation for each connector. Two of the four positions (labeled **"aux connector (choice)"**) have multiple hole options — the appropriate choice depends on your intended benchmark configuration.

1. Take **4 of the AT06-2S-LED1201 aux receptacles** and their corresponding 3D printed mounting pairs
2. For each connector:
   - Slide the connector into the longer 3D printed base (the deeper piece that cradles the connector body), with the **receptacle facing away** from the mounting holes
   - Place the 3D printed cover plate over the connector

3. **Determine mounting location and orientation** before bolting each connector down:

   - **Standard positions** (labeled **"aux connector"**): Mount at the labeled hole. No location choice required.
   - **Choice positions** (labeled **"aux connector (choice)"**): Two of the four connectors use these positions. Select the hole location as determined by consulting the evaluation document — each valid location is labeled on the panel.

   - **Rotation**: All four base panel aux connectors can be rotated in **90° increments** (0°, 90°, 180°, 270°). The default orientation is indicated by the **laser-etched graphic on the base panel** — align the connector to match before bolting.

4. Once location and orientation are confirmed for each connector:
   - Position the assembly against the base panel at the chosen hole
   - Insert an **M4 bolt from the text side** of the panel, through the mounting holes
   - Secure with an **M4 nut** on the opposite side of the 3D printed mount
   - Repeat for all 4 aux connector locations on the base panel

#### Attach Bungee Cable Retention to Base Panel

1. Take **2 bungee cable retention clips**
2. For each clip:
   - Position the clip at a hole labeled **"bungee retention"**
   - Insert an **M4 bolt from the text side** of the panel, through the clip
   - Secure with an **M4 nut** on top of the clip

#### Attach Bumpers to Base Panel

1. Take **9 rubber bumper feet**
2. For each bumper:
   - Position the bumper at a hole labeled **"bumpers"**
   - Insert an **M4 bolt from the text side** of the panel, through the bumper
   - Secure with an **M4 nut** on top
   - Tighten until the bolt head is **recessed below the height of the bumper**

#### Attach Standoffs to Base Panel

1. Take **4 of the 50mm M4 standoffs**
2. For each standoff:
   - Position at a hole labeled **"standoffs"**
   - Insert an **M4 bolt from the text side** of the panel, into the threaded end of the standoff
   - Tighten securely

### 2.2 Mid Panel Assembly

#### Attach Main Connectors (6-wire) to Mid Panel

1. Take **2 of the AT06-6S main receptacles** (from AT6PS-CKIT) and their corresponding 3D printed mounting pairs
2. For each connector:
   - Slide the connector into the longer 3D printed base, with the **receptacle facing away** from the mounting holes
   - Place the 3D printed cover plate over the connector
   - Position the assembly against the mid panel at one of the holes labeled **"main connector"**
   - Insert an **M4 bolt from the text side** of the panel, through the mounting holes
   - Secure with an **M4 nut** on the opposite side of the 3D printed mount
   - Repeat for both main connector locations

#### Attach Cable Retention to Mid Panel

1. **Bungee retention**:
   - Take **1 bungee cable retention clip**
   - Position at the hole labeled **"bungee retention"**
   - Insert an **M4 bolt from the text side**, through the clip
   - Secure with an **M4 nut** on top

### 2.3 Top Panel Assembly

#### Attach Aux Connector (2-wire) to Top Panel

1. Take **1 of the AT06-2S-LED1201 aux receptacles** and its 3D printed mounting pair
2. Slide the connector into the longer 3D printed base, with the **receptacle facing away** from the mounting holes
3. Place the 3D printed cover plate over the connector
4. Position the assembly against the top panel at the hole labeled **"aux connector"**
5. Insert an **M4 bolt from the text side** of the panel, through the mounting holes
6. Secure with an **M4 nut** on the opposite side of the 3D printed mount

#### Attach Bungee Cable Retention to Top Panel

1. Take **2 bungee cable retention clips**
2. Position at the holes labeled **"bungee retention"**
3. Insert an **M4 bolt from the text side**, through each clip
4. Secure with an **M4 nut** on top of each clip

### 2.4 Connector Mount Wall Preparation

#### Attach Aux Connector (2-wire) to Connector Mount Wall

1. Take the **last AT06-2S-LED1201 aux receptacle** and its 3D printed mounting pair
2. Slide the connector into the longer 3D printed base, with the **receptacle facing away** from the mounting holes
3. Place the 3D printed cover plate over the connector
4. Position the assembly against the connector mount wall
5. Insert an **M4 bolt from the text side** of the wall, through the mounting hole
6. Secure with an **M4 nut** on the opposite side of the 3D printed mount

---

## Phase 3: Final Assembly

### 3.1 Attach Mid Panel to Base Panel

1. Position the **mid panel** on top of the 4 standoffs extending from the base panel
2. Ensure the **text is facing down** and the **connector receptacles are facing up**
3. Secure with **4× M4 bolts** threaded into the top of each standoff

### 3.2 Install Wall Brackets

All walls are attached using **plastic self-tapping screws** into the holes labeled for each wall type.

1. **Corner walls** (4×):
   - Attach the 4 corner wall brackets using self-tapping screws into holes labeled **"corner wall"**

2. **Plain walls** (2×):
   - Attach the 2 plain wall brackets using self-tapping screws into holes labeled **"plain wall"**

3. **Pass-through wall** (1×):
   - Attach the pass-through wall using self-tapping screws into holes labeled **"pass through wall"**
   - **Important**: Orient the wall so the pass-through hole is on the **upper portion**, closest to the top panel

4. **Connector mount wall** (1×):
   - Attach the connector mount wall (with connector already installed) using self-tapping screws into holes labeled **"connector mount wall"**

### 3.3 Attach Top Panel

1. Position the **top panel** on top of the 3D printed walls
2. **Critical orientation**: The large 200×200mm opening in the top panel must be **adjacent to the mid panel, NOT diagonal**
   - The mid panel occupies one "quadrant" of the base panel
   - The top panel opening should be in the adjacent "quadrant"
   - If the panel is rotated 180° from this position, the opening will be diagonal (incorrect)
3. Ensure the **text is facing down** and the **connector receptacle is facing up**
4. Secure the top panel to the walls using **plastic self-tapping screws**

---

## Phase 4: Final Verification

### Check the following:
- [ ] All connectors are securely mounted with receptacles accessible
- [ ] All cable retention clips are firmly attached
- [ ] Bolt heads are recessed below the height of the bumper feet
- [ ] All panels are level and securely fastened
- [ ] Top panel opening is properly oriented (adjacent to mid panel)
- [ ] All screws and bolts are tightened (but not over-tightened to avoid cracking acrylic)
- [ ] Remove any protective film from acrylic panels

---

## Troubleshooting

**Acrylic cracking during assembly:**
- Don't over-tighten bolts through acrylic
- Ensure holes are properly sized (not undersized from laser cutting)

**Self-tapping screws not engaging:**
- Ensure you're using screws appropriate for the 3D printed material thickness
- Pre-drill pilot holes if needed (slightly smaller than screw diameter)

**Panel alignment issues:**
- Verify standoff heights are consistent
- Check that all mounting holes align with labeled positions

---

## Additional Resources

- **3D Models**: Refer to included CAD files or renders for visual assembly reference
- **Design Files**: See `fabrication/` for panel DXF files and `fabrication/` for 3D print files (`.3mf`)

---

**Questions or Issues?** Review the design files and 3D models for additional context.
