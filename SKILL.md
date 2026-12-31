---
name: factory-floor-map
description: Draw a software system (a codebase, a Home Assistant setup, a data pipeline, a set of services or scripts) as an interactive "factory floor" page, where components are stations (trucks, machines, silos, control cabinets, robot assembly cells, screens) and conveyor belts carry colour-coded parcels of data between them, with clickable stations and step-by-step "trace a flow" highlights. Use this whenever someone wants to visualize, map, diagram or explain how their code or system fits together, asks for an architecture, data-flow or system diagram they can explore, mentions a factory, conveyor-belt, assembly-line or "stations with inputs and outputs" picture of code, or wants an existing factory-floor map updated after a change.
---

# Factory-floor map

Draws a real system as a factory: things come in at the receiving dock, are processed, controlled and assembled, and leave at shipping. Each component is a **station** and each data path is a **belt**, with moving parcels showing direction. Clicking a station shows what it does, where it lives and what goes in and out. A short list of **flows** highlights one end-to-end path at a time, with numbered steps.

The starter page is `assets/factory-floor-template.html`. Its drawing code is generic and finished. You only replace the DATA section, the block between `DATA` and `end of DATA` in the script, plus the page title, heading, intro and caption. Don't rewrite the drawing code. It already handles shadows, hazard stripes, signs, label plates, highlighting, reduced motion and dark mode, and rewriting it is where most of the cost and the bugs come from.

## 1. Inventory the real system first

The map is only worth anything if it's true. Read the actual code and config before drawing: entry points, services, schedulers, stores, config, UI and outputs. Note for each component:

- its name, and a short sub-line such as a version, entity, file or protocol
- the file(s) or entities it lives in
- one or two sentences on what it does, including any surprising behaviour (read-only, polling interval, caching)
- what flows in and out of it, as short labels: "ICS feed", "INSERT order", "taps a day"

Aim for 8 to 20 stations. Merge trivial parts, and leave out anything that isn't on a data path. A side box (kind `shed`) can hold notes such as backup or rollback tooling. Never invent components, files or behaviour. If something is uncertain, leave it out or say so in its `does` text.

## 2. Assign zones and station kinds

Zones are the five columns, left to right (`COL = [30, 340, 650, 960, 1270]`, stations 190 wide, 120px channels between zones for belts):

| Zone | Holds |
|---|---|
| Receiving dock | external inputs: feeds, webhooks, users' requests, schedules |
| Processing | services and integrations that ingest and store |
| Control room | config, flags, helpers, routing switches, themes |
| Assembly line | workers, renderers, UI components that build the output |
| Shipping | what leaves: screens, emails, outgoing APIs |

Rename the zones to fit the system if a different split reads better, but keep the left-to-right "in → out" direction. People read the map that way.

| kind | Drawn as | Use for |
|---|---|---|
| `feed` | delivery truck | external sources or destinations (APIs, feeds, webhooks, providers) |
| `timer` | clock cabinet | cron jobs, scheduled automations, polling loops |
| `machine` | orange machine with hopper | services, APIs, integrations, queues |
| `store` | grey silo | databases, files, caches, storage |
| `cabinet` | blue control panel | config files, feature flags, helpers, scripts that switch things |
| `paint` | grey cabinet with paint cans | themes, styles, templates |
| `assembly` | yellow cell with robot arm | workers, renderers, UI cards and components |
| `screen` | display on a stand | dashboards, UIs, kiosks (make it tall, about 250px) |
| `shed` | small building | notes, maintenance, tooling (no belts) |

## 3. Lay out and route belts by hand

Give every station `x` (a `COL` entry), `y` and `h` (64 to 120; screens taller). Coordinates are before the 40px header offset. Set `H` to the lowest point plus about 60.

Each belt is a list of orthogonal waypoints (`pts`) from an edge of the source station to an edge of the target. Arrows aren't needed, because the parcels move from the first point to the last. Rules that keep it readable:

- **Leave from a side and arrive at a side.** For a rightward belt, start on the source's right edge (`x + 190`), turn in the channel, and end on the target's left edge. Station-to-station within a column runs bottom edge to top edge.
- **Cross a zone only through a clear corridor**: a `y` between two stations in that column. Before choosing a `y`, list each column's occupied ranges (`y` to `y + h`, plus about 16px above for hoppers, robot arms and paint cans).
- **Keep parallel vertical runs in a channel at least 15px apart.** Belts are 11px wide. Use different `x` values inside the channel (e.g. 880, 900, 915 between 840 and 960).
- **Shared paths are fine.** Two belts that merge, such as several feeds into one service, can repeat the same final waypoints.
- **Feedback runs right to left**: a worker writing back to a store, taps on a screen going back to the UI. That's expected and worth showing. Route it through a clear corridor or along the bottom.
- **Crossings are acceptable** (they read as overpasses), but move a belt if a crossing lands on a label.

Labels: `la` is the segment index that carries the label, and `at` is its position along that segment (default 0.5). A label is about `6.1 × characters + 10` px wide. Put it on a segment long enough to hold it, in empty floor rather than over a station or another belt. A vertical segment's label is rotated, unless you set `side: 1`, which places it beside the belt. `below: 1` moves a horizontal label under its belt. Keep labels to three words or fewer.

`kind` on a belt picks the parcel colour from `CARGO` (data, event, control, write, style, output, timer). Rename or extend the cargo kinds to fit the system, and keep the colours distinct.

## 4. Flows

Write 3 to 6 flows that answer real questions, such as "How does X reach the screen?" or "What happens when someone taps Y?". Each flow lists its `links` (belt ids in order), the `nodes` it touches, and 3 to 5 plain-language `steps` that name real entities and files. Set `START` to the flow that best explains the system, so the page opens mid-story.

## 5. Check it once, then deliver

- Parse-check the script: open the page headless, or copy the script into `node --check`.
- Take one screenshot to check overlaps: `msedge|chrome --headless=new --window-size=1500,1500 --virtual-time-budget=4000 --screenshot=out.png file:///…/map.html`. Look at it once. Fix label collisions and belts running through stations, then stop. Don't loop on polish.
- Save the page somewhere durable, such as `docs/system-map.html` in the project, and commit it if the project uses git. If an artifact or page-publishing tool is available and the user wants a link, publish the file.

## Keeping a map current (cheap updates)

Building a map costs tens of thousands of tokens, mostly for reading the system and working out the layout. Updating one is cheap if you edit only the DATA section:

- **Only update it when the structure changes**: a component, connection, entity or file name is added, removed or renamed. Bug fixes, styling and refactors that keep the same parts and paths don't change the map, so leave it alone.
- **Edit in place.** Read just the DATA section, change the affected entries (a few hundred tokens), and re-route only the belts that touch them. Never regenerate the whole page for an update.
- **Re-check the caption and the `does` texts** that mention versions or dates.
- If the project wants this to happen automatically, prefer a line in its `CLAUDE.md` ("when a change adds, removes or renames a component or connection, update the DATA section of docs/system-map.html") over a hook that fires on every edit. The instruction lets Claude judge relevance. A hook on every edit pays the reading cost each time, even for changes that don't touch the structure.
