<a href="https://athome.robocup.org"><img src="https://athome.robocup.org/wp-content/uploads/2018/09/cropped-logo_RoboCupAtHome.jpg" title="RoboCup@Home logo" alt="RoboCup@Home logo"></a>

<!-- [![RoboCup@Home logo](https://athome.robocup.org/wp-content/uploads/2018/09/cropped-logo_RoboCupAtHome.jpg)](https://athome.robocup.org) -->

# 2027 RoboCup@Home Team Description Paper Template

A Team Description Paper (hereinafter referred as TDP) is an 8-pages long scientific paper, detailing information on the technical and scientific approach of the team's research.

TDPs shall use the [*Springer LNAI format*](https://link.springer.com/series/558/information-for-authors-and-editors) used in the RoboCup Symposium submissions, and has a hard limit of 8 pages including references.

[![Year](https://img.shields.io/badge/Year-2027-brightgreen.svg)](https://github.com/RoboCupAtHome/RuleBook)
[![License](http://img.shields.io/:license-mit-blue.svg?style=flat-square)](http://badges.mit-license.org)

## Contributing
Contributions to enhancing this template (e.g. typos, grammatical errors, etc.) are always welcome either as issues or pull requests.

## Prerrequisites
A complete instalation of LaTeX is all that is required to build the template. However, we strongly suggest to install cmake, git, and rubber as well to ease the building. Git is required to clone the repository. Rubber is a useful tool to build LaTeX projects easily. CMake is required only for convenience.

The bash instructions below will install all prerrequisites in an Ubuntu-based system.

```bash
sudo apt-get install texlive-full rubber build-essential
```

## TDP submission checklist

Check the requirements in Section 1.1 of the official [Submission & Review Criteria](https://athome.robocup.org/rules/submission-review-criteria/) and the TDP instructions in the [2027 Call for Participation](https://athome.robocup.org/call-for-participation-robocuphome-2027/).

- [ ] **H-P1 — Submission deadline**

  TDP must be submitted via the official submission system before the stated deadline.

- [ ] **H-P2 — File format**

  TDP must be submitted as a single PDF file. Other formats (Word, LaTeX source, etc.) are not accepted.

- [ ] **H-P3 — Template compliance**

  TDP must use the official RoboCup LNCS/Springer template without modification to fonts, margins, column layout, or heading styles. (e.g. <https://www.springer.com/gp/computer-science/lncs/conference-proceedings-guidelines>, <https://www.overleaf.com/latex/templates/springer-lecture-notes-in-computer-science/kzwwpvhwnvfj#.WuA4JS5uZpi> )

- [ ] **H-P4 — Page limit (main body)**

  The main body of the TDP must not exceed 8 pages, including all figures, tables, and references. The annex does not count toward this limit but must be appended after the references. Submissions where the main body exceeds 8 pages are rejected.

- [ ] **H-P5 — Language**

  TDP must be written entirely in English.

- [ ] **H-P6 — Team identification**

  TDP must state the full team name, institution(s), league, and at least one contact email address.

- [ ] **H-P7 — No anonymization**

  TDP must not be anonymized. Team identity must be clearly stated.

- [ ] **H-P8 — Annex required**

  A mandatory annex must be appended after the references. The annex must contain all of the following:

  1. a photo of the robot,
  2. a compact list of all third-party software used (e.g. MoveIt, YOLO),
  3. a compact description of all external computing devices if any are used,
  4. a compact description of the robot hardware.

  Home-made software solutions should be marked with an asterisk (*). An annex that is missing entirely, or that omits any of the four required elements, results in rejection. The annex must not exceed 2 pages. One page is strongly encouraged.

- [ ] **H-P9 — Produced for this year’s submission**

  The TDP must be written specifically for this year’s RoboCup qualification. The RoboCup or @Home should be mentioned in at least one of the following locations: the title page, the header, the abstract, the introduction or the annex.
