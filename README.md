# factory-floor-map

A Claude skill that draws a software system as an interactive factory floor. Components become stations (trucks, machines, silos, control cabinets, robot assembly cells, screens), and conveyor belts carry colour-coded parcels of data between them. Clicking a station shows what it does, where it lives and what flows in and out. A "trace a flow" list highlights one end-to-end path at a time, with numbered steps.

- `SKILL.md`: the instructions Claude follows (inventory, zones, station kinds, belt routing, flows, checks, keeping a map current cheaply).
- `assets/factory-floor-template.html`: a self-contained starter page. Only its DATA section changes per system; open it in a browser to see the example.

## Install

**Claude Code** (all projects): clone into your personal skills folder.

```
git clone https://github.com/jagibson/factory-floor-map ~/.claude/skills/factory-floor-map
```

For one project only, clone into `.claude/skills/factory-floor-map` inside that project.

**Claude.ai**: zip this folder and upload it where you manage your skills.

Then ask something like "map how this codebase fits together as a factory floor".
