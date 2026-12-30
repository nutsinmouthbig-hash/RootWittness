# RootWitness: Urban Tree Evidence Lab

## Run (Arch Linux)
`xdg-open index.html`, or for a stable address: `sudo pacman -S --needed python` then `python -m http.server 8000` and open http://localhost:8000. In VS Code: `code .` No build or dependencies.
File and localhost addresses have separate storage; pick one.

## Test
1. Load Demo Workspace; open a case; compare photos.
2. Register, edit and delete a tree. Add, edit and delete observations with photos. Refresh.
3. Search, filter, sort. Copy the research prompt.
4. Report → Print → Save as PDF. Export JSON and CSV; import the JSON; try an invalid file.
5. Switch Desktop/Mobile; resize; keyboard with Tab; check the console (F12).

## GitHub
Create an empty repository on github.com, then:
    git init && git add . && git commit -m "RootWitness"
    git branch -M main
    git remote add origin git@github.com:YOUR_NAME/rootwitness.git
    git push -u origin main
(SSH key required.)

## Submission text
**Problem:** Changes around urban trees are easy to miss, and casual photos and memories are hard to compare.
**Solution:** A local, structured record of repeat observations, photos and follow-ups that becomes a readable report.
**Originality:** It centres on evidence quality (completeness, repeat visits, neutral wording) instead of diagnosis.
**Impact:** It can support community awareness and better-informed conversations with arborists. No measured environmental impact is claimed.
**Architecture:** One HTML file; vanilla JavaScript, CSS, localStorage, canvas photo compression; no network calls except reference links you click.
**AI:** The assistant is rule-based. The app only writes a prompt for an external AI; it calls no model.
**Limits and ethics:** Unvalidated indicator; no diagnosis or safety judgement; observer bias; limited browser storage; photo dates are file dates and may differ from capture time.
**References:** listed in the app's Guide.

## Demo script (about 2.5 min)
- 0:00 The problem: can you remember how a street tree looked two months ago?
- 0:20 Load demo, say the data is fictional, tour the dashboard.
- 0:45 Open a case: explain the evidence rings (gaps mean missing evidence), then timeline, indicator and its limits.
- 1:10 Add an observation with a photo; drag the before-and-after slider.
- 1:40 Missing evidence, checklist, research prompt.
- 2:05 Report, PDF, export.
- 2:20 Mobile view. Close: RootWitness records evidence; qualified people assess.

## Slides
Problem, workflow, demo, honesty by design, architecture, limits and next steps.

## Screenshots
Dashboard, case comparison, observation form, report, mobile view.

## Submission checklist
- [ ] Rules checked, including on AI assistance; disclose as required
- [ ] All tests above pass on laptop and phone
- [ ] You can explain the code
- [ ] Repository, video, description, screenshots submitted
