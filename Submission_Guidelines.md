# Submission Guidelines — aBAJA SAEINDIA 2026 | MathWorks Advanced Simulation Event

> **This is your team's official submission repository. Keep it private until the deadline. Maintain a meaningful commit history throughout the development season.**

---

## Part A — Overview

The MathWorks Advanced Simulation Event is aBAJA SAEINDIA 2026's preview of the aBAJA 2027 competition rules. Teams must build a complete autonomous driving stack capable of navigating a BAJA vehicle from a defined starting point (Point A) to a defined destination (Point B) within a structured urban simulation environment. The vehicle must navigate through intersections, comply with traffic regulations, and avoid static obstacles along the route.

**This event is fully automated — there is no presentation component.** Performance is measured entirely through structured simulation logs that teams generate and submit. The evaluation pipeline computes objective scores based on defined traffic compliance and navigation metrics.

> 📝 Participation is **optional** and **separate** from the Phase 2 Software Virtual World Simulation round.

### Event Summary

| # | Challenge | Evaluation Mode |
|---|-----------|----------------|
| 1 | Autonomous Point-A-to-Point-B Navigation (Urban Environment) | Fully automated: metric-based scoring from submitted simulation logs |

---

## Part B — System Constraints

### B.1 Real-World Reproducibility
Every design decision must be physically implementable on a real aBAJA vehicle. Any assumption or shortcut that cannot be physically reproduced on the aBAJA vehicle is **not permitted and will be penalised**.

### B.2 Permitted Sensors

| Sensor Type | Primary Use | Configurable Parameters |
|-------------|-------------|------------------------|
| Camera (Monocular / Stereo) | Lane detection, traffic sign/signal recognition, object detection | FOV, update rate, noise, mount position |
| LiDAR | 3D obstacle detection and mapping | Point density, range, noise |
| RADAR | Object detection: range, velocity | Range, resolution, angular FOV |
| IMU | Vehicle dynamics: acceleration, angular rate | Mounting position, refresh rate |
| GNSS (GPS) | Global localisation and positioning | Real-world accuracy modelling required |
| Additional / Custom Sensors | Any sensor not listed above | Must be submitted for Technical Review and approved prior to use |

**All sensors must:**
- Output raw or minimally processed data (no ground-truth object states through sensor channels)
- Use physically plausible parameterisation reflecting real-world automotive capabilities
- Be mounted at physically plausible positions on the vehicle geometry
- Be fully documented and submitted for Technical Review
- Traffic signal state may only be perceived through camera-based or optical sensor channels — **not via ground-truth signal state APIs**

### B.3 Programming Language
Any language/framework that interfaces with the chosen simulator: Python, C++, MATLAB/Simulink, ROS 2.

> 📌 **Prize eligibility:** Only teams that use MathWorks tools (MATLAB, Simulink, RoadRunner, RoadRunner Scenario, etc.) for algorithm creation, simulation, or both will be considered for prize money.

### B.4 Strictly Prohibited
- Using simulator ground-truth object state APIs (positions, velocities, traffic signal state) as algorithm inputs
- Accessing the simulator's internal scene graph or physics engine directly for perception or planning
- Hard-coding route waypoints, intersection turn sequences, or obstacle positions specific to the evaluation scenario
- Using pre-recorded sensor data from the same scenario as a replay feed during evaluation
- Any technique that bypasses genuine perception, localisation, planning, or control by exploiting simulator internals
- Falsifying or post-processing simulation logs before submission

---

## Part C — Simulation Scenario

### C.1 Environment
The mandatory simulation environment is provided by the Technical Team. Teams must import the official environment files without modification. The environment is a structured urban city block:
- 3 parallel horizontal roads × 5 vertical roads — regular grid layout
- 4 lanes per road (2 lanes per direction of travel)
- All intersections are 4-way crossings with a 4-phase traffic signal system
- Left-hand drive (LHD) — Indian traffic convention
- Clearly marked lane boundaries (solid and dashed)
- Static obstacles (barriers) at defined locations

> ⚠️ Teams must not alter the environment geometry, obstacle placement, or signal configuration.

### C.2 Navigation Task
- The BAJA vehicle begins from rest, parked on the left side of the road at **Point A**
- The vehicle must safely merge into the travel lane and navigate autonomously through the road network
- No dynamic traffic — static obstacles only
- The vehicle must traverse multiple intersections, obeying all traffic signals
- The vehicle must avoid all static obstacles (barriers) without collision
- The vehicle must reach **Point B** and come to a complete stop within the target zone

> 📌 Exact coordinates for Point A and Point B are specified in the Scenario Specification document released to teams.

### C.3 Flow of Simulation
1. Import the official environment files (OpenDRIVE / FBX / UDatasmith / glTF / RoadRunner Scene)
2. Load the scenario using the Scenario Specification document
3. Configure the BAJA vehicle dynamics and controllers to match the team's physical vehicle parameters
4. Attach and configure sensors (must be validated by Technical Review Team first)
5. Execute the autonomous simulation with log generation active
6. Export the Telemetry Log and Events Log in the formats defined in Part F

### C.4 Traffic Rules (Strictly Enforced)

| ID | Rule | Requirement | Evaluated Metric |
|----|------|-------------|------------------|
| TR-1 | Speed Limit | Must not exceed 30 km/h at any point | Speed Violation Duration (s) |
| TR-2 | Traffic Signal Compliance | Must stop at red signals with front axle behind stop line | Red Signal Violation Count |
| TR-3 | Lane Change Discipline | Lane changes must use appropriate turn indicator prior to and during manoeuvre | Indicator Violation Count |
| TR-4 | Lane Marking Compliance | Solid yellow lane markings must not be crossed under any circumstances | Yellow Line Violation Count |
| TR-5 | Collision Avoidance | Must not collide with static obstacles, barriers, or any environmental object | Collision Count |
| TR-6 | Safe Stopping | Must come to a complete stop within the designated Point B zone | Task Completion (Pass/Fail) |

### C.5 Vehicle Model
- Vehicle mass, wheelbase, and track width must reflect the team's actual aBAJA build specifications
- Tyre models must be physically representative
- The 3D vehicle geometry/mesh used in simulation must be submitted as part of the deliverables

### C.6 Environment File Formats
- OpenDRIVE (`.xodr`) — primary format for road network definition
- FBX — 3D environment geometry
- UDatasmith — Unreal Engine-based simulators
- glTF / GLB — 3D asset import
- RoadRunner Scene (`.rrscene` / `.rrscenario`) — MathWorks RoadRunner

---

## Part D — Restrictions

| ID | Restriction | Detail |
|----|-------------|--------|
| R1 | No Ground-Truth Inputs | No perfect ground-truth object positions, velocities, traffic signal state, or map data as direct algorithm inputs |
| R2 | No Simulator-Only Shortcuts | Any technique not physically replicable on a real vehicle is prohibited |
| R3 | Sensor Data Only | Algorithm inputs from configured sensor models only — no scene-graph or physics-engine access |
| R4 | No Route Hard-Coding | No hard-coded route waypoints, intersection turn sequences, or obstacle positions |
| R5 | No Environment Modification | Must use official environment files without alteration |
| R6 | Sensor Config Validation | Sensor configuration must be submitted and validated before the evaluation run |
| R7 | No Log Falsification | Logs generated directly from the simulation pipeline — cross-checked against submitted video |
| R8 | Reproducibility Required | Submitted code and configuration must produce consistent results when re-run |
| R9 | Version Control Mandatory | All source code, configuration files, and scenario files tracked in this GitHub repo with meaningful commit history |
| R10 | Individual Team Work | Cross-team sharing of core algorithm code not permitted — open-source libraries allowed with proper attribution |

**Teams CAN:** Use any compliant simulator, use open-source perception/planning libraries (OpenCV, PCL, YOLO, Nav2, OMPL, etc.) with attribution, use HD Maps / OpenDRIVE lane graphs for planning, tune sensor parameters within physically plausible ranges.

**Teams CANNOT:** Modify official environment files, share core algorithm code, or submit results not produced by the team's own algorithm.

---

## Part E — Submission Requirements

### Repository Structure

```
TeamID_TeamName/
├── src/              ← All source code (perception, localisation, planning, control)
├── config/           ← Sensor configs, vehicle parameters, map files
├── scenarios/        ← Scenario files
├── results/
│   ├── Navigation/   ← POV video + Ego Chase video + BEV trajectory plot
│   └── logs/         ← telemetry_log.csv + events_log.json
├── docs/             ← System architecture doc, sensor config report
└── README.md         ← Repository overview and run instructions
```

### File Naming Convention

All files must follow: **`TeamID_TeamName_[Deliverable]`**

| Deliverable | Example Filename |
|-------------|------------------|
| Navigation POV video | `264005_Team_Accelerators_NavigationVideo.mp4` |
| Ego Chase video | `264005_Team_Accelerators_EgoChaseVideo.mp4` |
| BEV trajectory plot | `264005_Team_Accelerators_BEV_TrajectoryPlot.png` |
| Telemetry log | `264005_Team_Accelerators_telemetry_log.csv` |
| Events log | `264005_Team_Accelerators_events_log.json` |
| System architecture doc | `264005_Team_Accelerators_SystemArchitecture.pdf` |
| Sensor configuration file | `264005_Team_Accelerators_SensorConfig.pdf` |

> ⚠️ Submissions not following this naming convention or the folder structure **may not be evaluated**.

### Complete Deliverables Checklist

| # | Deliverable | Folder | Format |
|---|-------------|--------|--------|
| 1 | Full autonomous driving stack source code | `src/` | Code |
| 2 | Navigation POV video — full A-to-B run | `results/Navigation/` | `.mp4` |
| 3 | Ego Chase video — third-person view, full A-to-B run | `results/Navigation/` | `.mp4` |
| 4 | BEV trajectory plot — ego path overlaid on map, colour-coded by velocity | `results/Navigation/` | `.png` |
| 5 | Telemetry log — per-timestep vehicle state (exact schema in Part F) | `results/logs/` | `telemetry_log.csv` |
| 6 | Events log — discrete driving events (exact schema in Part F) | `results/logs/` | `events_log.json` |
| 7 | System Architecture Document — block diagram + module interfaces + data flows | `docs/` | `.pdf` |
| 8 | Sensor Configuration File — placement, FOV, noise params, rationale | `docs/` | `.pdf` |

> 📹 Large video files (>100 MB): upload to Google Drive / OneDrive and link in your `README.md`. Ensure sharing is open to the judging panel.

### Deadlines
- **Submission deadline: 24 July 2026, 23:59 IST**
- Sensor config validation: **at least 2 weeks before** evaluation date
- Log validator scripts: released at least 4 weeks before the submission deadline
- **Do not push to main after the submission deadline**

---

## Part F — Log Format

> ⚠️ The Telemetry Log and Events Log are the **primary evaluation inputs**. Missing or non-conforming logs result in a zero score for all automated metrics.
>
> Validate locally before submitting using one of the following:
>
> **Python**
> ```bash
> python3 validate_logs.py results/logs/TeamID_TeamName_telemetry_log.csv results/logs/TeamID_TeamName_events_log.json
> ```
>
> **MATLAB**
> ```matlab
> validate_logs('results/logs/TeamID_TeamName_telemetry_log.csv', ...
>               'results/logs/TeamID_TeamName_events_log.json')
> ```
>
> Both scripts are released by the Technical Team at least 4 weeks before the submission deadline. Resolve all schema errors before submitting.

### F.1 Telemetry Log (`telemetry_log.csv`)

Generated at **minimum 10 Hz** (one row every 0.1 s). Required columns in this exact order:

| Column | Type | Description |
|--------|------|-------------|
| `timestamp_s` | float | Simulation time in seconds from start (e.g., 0.0, 0.1, 0.2…) |
| `ego_x` | float | Ego vehicle X position in world coordinates (metres) |
| `ego_y` | float | Ego vehicle Y position in world coordinates (metres) |
| `ego_speed_kmh` | float | Ego vehicle speed in km/h (always non-negative) |
| `ego_heading_deg` | float | Heading in degrees (0–360, 0 = North, 90 = East, clockwise) |
| `lateral_deviation_m` | float | Lateral distance from current lane centre (metres, positive = right of centre) |
| `indicator_state` | string | Turn signal: `none`, `left`, or `right` |
| `vehicle_length_m` | float | Overall vehicle length including bodywork (metres, constant) |
| `vehicle_width_m` | float | Overall vehicle width including bodywork (metres, constant) |
| `ego_origin_ref` | string | Reference point for ego_x/ego_y: `rear_axle_center`, `geometric_center`, or `front_axle_center` (constant, documented in sensor config) |
| `collision_flag` | int | 1 if collision contact active at this timestep, 0 otherwise |
| `signal_detected` | string | Signal state perceived by sensors: `red`, `green`, `yellow`, or `none` |
| `task_complete` | int | 1 if vehicle is within Point B zone and speed < 0.5 km/h, 0 otherwise |

**Example header and first two rows:**
```
timestamp_s,ego_x,ego_y,ego_speed_kmh,ego_heading_deg,lateral_deviation_m,indicator_state,vehicle_length_m,vehicle_width_m,ego_origin_ref,collision_flag,signal_detected,task_complete
0.0,12.40,85.20,0.0,90.0,0.02,none,2.10,1.40,rear_axle_center,0,none,0
0.1,12.40,85.21,1.2,90.1,0.03,none,2.10,1.40,rear_axle_center,0,none,0
```

### F.2 Events Log (`events_log.json`)

A valid JSON file containing a single top-level array of event objects.

**Required fields per event:**

| Field | Type | Description |
|-------|------|-------------|
| `timestamp_s` | float | Simulation time when the event occurred |
| `event_type` | string | One of: `lane_change_start`, `lane_change_end`, `lane_following`, `right_turn`, `left_turn`, `intersection_entry`, `intersection_exit`, `collision_start`, `collision_end` |
| `ego_x` | float | Ego X position at event time (metres) |
| `ego_y` | float | Ego Y position at event time (metres) |
| `details` | object | Event-specific fields (see below) |

**Required `details` fields by event type:**

| `event_type` | `details` fields |
|---|---|
| `lane_change_start` | `{ "from_lane": "<id>", "to_lane": "<id>", "indicator_active": true/false }` |
| `lane_change_end` | `{ "from_lane": "<id>", "to_lane": "<id>", "success": true/false }` |
| `lane_following` | `{ "ego_speed_kmh": <float> }` |
| `right_turn` | `{ "intersection_id": "<id>", "ego_speed_kmh": <float> }` |
| `left_turn` | `{ "intersection_id": "<id>", "ego_speed_kmh": <float> }` |
| `intersection_entry` | `{ "intersection_id": "<id>", "signal_state_detected": "red/green/yellow/none" }` |
| `intersection_exit` | `{ "intersection_id": "<id>" }` |
| `collision_start` | `{ "obstacle_id": "<id>", "ego_speed_kmh": <float> }` |
| `collision_end` | `{ "obstacle_id": "<id>", "duration_s": <float> }` |

**Example:**
```json
[
  { "timestamp_s": 4.2, "event_type": "lane_change_start", "ego_x": 15.3, "ego_y": 92.1,
    "details": { "from_lane": "R1_L2", "to_lane": "R1_L1", "indicator_active": true } },
  { "timestamp_s": 41.0, "event_type": "right_turn", "ego_x": 120.6, "ego_y": 150.2,
    "details": { "intersection_id": "I5", "ego_speed_kmh": 12.4 } }
]
```

---

## Part G — Evaluation & Scoring

All scoring is **fully automated** — no manual interpretation. The evaluation pipeline parses submitted logs and generates a scorecard.

### Scoring (out of 80 points)

| Metric | Computed From | Scoring | Max |
|--------|--------------|---------|-----|
| Task Completion | `task_complete = 1` in telemetry log | Pass = 20 pts; Fail = 0 pts. **Gates further positive scoring.** | 20 |
| Navigation Time | Timestamp of first `task_complete = 1` row | 15 × (1 − (T − T_min)/(T_max − T_min)), clamped to [0, 15] | 15 |
| Collision Penalty | `collision_flag` grouped into events | −5 pts per collision event (minimum 0) | 0 (penalty) |
| Speed Limit Compliance | Rows where `ego_speed_kmh > 30` | 10 pts minus 1 pt per second above 30 km/h | 10 |
| Red Signal Compliance | Ego position vs. stop lines + ground-truth signal timing | 10 pts minus 5 pts per violation | 10 |
| Lane Marking Compliance | Ego position vs. yellow lane markings | 10 pts minus 3 pts per crossing event | 10 |
| Indicator Compliance | `lane_change_start` with `indicator_active = false` | 5 pts minus 2 pts per violation | 5 |
| Minimum Obstacle Distance | Ego position vs. official obstacle positions | 5 pts if ≥1.0 m; 3 pts if ≥0.5 m; 1 pt if ≥0.2 m; 0 if <0.2 m | 5 |
| Lane Centering Accuracy (RMSE) | RMSE of `lateral_deviation_m` | 5 pts if ≤0.10 m; 3 pts if ≤0.20 m; 1 pt if ≤0.35 m; 0 if >0.35 m | 5 |
| **TOTAL** | | | **80** |

> T_min and T_max will be published with the evaluation pipeline script release.

> A team that does not achieve task completion receives 0 for Navigation Time but may still earn points on all compliance metrics computed from the partial run.

---

## Part H — Technical Review & Academic Integrity

**Sensor Configuration Review:** Submit to the Technical Committee at least 2 weeks before the evaluation date. Review covers: physical plausibility of sensor types and mounting positions, absence of prohibited ground-truth feeds, and presence of a traffic signal detection mechanism through sensor channels.

**Fair Play:** The Technical Committee may request a live re-run, cross-check logs against submitted video, and run submitted code independently. Teams found in violation — including log falsification, data post-processing, or cross-team algorithm sharing — will be **disqualified from aBAJA 2026** and may be barred from future events.

**Prize Eligibility:** Only teams using MathWorks tools (MATLAB, Simulink, RoadRunner, RoadRunner Scenario, etc.) for algorithm creation, simulation, or both are eligible for prize money.

---

*aBAJA SAEINDIA 2026 — MathWorks Advanced Simulation Event*  
*For queries, contact the Technical Committee via the official aBAJA SAEINDIA forum.*
