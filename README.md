# Monthly Planner

A lightweight monthly planning app that runs in your browser as a single HTML file. It has no build step or external dependencies.

## Getting started

1. Download or clone the repository.
2. Open `weekly_planner.html` in a modern web browser.
3. Add tasks to a calendar day or to one of the shared checklist sections.

## Features

- Navigate between months or jump directly to a month.
- Add, complete, prioritize, and remove checklist items.
- Organize work into daily calendar entries and shared sections for priorities, to-dos, recurring items, notes, and training or study.
- Use four themes: Minimal Light, Midnight, Warm Paper, and Forest.
- Print the current month.
- Export and restore planner data with a JSON backup.
- Clear the current month's calendar entries without clearing the shared checklists.

The priority indicator cycles through none, low, medium, and high. The shared checklist sections are labeled **All Months**; calendar-day entries belong to their respective month.

## Data and backups

Planner data and theme preferences are stored in the browser's local storage on the device where the app is opened. Data is not automatically synchronized between browsers or devices. Use **Save JSON** to download a backup and **Restore JSON** to load one later. Keep backup files somewhere safe, especially before clearing browser data.

## Repository contents

- `weekly_planner.html` — the complete planner app (HTML, CSS, and JavaScript).
- `README.md` — project overview and usage instructions.
