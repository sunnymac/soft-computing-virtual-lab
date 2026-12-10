<div align="center">

# Soft Computing Interactive Learning Lab

### Learn • Visualize • Experiment • Understand

**CT605A-N | Third Year B.E. (CE/IT)**  
Kadi Sarva Vishwavidyalaya

Created and maintained by **[Sanjay Makwana](https://github.com/sunnymac)**

![Version](https://img.shields.io/badge/version-3.0-blue) ![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![License](https://img.shields.io/badge/license-MIT-green) ![Access](https://img.shields.io/badge/access-free%20%26%20open-brightgreen)

**A free, open-source, interactive learning resource for students, educators and anyone interested in Soft Computing.**

[Practicals](#practicals-covered) · [Online access](#access-the-virtual-lab-online) · [Run locally](#run-the-website-locally) · [For educators](#for-educators) · [Contribute](#contributing) · [License](#license)

</div>

## About the project

Soft Computing can be difficult to understand when students are introduced directly to mathematical equations, algorithms and programming assignments. This project aims to bridge the gap between classroom theory and laboratory implementation through a beginner-friendly, self-paced learning experience.

The portal follows the eight laboratory experiments prescribed in the **CT605A-N Soft Computing syllabus of Kadi Sarva Vishwavidyalaya**. Students can explore the concepts from scratch, follow worked numerical examples, interact with simulations, understand individual lines of code and test their knowledge.

The project was created as an open educational initiative by **Sanjay Makwana** to make technical education more accessible and to encourage learning through experimentation rather than simply copying programs.

## Key features

- Eight complete interactive laboratory lessons with syllabus-based aims.
- Beginner-friendly explanations of Soft Computing, Python and relevant mathematical concepts.
- Worked examples with intermediate calculations, diagrams and flowcharts.
- Live browser-based simulations with adjustable parameters and immediate results.
- Step-by-step algorithm execution, with playback where applicable.
- Interactive source-code explorers, copy controls and downloadable Python/MATLAB programs.
- Ten MCQs with feedback and six viva questions with answers per practical.
- Revision summaries, lesson navigation, reading progress and completion tracking.
- Faculty Mode for classroom teaching, full-screen simulator controls, light/dark themes and responsive layouts.
- Offline operation with no backend, account, API key, installation or build process required to use the website.

## Practicals covered

| No. | Experiment | Interactive learning focus |
|:--:|---|---|
| 01 | [Perceptron using Fixed Increment Learning](practical-1.html) | Weights, bias, activation, training steps, decision boundaries and logic gates |
| 02 | [ADALINE using Delta Learning Rule](practical-2.html) | Continuous error, weight updates, learning rate, MSE and convergence |
| 03 | [Autocorrelator using Bipolar Patterns](practical-3.html) | Outer products, correlation matrices and pattern recall |
| 04 | [Heterocorrelator using Multiple Training Encoding](practical-4.html) | Binary/bipolar conversion, training multiplicity and pattern association |
| 05 | [Fuzzy Set Operations and Fuzzy Relations](practical-5.html) | Membership grades, set operations, Cartesian products and max-min composition |
| 06 | [Greg Viot’s Fuzzy Cruise Controller](practical-6.html) | Membership functions, rule evaluation, aggregation and defuzzification |
| 07 | [Air Conditioner Controller](practical-7.html) | Fuzzy temperature control, rule firing and heating/cooling output |
| 08 | [Travelling Salesman Problem using Genetic Algorithm](practical-8.html) | Population, fitness, selection, crossover, mutation and route optimization |

> The lesson links above point to source files within this repository. To use the interactive rendered pages, open the GitHub Pages website or run the files locally as described below.

## Access the virtual lab online

The website is designed for **GitHub Pages**, so students can access it directly in a web browser on a computer, tablet or smartphone.

1. Visit the [Sanjay Makwana GitHub profile](https://github.com/sunnymac) and open this project's repository.
2. Open the published website link under **About**, **Deployments**, or **Settings → Pages** (if you have repository settings access).
3. Select any practical from the homepage and begin learning.

For a repository named `soft-computing-virtual-lab`, the expected GitHub Pages address is:

```text
https://sunnymac.github.io/soft-computing-virtual-lab/
```

This is an example address; the actual link depends on the repository name and whether Pages has been enabled. A GitHub account is not required to visit a public GitHub Pages website.

## Run the website locally

### Option 1: Download ZIP (recommended for beginners)

1. Open this repository on GitHub.
2. Click **Code → Download ZIP**.
3. Extract the entire ZIP file to your computer. Do not open the HTML file directly from the compressed archive.
4. Open the extracted folder containing `index.html`.
5. Double-click **`index.html`** to open it in Chrome, Edge, Firefox or another modern browser.
6. Choose an experiment and start learning.

No internet connection is required after extraction to use the site's included lessons and simulations.

### Option 2: Clone the repository

Copy the actual clone URL from **Code → HTTPS** on the repository page. For example, if the repository is named `soft-computing-virtual-lab`:

```bash
git clone https://github.com/sunnymac/soft-computing-virtual-lab.git
cd soft-computing-virtual-lab
```

Then open `index.html` in your browser. Replace the example repository name with the actual one if different.

### Option 3: Run a local web server (optional)

If your browser restricts features such as local storage or clipboard access when opening local files, open a terminal in the repository folder and run:

```bash
python -m http.server 8000
```

Visit [http://localhost:8000](http://localhost:8000) in your browser. Press `Ctrl+C` in the terminal to stop the server. Python is needed only for this optional server method, not for normal website use.

## How to use the learning portal

1. Choose a practical by reading its aim on the homepage.
2. Read the theory and prerequisite concepts in the given order.
3. Follow the worked mathematical examples before starting the simulation.
4. Change input values and algorithm parameters to observe their effect.
5. Use the step-by-step execution controls to understand intermediate results.
6. Explore the complete program and click individual code lines to learn their purpose.
7. Download and execute the corresponding laboratory program separately.
8. Complete the self-assessment quiz, revise the viva questions and mark the practical as completed.

Learning progress is saved in the current browser where local storage is available. It does not synchronize across devices or students.

## For educators

Faculty members are welcome to use, adapt and share this resource in their courses, workshops and laboratory sessions.

Enable **Faculty Mode** to enlarge text and provide more space for projector-based teaching. Use the Contents button to reopen navigation, and full-screen simulator controls to demonstrate calculations live. Students can follow the same lessons on their own devices at their own pace.

Please retain the project credit and license notice when redistributing the material. Suggestions for improving the explanations, examples, accessibility and syllabus alignment are welcome.

## Execute the original laboratory programs

The browser simulations are implemented in JavaScript. They demonstrate the algorithms without executing Python or MATLAB directly.

### Python — Practicals 1–5 and 8

Install Python, then install the required packages:

```bash
python -m pip install numpy matplotlib
```

Open a terminal in the `programs/` directory and run the desired script, for example:

```bash
python practical_01.py
python practical_02.py
python practical_08.py
```

NumPy is used in Practicals 1–5; Matplotlib is used for the route visualization in Practical 8.

### MATLAB — Practicals 6 and 7

Install MATLAB with **Fuzzy Logic Toolbox**, open the `programs/` directory in MATLAB and run:

```matlab
practical_06
practical_07
```

MATLAB is only required to execute these downloadable scripts, not to explore the corresponding browser simulations. MATLAB and its toolbox have their own licensing requirements.

## Repository structure

```text
.
├── index.html                 # Homepage and practical selection
├── practical-1.html           # Perceptron
├── practical-2.html           # ADALINE
├── practical-3.html           # Autocorrelator
├── practical-4.html           # Heterocorrelator
├── practical-5.html           # Fuzzy sets and relations
├── practical-6.html           # Fuzzy cruise controller
├── practical-7.html           # Air conditioner controller
├── practical-8.html           # TSP using genetic algorithm
├── style.css                  # Layout, themes and responsive styling
├── common.js                  # Shared settings and storage
├── lesson.js                  # Practical 1 interactions
├── extended.js                # Shared lesson functionality
├── simulators.js              # Interactive algorithms
├── images/                    # Diagrams, graphs and flowcharts
├── programs/                  # Downloadable Python and MATLAB scripts
├── .nojekyll                   # Static GitHub Pages support
└── README.md                  # Project documentation and license
```

## Deploy on GitHub Pages

Anyone may fork the repository and publish their own copy, subject to the license below.

1. Fork this repository or create a public repository and upload the website files.
2. Make sure `index.html`, all practical pages and the associated assets are at the repository root. Include `.nojekyll`.
3. Navigate to **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose the `main` branch (or the branch containing the site) and `/ (root)`.
6. Click **Save** and open the URL shown in Pages once deployment completes.

When updating an older version, back up the existing website and replace its complete contents, keeping all HTML, CSS, JavaScript, images and programs together. No build command is required.

## Verification and educational limitations

- All six Python programs were executed during development and reproduced the reference results. The website's main interactions and calculations underwent targeted inline browser tests; direct local-file navigation and public deployment were not independently verified during those tests.
- The two MATLAB scripts require verification on an installation with Fuzzy Logic Toolbox. Their expected outputs are analytical reference values.
- The cruise controller uses an eight-rule teaching reconstruction based on the lab manual, not an independently verified reproduction of Greg Viot's complete original model. The air conditioner controller is also an instructional design. Neither is intended to control real hardware.
- Intermediate genetic algorithm routes may differ between Python and JavaScript because of differences in their seeded random number generators.
- This is an independent educational resource aligned with the syllabus, not an official university publication. Students should follow their faculty's instructions for laboratory submissions and assessment.

## Contributing

Contributions from students, faculty members, developers and researchers are welcome. You can help by reporting bugs, correcting mathematical or programming explanations, improving accessibility, adding examples, or suggesting new interactive learning activities.

1. Fork the repository.
2. Create a branch for your changes.
3. Make and test the changes locally.
4. Submit a pull request with a clear description of the improvement.

For a bug report, open an issue and include the practical number, section, expected result, actual result and browser details. Please avoid including personal student information.

## Author and credits

**Sanjay Makwana**  
Educator | Computer Engineering | Artificial Intelligence & Machine Learning

GitHub: **[sunnymac](https://github.com/sunnymac)**

Project concept, educational direction, curriculum alignment and maintenance: Sanjay Makwana. The learning material and website were developed with AI-assisted drafting and coding.

The laboratory aims are based on the CT605A-N Soft Computing syllabus of Kadi Sarva Vishwavidyalaya. Credit is also due to the researchers and educators whose foundational work in neural networks, fuzzy logic and evolutionary computation makes this subject possible.

If you use this project in a classroom, workshop, assignment or related educational resource, the following acknowledgement is appreciated:

> Makwana, Sanjay (2026). *Soft Computing Interactive Learning Lab (CT605A-N), Version 3.0*. GitHub: https://github.com/sunnymac.

## License

This project's original code, diagrams and learning materials are made available under the **MIT License**. They are free to use, copy, modify, distribute and adapt for educational, personal or commercial purposes, provided the copyright and permission notice is retained as required by the license. Third-party materials, university syllabus content, trademarks and external software remain subject to their respective owners' rights and terms.

The full license is included here so that the permission terms accompany this README. A separate `LICENSE` file containing the same text is recommended if GitHub's automatic license recognition is desired.

```text
MIT License

Copyright (c) 2026 Sanjay Makwana

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Support the project

If this resource helped you learn Soft Computing, prepare for an examination, perform a laboratory experiment or teach a class, please consider:

- ⭐ **Starring this repository** on GitHub to show your support.
- Sharing it with your classmates, students and fellow educators.
- Forking it to create your own educational improvements.
- Reporting issues or contributing suggestions.
- Following [Sanjay Makwana on GitHub](https://github.com/sunnymac) for future projects.

Your feedback and support can help make this resource more useful for future learners.

---

<div align="center">

**Knowledge grows when we share it.**

Created for students. Open to everyone.

Made with a commitment to accessible education by **[Sanjay Makwana](https://github.com/sunnymac)**.

</div>
