# aBAJA 2026 — MathWorks Advanced Simulation Event
### Example Submission Repository

**Organisation:** [aBaja-2026](https://github.com/aBaja-2026)

---

## Repository Structure

```
├── src/           ← Autonomous driving stack (perception, localisation, planning, control)
├── config/        ← Sensor configs, vehicle parameters, map files
├── scenarios/     ← Official environment + scenario files from Technical Team
├── results/
│   ├── Navigation/  ← POV video, Ego Chase video, BEV trajectory plot
│   └── logs/        ← telemetry_log.csv + events_log.json
├── docs/          ← System architecture doc, sensor config report
└── README.md
```

## Simulator & Setup Instructions

> *Add your simulator platform and setup/run instructions here.*

## System Overview

> *Add a brief description of your autonomous driving stack architecture here (Perception → Localisation → Planning → Control).*

## How to Run

> *Add step-by-step instructions to reproduce the simulation and generate the required logs.*

## Log Validation

Before submitting, validate your logs using one of the following options:

**Option 1 — Python**
```bash
python3 validate_logs.py results/logs/TeamID_TeamName_telemetry_log.csv results/logs/TeamID_TeamName_events_log.json
```

**Option 2 — MATLAB**
```matlab
validate_logs('results/logs/TeamID_TeamName_telemetry_log.csv', ...
              'results/logs/TeamID_TeamName_events_log.json')
```

> Both scripts are released by the Technical Team at least 4 weeks before the submission deadline. Resolve all schema errors before submitting.

---

📋 See [Submission_Guidelines.md](./Submission_Guidelines.md) for full event rules, deliverables checklist, log format, and scoring criteria.

> **Submission Deadline: 24 July 2026, 23:59 IST**
