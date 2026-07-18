# Final Report — Numerical Analysis 2026

Numerical Analysis 2026 / Individual final report.

This repository is for the **individual report** that **each group member**
submits separately after the final presentation. Go beyond a presentation
summary — include detailed analysis, personal opinions, and reflections.

Accept the assignment via GitHub Classroom:
<https://classroom.github.com/a/Q6i4ndEi>

---

## Overview

- **Individual work:** Every group member submits their own report
- **Deadline:** **July 31 (Fri), 2026, 23:59 JST**
- **Format:** Quarto `.qmd` and the rendered `.html` (plus any corresponding
  `*_files/` directory). ~~Jupyter notebook (`.ipynb`) or A4 PDF~~ — **no
  longer accepted.**

See the **Final Report** section in the course handout
[Final Presentation and Report](https://waseda-num-analysis-2026.github.io/materials/100/final-presentation-and-report.html)
for full guidelines.

---

## Requirements

### Title page (first page)

- Title of your chosen numerical analysis topic
- Your name
- Student ID

### Body

- Summary and detailed analysis of your findings related to the chosen topic
- Personal opinions and perspectives on the topic
- Any additional content that supports understanding of the subject matter

### AI Utilization Documentation

- Document your use of generative AI in report preparation and research
- Include prompt engineering strategies, model selection rationale, automation
  scripts, and how AI contributed to your outcomes
- Maintain dialogue logs and describe verification of primary sources and
  measures taken against hallucinations or inaccuracies

### Reflections

- Add a final section titled **"Reflections"**
- Reflect on the course and final group work (what worked, what was difficult,
  what you learned, and your growth)

---

## Setup

Install [Quarto](https://quarto.org/docs/get-started/) if you have not already:

```bash
quarto check
```

Create your report as a Quarto document in this repository (for example,
`final-report.qmd`). You may include Python code chunks if your topic requires
implementation or experiments.

---

## Render

Replace `final-report.qmd` with your actual filename if you use a different
name.

```bash
quarto render final-report.qmd
```

**IMPORTANT:** This creates `final-report.html` and the corresponding
`final-report_files/` directory (if your report uses embedded assets).

---

## Submission

```bash
git add final-report.qmd
git add final-report.html final-report_files
git commit -m "Submit final report"
git push
```

You may push as many times as you like before the deadline; the **last
commit before the deadline** will be graded.

**IMPORTANT:** After pushing, open your repository on GitHub and check that
the rendered HTML file is visible in the browser.

**Deadline (JST):** July 31 (Fri), 2026, 23:59

---

## Need help?

- Mattermost: <https://class.s-top.dev/numerical-analysis-2026/channels/question>
- Materials repo: <https://github.com/waseda-num-analysis-2026/materials>
- Handout: [Final Presentation and Report](https://waseda-num-analysis-2026.github.io/materials/100/final-presentation-and-report.html)
