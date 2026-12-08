# AttackGraph 5.0
Graph-based enterprise security exposure analysis and automated attack simulation.

## Run
Open `index.html` in a modern browser. It contains the CSS and JavaScript inline and works offline. Select a scenario, inspect nodes, launch the automated attack, use Pause/Resume, Step, Restart or speed selection, then View results. Export JSON or print the results. Drag existing nodes to reposition them while playback is paused.

## Engine
`engine.js` is a pure JavaScript module. Twelve synthetic presets supply IPs, OS, zones, services, weaknesses, trust and firewall rules. Reconnaissance discovers directly reachable entry assets; enumeration and assessment inspect their exposed services; simulated exploitation evaluates access conditions; lateral movement repeats discovery/assessment and access checks from newly reached assets using BFS; critical exposure identifies assets rated 8 or higher. DFS enumerates simple chains with a 10,000-state cap. The report flags truncation. Risk = round(6 × target criticality + 4 × mean hop severity), a heuristic, not probability or CVSS. Impact rule is included in every report. MFA is conservatively treated as unsatisfied; prior access means modelled user/admin access at the source, not actual credentials. Firewall rules are abstract policy references, not packet forwarding. Event timestamps are deterministic simulation offsets, not wall-clock timestamps.

## Development
Node 18+ for tests: `node tests.js`. Python 3 is optional for rebuilding the standalone HTML: `python build.py`. Edit `engine.js`, `ui.js`, `style.css`, then rebuild. `regression/` preserves the original 52 tests and their original engine solely as historical regression fixtures, including optimizer tests; they are not included in the browser build. New tests exercise the new engine. No external runtime dependencies.

## Safety and limitations
All activity is simulated. No real network requests, scans, payloads, credentials or exploitation. Metadata and weaknesses are synthetic, not verified CVEs. Sector presets reuse a common topology. Canvas supports repositioning and inspection, not adding/deleting assets or edges in this release. Playback replays deterministic computed events. No remediation functionality in the runtime. No claim of production security assurance.