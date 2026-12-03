# Hi, I'm Idil!

**Graduate Software Engineer** · [MSc Computing, Imperial College London, 2026] · 📍 [London, UK]

🔎 **Currently:** open to graduate software engineering roles in London.

---

## Tech I use

**Languages:** C++ · Python · JavaScript · HTML/CSS
**Frameworks & libraries:** React · Flask · PyTorch · scikit-learn · pandas · NumPy
**Tools & platforms:** Git · Docker · PostgreSQL · CI/CD · Linux · Bash · CUDA
**Practices:** REST API design · object-oriented design · unit testing · code review · Scrum
**AI-assisted development:** Claude Code for code generation, code review and learning

---

## Featured projects

### Group Holiday Planner
A collaborative web app that helps a group of friends agree on a holiday. Each traveller enters their own preferences, the app recommends destinations that suit the whole group, everyone votes, and the app then shows flights, hotels and places to visit for the winning destination. Built in a team of four.
- **Built with:** Python, Flask, Jinja2, PostgreSQL, SQLAlchemy, HTML/CSS, pytest, Docker, GitLab CI/CD
- **Highlights:**
  - A recommendation engine that combines everyone's preferences on location, trip type, budget and safety, then ranks destinations by a group match score
  - A group voting system that picks the winning destination
  - Live flight and hotel results from the Amadeus APIs, plus places to visit from OpenStreetMap (Nominatim)
  - Automated tests and a GitLab CI/CD pipeline deploying to Imperial's cloud platform (ImPaaS/Tsuru)
- **My role:** I built the voting logic and the activities recommendations.

### CXR-OOD: OOD detection in large-scale chest X-ray datasets
Finds images that don't belong in a chest X-ray dataset, such as the wrong body part, non-X-ray images or corrupted scans. It implements seven out-of-distribution detection methods on top of a research group's existing chest X-ray view classifier, and compares them head-to-head against manually verified labels.
- **Built with:** Python, PyTorch, torchvision, scikit-learn, NumPy, pandas, Jupyter, Slurm (GPU cluster)
- **Highlights:**
  - Implemented seven methods from the research literature: max softmax baseline, MaxLogit, Energy, ODIN, GradNorm, kNN and Mahalanobis
  - Built a shared evaluation framework that reports AUROC, AUPR and FPR@95% with bootstrap confidence intervals, and reruns results with no training-data leakage
  - Designed a dataset-aware reference bank for the kNN and Mahalanobis methods that avoids false alarms caused by differences between hospitals' data
  - Evaluated against more than 14,000 manually labelled images
- **Result:** Best method, Mahalanobis, reached an AUROC of 99% on verified test images.

---

## What I'm learning now

- Buiding AI agents

---

## Get in touch

- LinkedIn: [linkedin.com/in/idilerkoc](https://linkedin.com/in/idilerkoc)

<!-- OPTIONAL: a fun fact. Keep it to one line.
⚡ Fun fact: [I once built a bot that waters my plants when the soil gets dry.]
-->
