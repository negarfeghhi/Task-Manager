# Quera List (Task Manager)

A Persian, right-to-left task manager with a landing page, built as a team project in plain JavaScript.

## Features

- Add, edit, complete and delete tasks
- High, medium and low priority, with new tasks placed in priority order
- Tasks and theme are saved in the browser with `localStorage`
- Dark and light mode
- Responsive layout, with the Persian calendar date in the sidebar

## Tech stack

HTML, JavaScript (ES modules), Tailwind CSS. There is no build step.

## Run it locally

ES modules need a local server:

```bash
npx serve .
```

Then open the address it prints. The app itself is at `src/pages/application.html`.

## Structure

```
index.html                  landing page
src/pages/                  app, about and contact pages
src/scripts/main.js         entry point
src/scripts/func.js         task logic and rendering
src/scripts/dom.js          sidebar and form interactions
src/scripts/utils/          dates, storage, priority order, tag styles
```

## Team

Built by Negar Feghhi, Nahid and Amir on feature branches merged through pull requests.
