# Sensor Configuration Template
### aBAJA 2026 — MathWorks Advanced Simulation Event

> Fill in this template and export as a PDF (`TeamID_TeamName_SensorConfig.pdf`) for submission to `docs/`.
> This configuration must be submitted to the Technical Review Team at least 2 weeks before the evaluation date.

---

## Team Details

| Field | Value |
|-------|-------|
| Team ID | *(e.g., 264005)* |
| Team Name | *(e.g., Team_Accelerators)* |
| Simulator Platform | *(e.g., CARLA, IPG CarMaker, RoadRunner Scenario)* |
| Ego Origin Reference | *(rear_axle_center / geometric_center / front_axle_center)* |
| Vehicle Length (m) | *(constant across the entire run)* |
| Vehicle Width (m) | *(constant across the entire run)* |

---

## Sensor 1 — [Type, e.g., Camera — Front]

| Parameter | Value |
|-----------|-------|
| Sensor Type | *(Camera / LiDAR / RADAR / IMU / GNSS / Custom)* |
| Primary Use | *(e.g., Lane detection, traffic signal recognition)* |
| Mount Position (x, y, z) | *(metres from rear axle centre)* |
| FOV (horizontal / vertical) | *(degrees)* |
| Update Rate (Hz) | |
| Resolution | *(e.g., 1920×1080)* |
| Noise Model | *(e.g., Gaussian, σ = 0.02)* |
| Justification | *(Why this sensor? Why these parameters?)* |

---

## Sensor 2 — [Type]

*(copy the table above for each additional sensor)*

---

## Traffic Signal Detection Method

> Describe how traffic signal state is perceived. Must be through camera-based or optical sensor channels — **not via ground-truth signal state APIs.**

*(Describe your approach here)*

---

## Notes / Additional Justification

*(Any additional context, trade-offs, or design decisions)*
