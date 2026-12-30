# 🌳 RootWitness — Urban Tree Evidence Lab

**Observe. Document. Compare. Preserve.**

RootWitness is a browser-based environmental documentation tool designed to help people systematically record urban trees, document visible environmental conditions, track observations over time, and generate structured evidence reports.

Instead of relying on scattered photographs and informal notes, RootWitness gives every tree its own digital case file.

---

## 🌱 The Problem

Urban trees are an important part of our environment, but changes to their surroundings can go undocumented.

Soil compaction, construction activity, exposed roots, trunk damage, and visible canopy changes are examples of conditions worth observing and recording.

Without consistent documentation, it can be difficult to compare observations over time or preserve useful environmental evidence.

## 💡 Our Solution

RootWitness provides a structured way to document urban trees through:

- Individual tree profiles.
- Dated observation records.
- Environmental condition indicators.
- Photograph documentation.
- Observation timelines.
- Before-and-after photograph comparison.
- Evidence completeness guidance.
- Printable tree evidence reports.

The goal is to make environmental observation more systematic and accessible.

---

## ✨ Features

### 1. Tree Registry
- Register individual trees.
- Record common and scientific names.
- Add tree categories and general location descriptions.
- Search and manage tree records.
- Edit or delete existing records.

### 2. Structured Observations

Create multiple observations for each tree and document:

- Weather conditions.
- Canopy changes.
- Leaf condition.
- Bark and trunk condition.
- Soil surface condition.
- Nearby construction or disturbance.
- Exposed or disturbed roots.
- Environmental notes.

### 3. Experimental Evidence Indicator

RootWitness includes five visible evidence indicators:

1. Soil surface appears compacted.
2. Recent construction or excavation nearby.
3. Visible trunk or bark damage.
4. Roots visibly exposed or disturbed.
5. Noticeable canopy or leaf changes.

Each selected indicator contributes 20 points to an experimental documentation score.

**Important:** This is an unvalidated documentation heuristic, not a scientifically validated tree-health assessment. It does not diagnose disease, determine tree safety, or establish whether a tree is healthy.

### 4. Photograph Documentation
- Upload photographs to observations.
- View image previews.
- Store compressed photographs locally.
- Compare photographs from different observations.

### 5. Evidence Assistant

An offline, rule-based assistant that:

- Identifies missing observation information.
- Suggests additional evidence to document.
- Provides a follow-up checklist.
- Encourages objective observation language.
- Generates structured prompts for optional external AI research tools.

The external AI prompt is generated locally and is not automatically sent to an AI service. RootWitness does not claim to perform AI-powered tree disease diagnosis.

### 6. Professional Reports

Generate tree evidence reports containing:

- Tree identification.
- Observation history.
- Evidence indicators.
- Photograph documentation.
- Missing evidence.
- Follow-up suggestions.
- Methodology and limitations.
- Scientific references.

Reports can be printed or saved as PDF through the browser's print functionality.

### 7. Data Management
- Export tree records as JSON.
- Import JSON backups.
- Export observations as CSV.
- Preserve records using browser storage.
- Reset records when required.

### 8. Desktop and Mobile Experiences

RootWitness includes two interface modes:

- Desktop Experience
- Mobile Experience

The interface also adapts automatically to different screen widths.

### 9. Demonstration Workspace

Load fictional demonstration records to explore the application immediately.

Demo records are clearly identified as fictional and are not real environmental research.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Interface and responsive design |
| JavaScript | Application functionality |
| Local Storage | Local data persistence |
| FileReader / File API | Photograph and backup handling |
| Canvas API | Image compression |
| Blob API | JSON and CSV downloads |
| Browser Print | PDF report generation |

**No backend, account registration, paid subscription, or mandatory API key is required.**

---

## 🚀 Getting Started

### Requirements

- A modern web browser.
- A computer or mobile device.
- Git (optional).
- VS Code (optional).

### Run locally

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/RootWitness.git
```

Enter the project directory:

```bash
cd RootWitness
```

Open `index.html` in your browser.

Alternatively, open the folder in VS Code:

```bash
code .
```

Then open `index.html` using your preferred local preview method.

There is no npm installation or build process required.

---

## 🌍 How to Use RootWitness

1. Open the application.
2. Select **Load Demo Workspace** to explore sample records.
3. Navigate to the Trees section.
4. Open a tree profile.
5. Review its observations and evidence indicators.
6. Add a new observation.
7. Upload photographs.
8. Review the Evidence Assistant.
9. Compare photographs when multiple images are available.
10. Generate a tree evidence report.
11. Export your records to preserve your work.

---

## 🔒 Privacy and Data Handling

RootWitness stores records in the browser's local storage.

- No account is required.
- No backend server is required.
- Records are not automatically uploaded to a cloud database.
- External AI prompts are generated for the user to copy; they are not automatically submitted.

**Important:** Clearing browser data can permanently remove locally stored records. Export backups regularly.

Avoid recording private addresses, identifiable faces, or vehicle registration plates.

---

## 🔬 Scientific Responsibility

RootWitness is an environmental documentation tool, not a substitute for professional arboricultural assessment.

Visible symptoms can have multiple possible explanations. A photograph or observation alone cannot reliably establish the cause of a tree's condition.

The experimental evidence indicator is designed to organise documentation, not provide a scientific diagnosis.

For health and safety concerns, consult a qualified tree-care professional.

### Educational References

- [UC Statewide Integrated Pest Management — Protecting Trees During Construction](https://ipm.ucanr.edu/home-and-landscape/protecting-trees-during-construction/)
- [University of Maryland Extension — Problems Caused by Compacted Soil](https://extension.umd.edu/resource/problems-caused-compacted-soil)
- [UF/IFAS Extension — Compaction and Soil Under Tree Canopies](https://hos.ifas.ufl.edu/woody/compacting.shtml)
- [University of Missouri Extension — Construction Damage](https://extension.missouri.edu/publications/g6885)

These references provide educational background. They do not validate RootWitness's experimental scoring method.

---

## 🎯 Project Impact

RootWitness explores how accessible digital tools can improve environmental documentation.

By making it easier to record observations, preserve photographs, and compare changes over time, the project aims to encourage more systematic attention to urban trees.

Potential applications include:

- Community tree-monitoring initiatives.
- Environmental education.
- School sustainability projects.
- Personal tree observation.
- Structured documentation for further professional review.

RootWitness does not claim to replace environmental scientists, arborists, or official tree-monitoring systems.

---

## 🏆 Built for CrackleHacks 2026

**Project:** RootWitness — Urban Tree Evidence Lab

**Theme:** Plants and environmental sustainability

**Focus:** Environmental documentation, accessible technology, and responsible urban tree observation.

The project aims to demonstrate how a lightweight browser-based application can help people collect and preserve structured environmental observations.

---

## 📜 License

This project is intended for educational and hackathon demonstration purposes.

Choose and add an appropriate open-source license before granting others permission to reuse or redistribute the code.

---

**RootWitness**

*Observe. Document. Compare. Preserve.*

*Because protecting what grows around us begins with understanding what is happening.*
