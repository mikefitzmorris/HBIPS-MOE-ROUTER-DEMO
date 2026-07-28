# HBIPS-MOE-ROUTER-DEMO
Interactive demo illustrating a Mixture-of-Experts AI architecture applied to HBIPS psychiatric quality measures. Not for clinical or regulatory use.

An interactive, single-file HTML demo illustrating how a **Mixture-of-Experts (MoE)** architecture could be conceptually applied to **HBIPS (Hospital-Based Inpatient Psychiatric Services)** quality measures — where each Joint Commission measure is modeled as a specialized "expert" module, activated selectively by a gating/router network based on encounter-level data.

> **Educational illustration only.** This is not a validated quality-reporting tool. Gating weights and expert logic are hand-authored for teaching purposes and do not implement the official Joint Commission Specifications Manual numerator/denominator/exclusion rules. Do not use for clinical decision-making, regulatory reporting, or patient-specific assessment.

## What this demonstrates

- **Router / gating network** — scores every "expert" against the current encounter's features and activates only the top-k most relevant ones (sparse activation), the core efficiency principle behind real-world MoE architectures.
- **One expert per HBIPS measure** — HBIPS-1 (admission screening), HBIPS-2 (restraint hours), HBIPS-3 (seclusion hours), HBIPS-6 (continuing care plan created), HBIPS-7 (plan transmitted at discharge), plus a **retired HBIPS-5 expert** shown as permanently suppressed rather than deleted.
- **Live routing visualization** — an SVG diagram shows encounter data flowing into the router, which then draws connections only to activated experts; inactive/retired experts are visually faded or dashed.
- **Plain-language + technical views** — a "Show gating math" toggle reveals the underlying softmax computation for technical audiences, while the default view stays in plain, clinically-oriented language.
- **Adjustable top-k** — control how many experts activate per encounter to see sparsity in action.
- **Preset encounter scenarios** — quickly load example patterns (e.g., "Adolescent with seclusion episode") to see routing shift in real time.

## Running it

This is a single self-contained HTML file with no build step. React, Babel, and Tailwind CSS are loaded via CDN.

    open hbips-moe-platform-demo.html

Or just double-click the file to open it in any modern browser.

## Tech stack

- React 18 (UMD build via CDN)
- Babel Standalone (in-browser JSX transpilation)
- Tailwind CSS (CDN)
- Vanilla SVG for the network/routing diagram

## Reference

HBIPS measure specifications: [Joint Commission Specifications Manual](https://manual.jointcommission.org/) (see current release for exact numerator, denominator, exclusion, and age-stratum logic).

## License

Educational use. No warranty of clinical accuracy or fitness for regulatory reporting.
