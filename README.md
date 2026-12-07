# AttackGraph 4.1 — Enterprise Security Workflow Studio

Ethical Hacking capstone: **Graph-Based Enterprise Security Exposure Analysis and Automated Remediation Optimization Using Network Simulation**.

AttackGraph models how connected security weaknesses can expose critical enterprise assets and evaluates corrective actions. It is an offline educational simulator, not a live vulnerability scanner or exploitation tool.

## Quick start

1. Download this repository using **Code → Download ZIP** and extract it.
2. Open `index.html` in Chrome, Edge or Firefox. The published standalone HTML includes the engine and interface.
3. Load the Combined scenario and select Enterprise.

No backend, virtual machines, npm install, or internet connection is required. Alternatively, clone with Git:

```sh
git clone https://github.com/rootsolve12/AttackGraph.git
cd AttackGraph
```

Optional local server (Python 3): `python -m http.server 8000`, then visit http://localhost:8000. Stop with Ctrl+C.

## Demonstration

- Load Combined: expect three critical exposure paths.
- Inspect assets, weaknesses and incoming link policies in the workspace. Create assets from the palette and connect ports.
- Run simulation and step through the incident timeline.
- Inspect Exposure paths and capture a baseline in Remediation.
- Evaluate the remediation optimizer with a budget of one action (one remaining path) and two actions (zero remaining paths).
- Compare the baseline and export a JSON report. Load Secure as a negative control (zero paths).

## Scenario library

| Preset | Expected paths |
|---|---:|
| Secure | 0 |
| Database | 1 |
| Identity | 1 |
| Files | 1 |
| Combined | 3 |
| Banking | 1 |
| Healthcare | 1 |
| University | 1 |
| E-commerce | 3 |
| Remote workforce | 1 |
| Cloud | 1 |
| Isolated | 0 |

Sector presets may reuse topology. These counts apply to unmodified presets.

## Architecture and security model

Enterprise configuration → prerequisite checks → graph path enumeration and incident simulation → exposure scoring → bounded remediation search → reporting.

Directed connectivity, weakness categories, MFA, service availability and trust policies determine modelled transitions. Criticality >= 8 defines critical assets. Scores are heuristic indices, not calibrated probabilities. The optimizer searches a bounded set of up to twelve individually effective unit-cost candidates. Path enumeration is capped at 10,000 states. Graph and incident engines share conceptual rules; agreement is not independent empirical validation.

## Repository files and tests

| File | Purpose |
|---|---|
| `index.html` | Browser interface and styles |
| `engine.js` | Validation, scenarios, graph, simulation and remediation |
| `ui.js` | Workflow editor, timeline and reporting |
| `test.js` | Automated engine regression suite |
| `test-results.txt` | Recorded test output |
| `browser-smoke.py` | Optional Chromium smoke test |
| `.github/workflows/tests.yml` | GitHub Actions engine tests |

Run `node test.js` with Node.js 18 or newer. Expected: 52 tests passed. The optional browser test requires Python Playwright and Chromium at `/usr/bin/chromium` (adjust the executable path for other systems). Run `python browser-smoke.py` after installing those dependencies. Browser testing is not required to use the app.

## Limitations and ethical scope

Synthetic data only; no real network traffic or exploits. Visual groups are not enforced security zones. Firewall flags are inventory findings; link policies govern connectivity. Browser storage is best effort; export JSON for backup (import restores topology, not history). No backend or SQLite. Minimap, automatic playback, comprehensive drag/mobile tests and live CVE/MITRE integration are pending. Zero modelled paths does not imply zero real-world risk.

Research background: [NISTIR 7788](https://doi.org/10.6028/NIST.IR.7788). This project does not implement its full probabilistic methodology or claim compliance.

## Published package status

The GitHub repository currently contains the standalone application. Separate development source files and automated test scripts are not yet uploaded; test commands above refer to the full development release archive.
