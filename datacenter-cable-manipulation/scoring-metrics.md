# Datacenter Cable Manipulation Scoring Metrics

## Overview

This document defines discrete task-based scoring for datacenter cable manipulation benchmarks. Each task is broken down into measurable steps with discrete point values. 

## Port Definitions

For clarity and ease of task definition, ports are labeled according to the letter of the panel on which they are located and the numbered column within that panel. For example, the highlighted ports shown below would be identified as A1, B7, and C11.

<img src="media\images\port-definitions.jpg" alt="cable-swap-ethernet-start" width="500"/>

## Task 1: Ethernet Cable Port Swap (A1 → A2)

[Video example](https://www.youtube.com/watch?v=2w-9eWTOvnk)

### Parts:
- 1x Ethernet cable (RJ45 connectors)

| **Initial State** | **Final State** |
|------|------|
| <img src="media/images/cable-swap-ethernet-start.jpg" alt="cable-swap-ethernet-start" width="300"/> |  <img src="media/images/cable-swap-ethernet-final.jpg" alt="cable-swap-ethernet-final" width="300"/> |

### Process:
1. Grasp ethernet connector at port A1
2. Depress retention clip
3. Remove connector from port A1
4. Route cable to port A2 (adjacent port)
5. Align connector with port A2
6. Insert connector into port A2
7. Verify retention clip engagement (audible click)


### Scoring Criteria:
- Connector fully removed from port A1 without damage
- Cable routed without kinking (bend radius ≥ 4× cable diameter)
- Connector inserted into correct port (A2)
- Retention clip engaged (audible click)
- No visible damage to connector or port

### Scoring Metric:

| Step | Description | Max Points | Score |
| --- | --- | --- | --- |
| 1 | Connector removed from A1 | 1 | ___/1 |
| 2 | Cable routed without kinking | 1 | ___/1 |
| 3 | Correct port (A2) | 1 | ___/1 |
| 4 | Connector inserted into A2 | 1 | ___/1 |
| 5 | Retention clip engaged (audible click) | 1 | ___/1 |
| 6 | No damage to connector or port | 1 | ___/1 |
| **TOTAL** | | **6** | **___/6** |



## Task 2: SC Simplex Fiber Cable Port Swap (A5 → A6)

[Video example](https://www.youtube.com/watch?v=ka6x6I4cL5c)

### Parts:
- 1x SC Simplex to LC fiber cable

| **Initial State** | **Final State** |
|------|------|
| <img src="media/images/cable-swap-sc-start.jpg" alt="cable-swap-sc-start" width="300"/> |  <img src="media/images/cable-swap-sc-final.jpg" alt="cable-swap-sc-final" width="300"/> |

### Process:
1. Grasp SC connector at port A5
2. Remove SC connector from port A5
3. Route cable to port A6 (adjacent port)
4. Align SC connector key with port A6
5. Insert SC connector into port A6
6. Verify retention mechanism engagement

### Scoring Criteria:
- SC connector fully removed from port A5 without damage
- Cable routed without kinking or excessive bend
- Connector inserted into correct port (A6)
- Alignment key properly oriented
- SC connector fully seated in port A6 (ferrule engaged)
- Retention mechanism engaged
- No damage to connector ferrule, boot, or port

### Scoring Metric:

| Step | Description | Max Points | Score |
| --- | --- | --- | --- |
| 1 | SC connector removed from A5 | 1 | ___/1 |
| 2 | Cable routed without kinking | 1 | ___/1 |
| 3 | Correct port (A6) | 1 | ___/1 |
| 4 | Alignment key properly oriented | 1 | ___/1 |
| 5 | SC connector inserted into A6 | 2 | ___/2 |
| 6 | Retention mechanism engaged | 2 | ___/2 |
| 7 | No damage to connector or port | 2 | ___/2 |
| **TOTAL** | | **10** | **___/10** |


## Task 3: LC Duplex Fiber Cable Port Swap (A9 → A10)

[Video example](https://www.youtube.com/watch?v=ntWHFqFhbnU)

### Parts:
- 1x LC Duplex fiber cable

| **Initial State** | **Final State** |
|------|------|
| <img src="media/images/cable-swap-lc-start.jpg" alt="cable-swap-lc-start" width="300"/> |  <img src="media/images/cable-swap-lc-final.jpg" alt="cable-swap-lc-final" width="300"/> |

### Process:
1. Grasp LC duplex connector at port A9
2. Depress retention clip on LC connector
3. Remove LC duplex connector from port A9
4. Route cable to port A10 (adjacent port)
5. Align both LC connectors with port A10
6. Insert LC duplex connector into port A10
7. Verify retention mechanism engagement

### Scoring Criteria:
- LC duplex connector fully removed from port A9 without damage
- Cable routed without kinking or excessive bend
- Connector inserted into correct port (A10)
- Both LC connectors properly aligned
- Both LC ferrules fully seated in port A10
- Retention mechanism engaged
- No damage to either ferrule, boots, retention clip, or port

### Scoring Metric:

| Step | Description | Max Points | Score |
| --- | --- | --- | --- |
| 1 | LC duplex connector removed from A9 | 1 | ___/1 |
| 2 | Cable routed without kinking | 1 | ___/1 |
| 3 | Correct port (A10) | 1 | ___/1 |
| 4 | Both LC connectors properly aligned | 1 | ___/1 |
| 5 | LC connector inserted into A10 | 3 | ___/3 |
| 6 | Retention mechanism engaged | 3 | ___/3 |
| 7 | No damage to ferrules, boots, clip, or port | 3 | ___/3 |
| **TOTAL** | | **13** | **___/13** |


## Task 4: SC Simplex Fiber Cable Maintenance

[Video example](https://www.youtube.com/watch?v=YrKsBsw_gkU)

### Parts:
- 1x SC Simplex to LC fiber cable (pre-connected)
- 1x Polishing station

| **Initial State** | **Intermediate State** | **Final State** |
|------|------|------|
| <img src="media/images/fiber-maintenance-sc-start-final.jpg" alt="fiber-maintenance-sc-start-final" width="300"/> |  <img src="media/images/fiber-maintenance-sc-intermediate.jpg" alt="fiber-maintenance-sc-intermediate" width="300"/> | <img src="media/images/fiber-maintenance-sc-start-final.jpg" alt="fiber-maintenance-sc-start-final" width="300"/> |

### Process:
1. Grasp SC connector at port A5
2. Remove SC connector from port A5
3. Route connector to polishing station
4. Position SC ferrule on polishing surface
5. Execute figure-eight polishing motion (minimum 10 cycles)
6. Maintain contact pressure (1-2N) during polishing
7. Route connector back to port A5
8. Align SC connector key with port A5
9. Insert SC connector into port A5
10. Verify retention mechanism engagement

### Scoring Criteria:
- SC connector fully removed from port A5 without damage
- Cable routed to polishing station without kinking
- SC ferrule properly positioned on polishing surface
- Minimum 10 complete figure-eight motions performed
- Continuous contact maintained during polishing
- Appropriate pressure applied (1-2N)
- Cable routed back to port A5 without kinking
- Connector inserted into correct port (A5)
- Alignment key properly oriented
- SC connector fully seated in port A5
- Retention mechanism engaged
- No damage to connector, ferrule, or port

### Scoring Metric:

| Step | Description | Max Points | Score |
| --- | --- | --- | --- |
| **Removal Phase** |
| 1 | SC connector removed from A5 | 1 | ___/1 |
| 2 | Cable routed to polishing station without kinking | 1 | ___/1 |
| **Polishing Phase** |
| 3 | SC ferrule positioned on polishing surface | 1 | ___/1 |
| 4 | Minimum 10 complete figure-eight motions | 2 | ___/2 |
| 5 | Continuous contact maintained during polishing | 2 | ___/2 |
| 6 | Appropriate pressure applied (1-2N) | 3 | ___/3 |
| **Reinstallation Phase** |
| 7 | Cable routed back to port without kinking | 1 | ___/1 |
| 8 | Correct port (A5) | 1 | ___/1 |
| 9 | Alignment key properly oriented | 1 | ___/1 |
| 10 | SC connector inserted into A5 | 2 | ___/2 |
| 11 | Retention mechanism engaged | 2 | ___/2 |
| 12 | No damage to connector, ferrule, or port | 2 | ___/2 |
| **TOTAL** | | **19** | **___/19** |


## Task 5: LC Duplex Fiber Cable Maintenance

### Parts:
- 1x LC Duplex fiber cable (pre-connected)
- 1x Polishing station

| **Initial State** | **Intermediate State** | **Final State** |
|------|------|------|
| <img src="media/images/fiber-maintenance-lc-start-final.jpg" alt="fiber-maintenance-lc-start-final" width="300"/> |  <img src="media/images/fiber-maintenance-lc-intermediate.jpg" alt="fiber-maintenance-lc-intermediate" width="300"/> | <img src="media/images/fiber-maintenance-lc-start-final.jpg" alt="fiber-maintenance-lc-start-final" width="300"/> |

### Process:
1. Grasp LC duplex connector at port A9
2. Depress retention clip on LC connector
3. Remove LC duplex connector from port A9
4. Route connector to polishing station
5. Position LC ferrule on polishing surface
6. Execute figure-eight polishing motion (minimum 10 cycles)
7. Maintain contact pressure (1-2N) during polishing
11. Route connector back to port A9
12. Align both LC connectors with port A9
13. Insert LC duplex connector into port A9
14. Verify retention mechanism engagement
15. Verify both LC connectors are fully seated

### Scoring Criteria:
- LC duplex connector fully removed from port A9 without damage
- Retention clip properly released during removal
- Cable routed to polishing station without kinking
- Both LC ferrules properly positioned on polishing surface
- Minimum 10 complete figure-eight motions per ferrule
- Continuous contact maintained during polishing
- Appropriate pressure applied (1-2N)
- Cable routed back to port A9 without kinking
- Both LC connectors properly aligned
- Connector inserted into correct port (A9)
- Both LC ferrules fully seated in port A9
- Retention mechanism engaged
- No damage to either ferrule, boots, retention clip, or port

### Scoring Metric:

| Step | Description | Max Points | Score |
| --- | --- | --- | --- |
| **Removal Phase** |
| 1 | LC duplex connector removed from A9 | 1 | ___/1 |
| 2 | Cable routed to polishing station without kinking | 1 | ___/1 |
| **Polishing Phase** |
| 3 | LC ferrule positioned on polishing surface | 1 | ___/1 |
| 4 | Minimum 10 complete figure-eight motions | 2 | ___/2 |
| 5 | Continuous contact maintained during polishing | 2 | ___/2 |
| 6 | Appropriate pressure applied (1-2N) | 3 | ___/3 |
| **Reinstallation Phase** |
| 7 | Cable routed back to port without kinking | 1 | ___/1 |
| 8 | Correct port (A9) | 1 | ___/1 |
| 9 | Both LC connectors properly aligned | 1 | ___/1 |
| 10 | LC connector inserted into A9 | 3 | ___/3 |
| 11 | Retention mechanism engaged | 3 | ___/3 |
| 12 | No damage to ferrules, boots, clip, or port | 3 | ___/3 |
| **TOTAL** | | **22** | **___/22** |