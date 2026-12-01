# 2026 Vendor's Technicians Evaluation: DEMO website

Practice copy of the evaluation app. **It never talks to Google:** registrations, exams and practice scores stay only in
the visitor's own browser.

- Theoretical exam: a practice exam with **sample questions** (general knowledge). The real questions are never published.
- Practical: log in with the demo PIN **2468**. Every station shows **sample scenarios** only.
- To try the afternoon session in the morning, add `?session=PM` to a page address (e.g. `exam.html?session=PM`).
- "Start over" in the yellow banner clears this browser's demo data.

This folder is generated from the main project with `node tools/build-demo.mjs`. Don't edit it by hand.
