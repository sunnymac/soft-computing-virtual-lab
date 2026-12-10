# Soft Computing Interactive Learning Lab — Complete v3.0
CT605A-N · Third Year B.E. (CE/IT) · Kadi Sarva Vishwavidyalaya

## Run offline or replace an older version
1. Extract the ZIP completely. Do not open the HTML inside the ZIP preview.
2. Open the extracted `soft-computing-final` folder and double-click `index.html`.
3. All eight syllabus aims are available. Click Start learning for any practical.
4. To replace a previous copy, back up the old folder, then replace its website contents with the complete contents of this folder. Keep index.html, all practical-N.html pages, CSS/JS files, images/ and programs/ together. Do not copy only index.html.
5. The website uses ordinary HTML, CSS and classic JavaScript, without fetch requests, external dependencies, or a build step. No server is required. Chrome or Edge is recommended. Browser-specific local-file restrictions may affect saved progress or clipboard access; downloads and reading remain available.

## Lessons
1. Perceptron (the approved 30-section master lesson)
2. ADALINE (batch delta rule, continuous errors, tolerance, MSE curve)
3. Autocorrelator (outer products, exact syllabus patterns, recall)
4. Heterocorrelator (exact syllabus pairs, multiple training, round trip)
5. Fuzzy set operations and max-min composition (editable membership arrays)
6. Greg Viot's fuzzy cruise controller (normalized eight-rule teaching reconstruction)
7. Air conditioner controller (nine-rule instructional model)
8. TSP using a genetic algorithm (route, crossover, mutation and generations)

All eight include detailed theory, worked mathematics, diagrams, full programs, clickable source-line explanations, live simulations, ten MCQs with feedback, six viva questions, revision and completion tracking. Faculty mode enlarges text and hides the persistent navigation to give the lesson more space for projector use; the Contents button can reopen navigation. The website supports light/dark themes and responsive layouts. Simulators have full-screen controls. Playback is provided where the algorithm has successive training/generation steps. Progress is saved locally if allowed, not shared across students or devices.

## Run the original programs
For practicals 1–5 install Python and NumPy: `python -m pip install numpy`. Practical 8 uses matplotlib: `python -m pip install matplotlib`. Open a terminal in programs/ and use `python practical_01.py` (change the number as required). Practical 6 and 7 require MATLAB with Fuzzy Logic Toolbox; open and run the .m scripts. The website's JavaScript simulations do not execute Python or MATLAB.

## Publish/update GitHub Pages
Create a public repository (e.g. soft-computing-virtual-lab) or update your existing one. Upload all contents of the extracted folder to the repository root so index.html is at the top level; include .nojekyll if possible. If replacing an existing repository, remove stale v1/v2 files that are no longer used after backing them up. In Settings > Pages, choose Deploy from a branch, main and / (root), then Save. Use the URL provided by Pages. No build command is needed. This package has not been deployed publicly.

## Verification and limitations
All six Python programs were executed and reproduced the reference outputs. MATLAB is not installed in the test environment, so the two MATLAB outputs are analytical reference values and the scripts must be checked in the laboratory. The cruise example follows the existing manual's eight-rule educational reconstruction, not an independently verified complete original Viot model; uncovered inputs are indicated in the browser. The AC controller is an instructional normalized design. Both are simulations, not hardware-control systems. The GA JavaScript seeded random generator differs from Python's, so intermediate routes may differ. All eight lessons passed targeted inline Chromium interaction checks, including code explorers, quizzes and key numerical results; direct navigation was blocked by the test environment, so direct file opening and GitHub deployment have not been independently verified here. The seven new pages were checked at 390px mobile width without horizontal page overflow.
