# lit-nav — sim-to-real on a mobile base: mapping and docking

Part of **[LitSim](https://github.com/Vijay-V-Scientific/litsim)** by V-Scientific
— a light MuJoCo simulation, control and task layer for robotics research.

This is the mobile-base sibling of the manipulator experiment — the same lesson on
the half of robotics that moves: a differential-drive robot maps its room from
LIDAR and returns to its charging dock, with **wheels that lie** about how far they
roll.

## The experiment

Everything hinges on the robot knowing where it is.

- **open-loop** — the robot dead-reckons from wheel commands, trusting the nominal
  wheel radius and track. Real wheels slip and wear, so its idea of its own position
  drifts; the map smears and it drives past the dock (or into a wall) because
  "origin" in its head is not origin on the floor.
- **closed-loop** — the robot localises: scan-matches its LIDAR view against the
  known room, snaps its estimate back to the truth, then steers from there. The
  wheels still lie; it just doesn't believe them about *where it is*.

The occupancy grid is written as a PGM image (a raw image LitSim owns — no plotting
library). LitSim randomises the wheel worlds and runs both.

## Measured result

| mapping quality (mean pose error) | odometry | LIDAR-localised |
|---|---|---|
| occupancy-grid clarity | 19.1 cm (smear) | **6.1 cm** (clean) |

| docking after a 13 s patrol, 12 wheel worlds (15 cm tol.) | open-loop | closed-loop |
|---|---|---|
| docked | **3 / 12** | **12 / 12** |
| median / worst distance to dock | 39 cm / 85 cm | 14 cm / 15 cm |

Dead reckoning maps a blurry room and misses the dock two times in three; LIDAR
localisation maps clearly and docks on every world.

## Install & run

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python nav_dock_s2r.py
```

This example needs only `litsim`, NumPy and SciPy (no display / no MuJoCo renderer).

## Files

- `nav_dock_s2r.py` — the whole experiment; prints the tables and writes
  `map_odometry.pgm`, `map_localised.pgm`.
