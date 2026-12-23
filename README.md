# Exam Quiz · Environmental Studies (CV1005-1)

A static browser quiz generated from the Environmental_Studies_MCQ_Question_Bank.pdf located in the parent folder. The project uses HTML, CSS, JavaScript and JSON; it needs no login, backend or paid service.

## Features

- 845 MCQs arranged in five parts; no exact duplicates found.
- Fresh random question selection without repeats within an attempt.
- Full syllabus or a selected part, adjustable attempt size, shuffled options, optional timer and configurable 40–75% pass mark.
- One question at a time, navigation, question map, review flags and results with answer review.
- Responsive phone and desktop layout; light and dark themes.
- Explanations are blank because the source PDF does not provide them.

## Local use

The browser needs to load `questions.json`, so use a static server (or GitHub Pages) rather than opening index.html directly as a file. With Python installed, open PowerShell in this folder and run:

```powershell
py -m http.server 8000
```

Open `http://localhost:8000` in a browser.

## Publish free with GitHub Pages

1. Create a public GitHub repository.
2. Upload `index.html`, `styles.css`, `app.js`, and `questions.json` at the repository root.
3. Open repository Settings → Pages. Select **Deploy from a branch**, choose `main` and `/(root)`, then save.
4. Open the URL GitHub shows in Pages settings on a phone or computer to confirm it before sharing.

## Update questions

Edit `questions.json`. For each question, preserve the `unit`, `part`, original text, options, answer letter and `source_page`. The correct answer must be `A`, `B`, `C` or `D` and refer to the matching original option. Never add an answer unless you can verify it from the source material.
