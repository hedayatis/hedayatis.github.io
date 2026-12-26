# Sajjad (Sam) Hedayati

Operations research and decision science for manufacturing and logistics.
I build the model, then the tool people run it in. Ghent, Belgium.

This repository serves my profile page:
**[hedayatis.github.io](https://hedayatis.github.io)** and my detailed
CV: **[hedayatis.github.io/cv.html](https://hedayatis.github.io/cv.html)**
([PDF](https://hedayatis.github.io/assets/Sajjad_Hedayati_CV.pdf)).

[LinkedIn](https://www.linkedin.com/in/sajjad-hedayati-13703725a) |
[ORCID](https://orcid.org/0000-0002-1008-6288) |
[Google Scholar](https://scholar.google.com/citations?user=vNrnIkoAAAAJ)

---

## What the page is

A one-page, LinkedIn-ready portfolio of my work in operations research: exact
and stochastic optimization, discrete-event simulation, and the decision support
tools built on top of them. It opens with
the simulation tools I build for planners, then shows the
problems I have worked on -- inspection station allocation, warehouse
routing and mobile parcel-locker resupply -- with
compact schematics and measured outcomes.

## RIPPLE Optimization Lab

RIPPLE -- Recovery Inventory Planning under Probabilistic Yield and Lead-Time
External Sourcing -- is an original interactive stochastic optimization
demonstrator. It coordinates EOL disassembly, module-core reprocessing,
probabilistic recovery, refurbished-product reassembly, inventory, regular
supplier orders, emergency purchasing, and backlog.

The app uses a mixed-integer model solved by the open-source HiGHS solver. The
interface compares reactive, safety-stock, stochastic, and CVaR risk-averse
policies using synthetic data. The source repository remains private, while the
public demonstrator is available at:
**[https://ripple-optimization-lab-ixsdhfedbevujnmwyqq6qh.streamlit.app/](https://ripple-optimization-lab-ixsdhfedbevujnmwyqq6qh.streamlit.app/)**.

## ISAPDI Simulation Lab

[Launch Simulation Lab](https://isapdi-simulation-lab.onrender.com)

Explore inspection station allocation and production-line simulation through an
interactive dashboard. The portfolio links to the existing Render deployment;
the application remains maintained separately from this static website.

First launch may take 50 seconds or more while the free server wakes up.

## Retail Analytics Lab

[Launch Analytics Lab](https://hedayatis.github.io/retail-analytics-lab/) |
[Explore source on GitHub](https://github.com/hedayatis/retail-analytics-lab)

A reproducible analytics portfolio project over 1,067,371 UCI Online Retail II
transaction lines: data contracts, checksum-verified ingestion, a cleaning
ledger, DuckDB star schema, RFM segmentation and cohort retention.

The project demonstrates Python/pandas, SQL/DuckDB and base R, backed by
cross-engine parity checks and 60 passing tests. RFM has four implementations;
cohort retention has three. The browser lab displays full-population summaries
and runs R/Python RFM comparisons on a 25-customer sample.

The dataset is used for non-commercial demonstration. The language runtimes
download on first execution; project code and validation are publicly available.

## RevMode for LaTeX

[Explore RevMode on GitHub](https://github.com/hedayatis/overleaf-revmode-template) |
[Download the template ZIP](https://github.com/hedayatis/overleaf-revmode-template/archive/refs/heads/main.zip)

RevMode is a free, MIT-licensed manuscript revision workflow for Overleaf and
offline LaTeX editors. One manuscript body produces three controlled views: an
original working master with private notes, a comment-driven version with
collaborator-coloured comments, replies, suggestions and addressed text, and a
clean ready-to-submit version. A global switch accepts all pending suggestions,
while the same source also generates a point-by-point response ledger.

The public repository includes TeXstudio and command-line instructions,
cross-platform build helpers, mode-separation tests, GitHub Actions validation,
and shareable Overleaf/offline dispatch bundles.

## Selected measured outcomes

- **94.4% less computation time:** 418.50 s reduced to 23.31 s on the largest
  delayed-inspection benchmark, with the reported gap kept below 8%.
- **17% benchmark gap to 0%:** a valid inequality for joint order batching and
  picker routing with alternative locations.
- **1,200 potential meeting points:** cluster-based simulated annealing for
  re-supplying mobile parcel lockers.

These figures are published computational results under the assumptions
of each study. They are not realized savings at a company.

Publications behind the page:

- *Inspection station allocation in a production line with delayed inspection.*
  Computers & Operations Research 194, 107588 (2026).
- *A new approach to the joint order batching and picker routing problem with
  alternative locations.* IMA Journal of Management Mathematics 35(2), 241-265 (2024).
- *Re-supplying autonomous mobile parcel lockers in last-mile distribution.*
  Future Transportation 4(4), 1266-1296 (2024).

## How the page is built

Deliberately simple, and kept that way:

- **A self-contained profile page.** All page styles are inline, every technical
  drawing is hand-written inline SVG, and there is no JavaScript, framework or
  build step.
- **CSS-only animation.** The journal-paper schematics run a single slow,
  staged choreography per scene; `prefers-reduced-motion` renders the completed
  state statically instead.
- **Brand system:** warm paper, near-black ink and a single vermilion signal
  colour. Instrument Serif carries the name, the statements and every large
  number; Inter carries reading text and headings; JetBrains Mono labels
  evidence, sources and data. A route-to-decision mark doubles as the favicon.
- **Complete dark mode:** a graphite system with a brighter vermilion signal
  follows the visitor's operating-system preference, including technical
  drawings and browser chrome. Every text and accent pairing clears WCAG AA
  in both themes.
- **Zero-JavaScript motion:** the hero draws one route through a candidate set,
  sections reveal on scroll where the browser supports scroll-driven animation,
  and all of it is disabled under `prefers-reduced-motion`.
- **Print-aware.** A print stylesheet turns the dark bands white so the page
  exports cleanly to PDF.
- **Plain ASCII source.** Special characters are written as HTML entities so the
  file cannot be mangled by an editor guessing the wrong encoding.
- **Public-profile ready.** Canonical, search and Open Graph metadata support
  discovery and a clean preview when the page is shared on LinkedIn.
- **Detailed CV page.** `cv.html` carries the full CV in the same design, with
  an A4 print stylesheet. `assets/Sajjad_Hedayati_CV.pdf` is that page printed
  from Chromium; regenerate it after editing `cv.html` (any browser's
  Print -> Save as PDF on A4 gives the same layout). Neither page carries a
  phone number, availability, mobility, permit status or referee contact
  details; the tests enforce this.
- **Content policy.** Both pages allow no scripts and no forms, and load only
  their own images and Google Fonts.

The current version is stamped in the page footer.

## Revision and validation

Current revision: **4.9**. The existing two-part website revision convention is
preserved in `VERSION`, the footer, and `CHANGELOG.md`.

Run the dependency-free static checks from the repository root:

```bash
python -m unittest discover -s tests -v
```

After GitHub Pages publishes, verify the live lab buttons, the analytics source
link, the RevMode repository and ZIP links, and the startup notices in the lab
cards.
Static tests validate links and markup, not execution of the externally hosted
applications.

## License

Site content (text, drawings) (c) Sajjad Hedayati. Please do not reuse the personal content; feel
free to borrow the technical approach.
