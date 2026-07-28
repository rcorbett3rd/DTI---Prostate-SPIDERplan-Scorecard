# DTI SPIDERplan Scorecard™ – Prostate

## Overview

The **DTI SPIDERplan Scorecard™ – Prostate Edition** is a Streamlit-based treatment-plan review application designed to closely match the workflow and visual presentation of the DTI Head & Neck SPIDERplan Scorecard while applying prostate-specific target and organ-at-risk scoring.

The application accepts RT Plan, RT Structure Set, and RT Dose DICOM files and produces:

- An overall SPIDERplan scorecard
- A target-only SPIDERplan scorecard
- An OAR-only SPIDERplan scorecard
- A comparative DVH
- Plan grades and treatability classifications
- Better-plan highlighting in comparison mode
- Modulation Unit Factor evaluation
- Downloadable PDF reports

## Supported Prostate Planning

The current configuration supports:

- Prostate
- Prostate and seminal vesicles
- Prostate with or without pelvic lymph nodes
- Simultaneous integrated boost plans

Default prescription mapping:

| Target label | Assumed prescription |
|---|---:|
| High | 79.2 Gy |
| Mid | 59.4 Gy |
| Low | 45.0 Gy |

When a recognizable dose appears in the PTV, CTV, or TV name, that dose overrides the High/Mid/Low assumption.

Examples:

| Structure | Evaluated prescription |
|---|---:|
| PTV_7920 | 79.2 Gy |
| PTV_5940 | 59.4 Gy |
| PTV_4500 | 45.0 Gy |
| PTV_High | 79.2 Gy |
| PTV_Mid | 59.4 Gy |
| PTV_Low | 45.0 Gy |

## Target Scoring

Target evaluation includes:

- V100% prescription coverage
- D0.03cc hotspot evaluation
- V105%
- Target coverage domain scoring
- Target dose-quality domain scoring

Prostate coverage uses a tighter scoring range:

- Preferred performance: 90–100
- Acceptable performance: 75–89.9
- Below the minimum acceptable threshold: Fail, score 0

## OAR Scoring

Configured prostate OARs include:

- Rectum
- Bladder
- Bowel Bag
- Sigmoid Colon
- Left Femoral Head
- Right Femoral Head
- Penile Bulb
- Kidneys, when present
- Cauda Equina
- Skin

Structures without configured scoring metrics are not automatically treated as failures.

## Modulation Unit Factor

The application calculates:

**MUF = Total treatment MU per fraction ÷ highest prescription dose per fraction in cGy**

The constraint is:

**MUF ≤ 5.00**

A value equal to 5.00 is acceptable. A value greater than 5.00 fails.

## Treatability Classification

| Overall score | Classification |
|---:|---|
| 75–100 | Treatable |
| 60–74.9 | Marginally Treatable |
| Below 60 | Non-Treatable / REPLAN |

## Required DICOM Files

For each plan, upload:

- RT Plan
- RT Structure Set
- RT Dose

Comparison mode requires a complete RP/RS/RD set for both Plan A and Plan B.

## Deploying to GitHub and Streamlit Community Cloud

1. Create a new, empty GitHub repository.
2. Extract this ZIP file.
3. Upload the **contents inside the extracted folder** directly to the repository root.
4. Confirm that the repository root contains `app.py` and `requirements.txt`.
5. In Streamlit Community Cloud, create a new app from the repository.
6. Set the main file path to:

```text
app.py
```

7. Deploy the app.

The repository should look like:

```text
app.py
dicom_engine.py
scoring_engine.py
reporting.py
prostate_config.json
requirements.txt
runtime.txt
README.md
.streamlit/
    config.toml
```

## Local Installation

Python 3.11 is recommended.

```bash
python -m venv .venv
```

Activate the environment:

**Windows**

```bash
.venv\Scripts\activate
```

**macOS/Linux**

```bash
source .venv/bin/activate
```

Install and run:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
streamlit run app.py
```

## Important Validation Notice

DICOM exports and contour naming vary between institutions and treatment-planning systems. All calculations, prescription assignments, structure matching, MUF values, DVHs, and scores must be validated against Eclipse/ARIA before clinical reliance.

## Legal Disclaimer

This application is an R. A. Corbett III creation and property under Varian, Siemens Healthineers.

This tool is for research, development, and plan-review support only and does not replace physician approval, physicist QA, chart rounds, institutional policy, or clinical TPS review.


## Corrected DVH normalization

This build corrects target and OAR DVH calculations:

- Calculated cumulative DVHs are no longer cumulatively summed a second time.
- Relative volume results are constrained to 0–100%.
- Absolute volume results remain in cc.
- Gy and cGy-style dose axes are normalized to Gy before evaluation.
- Plan prescription values greater than 250 are treated as cGy and converted to Gy.


## H&N feature-parity interface

This build adds the major review and comparison sections used by the H&N scorecard:

- Plan Processing
- Plan A and Plan B prescription-assignment review
- Score-inclusion checklists
- SPIDERplan Scorecard Snapshot
- Overall comparison radar chart
- Target-volume and OAR comparison tabs
- Final Metrics Table
- Side-by-side scoring table
- Detailed Review
- Target Rx assignment
- Plan Summary
- DVH / Dose Metrics
- DVH calculation warnings
- Export options
- Interactive cumulative comparison DVH

The DVH viewer supports:

- Relative volume (%)
- Absolute volume (cc)
- Gy or cGy dose-axis display
- Plan A and Plan B curves on the same graph
- Structure selection
- Hover values
- Zooming and panning
- Legend-based curve toggling


## Pre-merge prostate refinements

- V105% is calculated only for target structures containing `eval`.
- Missing prescription-matched eval targets are listed as unscored bright-blue rows.
- Plans with missing eval structures display a blue asterisk and explanation.
- Plan A uses blue and Plan B uses orange in SPIDER graphs.
- Overall and OAR radar charts use finer 10-point rings.
- Target-volume comparison displays actual V100% coverage from 70% to 100% in 5% rings.
- Coverage values above 100% are defensively capped at 100% and marked with an asterisk.
- The opening subtitle now describes optional single-plan or two-plan comparison.


## OAR assignment and target-classification refinement

- Bright blue is reserved only for missing `eval` target rows.
- Passing rows remain green, marginal rows yellow, and failed rows red.
- True target structures must begin with PTV, CTV, GTV, ITV, or TV.
- OAR-derived structures such as `Bladder-CTV` and `Rectum-PTV` remain OAR candidates.
- When multiple structures match one configured OAR, the base OAR is auto-selected.
- The user may select an OAR-minus-target structure for scoring when clinically appropriate.
- The selected structure is then used for all configured metrics for that OAR.
