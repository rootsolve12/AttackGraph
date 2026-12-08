# AttackGraph 4.2 — guided demonstration
Open index.html in a browser, or open the standalone HTML release. No installation required. For local hosting: python -m http.server 8000 then visit http://localhost:8000. Run engine regression tests with node test.js.
1. Select Combined enterprise, then Configure attack.
2. Keep default weaknesses and choose a remediation budget of 2.
3. Run simulation & compare. Expected: 3 to 0 paths, 3 to 0 critical targets, peak score 92 to 0. Budget 1 yields 3 to 1 paths; peak score remains 92.
4. Edit settings and rerun; the baseline is captured afresh from the configured input, never overwritten by the proposed fixes.
This guided interface uses the existing 12 synthetic presets and fixed topology layouts. Custom topology editing from 4.1 is not included in this simplified interface. No real exploitation or attack probability measurement. For GitHub Pages upload index.html, engine.js, comparison.js and ui.js to the publishing root.

## Online demo
https://rootsolve12.github.io/AttackGraph/

The published index.html is self-contained. Download it and open directly in a browser for offline use.
