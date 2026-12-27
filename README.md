# JEE Tree

JEE Tree is a visual, browser-based study map for JEE Physics, Chemistry, and
Mathematics. Explore chapters by subject, class, and branch, break topics into
basics and applications, and track your progress as you study.

## Features

- Browse Physics, Chemistry, and Mathematics through an interactive chapter tree
- Navigate Class 11 and Class 12 material
- Search chapter names and subtopics
- Generate a study path to any chapter
- Mark individual topics as complete
- Review chapter checkpoints and reveal answers
- Keep study progress in browser local storage
- Use the responsive dark interface on desktop or mobile

## Run locally

JEE Tree has no build step or package dependencies.

Open `index.html` directly in a modern browser, or serve the project with a
small local HTTP server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Usage

- Select a subject and class to explore its branches.
- Select a branch and chapter to view its topics.
- Use **Search** to find a chapter or subtopic.
- Use **Study path** to choose an endpoint and reveal a suggested route.
- Use **Mark complete** to save topic progress.
- Progress is stored in `localStorage` for the current browser.

## Project structure

```text
Jee-Tree/
├── index.html  # Interface, content data, styles, and application logic
└── README.md
```
