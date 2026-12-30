<img src="icon.svg" width="96" alt="">

# Project Planner
Drag-and-drop Gantt chart in a single HTML file.
- Single Page Application.
- No 3rd party deps, no building, no web server.
- Private. Your projects are not sent anywhere - they stay in your browser.
- One can simply open index.html as a file in a browser.
- Live: https://okdzhimiev.github.io/planner/

![Screenshot](screenshot.png)

## Features
- **Create a task:** drag across empty space, double-click, or use the **+** button next to the project's name.
- **Move, reorder, resize:** drag a bar sideways, up or down, or by the **◂|▸** handles next to it.
- **Several tasks in a row:** drag a bar onto free space in another row, or draw a new task there. Drop it between two rows for a row of its own. Tasks that would overlap move to a new row below.
- **Empty rows:** a row stays when its only task is dragged to another one or deleted, and a task can go further down than the last row. The ✕ at the left of an empty row removes it.
- **Connect tasks:** drag from the **○** next to a bar to another bar. Connections that would make a loop are refused.
- **Remove a connection:** click the arrow, then its ✕ or press Delete.
- **Edit:** click a bar to change its name, dates, person, % done, color and dependencies.
- **On a touch screen:** hold a bar, then drag to move it. Or tap it to select it, which shows its handles: drag **◂|▸** to resize, **○** to another bar to connect, or tap the bar again to edit. Anywhere else, a finger scrolls the calendar.
- **Dependent tasks are pushed:** a task may overlap the tasks it depends on, but it can't finish before they do. When one of them slips, it moves later as needed.
- **Weekends are skipped** in the middle of a task. A task can still start or end on a weekend, or be all on one: those days count.
- **Several projects:** open one, or check several in the project menu to see them together on one calendar, or hide them all.
- **New project:** start empty or with a copy of another project, moved to a new first day.
- **To Do list:** the button next to **Share** opens it. There is one list, separate from the projects. Mark each item with a green ✓ if it is done, or a red ✕ if it is not: both cross it out. Press the mark again to clear it. Drag an item by the dots at its left to reorder; **Move up unfinished** moves the items without a mark to the top.
- **Zoom** by days, weeks or months, or anywhere in between: Ctrl + mouse wheel, or pinch on a touch screen or touchpad.
- **Taller or shorter rows:** Ctrl + Shift + mouse wheel, or pinch with one finger above the other.
- **Keyboard**, with a task selected: ← → moves it, Shift+← → changes its length, Delete removes it.

## Saving
Projects are saved in the browser's local storage, so clearing the site data deletes them. Use **Download CSV**, in the ☰ menu, which saves all ticked projects in one file, for backups or to move a project to another computer.

The To Do list is saved in the browser too, but it is not in the CSV or in shared links.

**View as SVG**, in the same menu, opens the calendar as a picture in a new tab, to look at, print or save: all of the ticked projects, at the current zoom.

## Sharing
The **Share** button, next to the menu, copies a link with the projects you check. They are in the link itself, compressed, so there is nothing to upload: whoever opens it gets a copy, or is asked whether to update what they have. The part after `#` is not sent to the web server, but anyone who has the link can read the projects. For more than about 100 tasks, send a CSV instead, as some apps cut long links.

## CSV
**Open CSV**, in the ☰ menu, or dropping a file on the page, loads it as a new project, or as several if it has a `Project` column. A project you already have (same name) is not added twice: if the tasks differ, you are asked whether to update it, or which ones if there are several. Only the `Task` column is required:

```csv
ID,Task,Start,End,Days,Who,Done %,Color,Depends on
1,Plan,2026-12-14,2026-12-16,3,Anna,100,purple,
2,Design,2026-12-17,2026-12-23,5,Ben,40,blue,1
3,Build,2026-12-24,2027-01-01,7,Chris,0,green,1 2
```

- `End` is the last day of the task. Give either `End` or `Days`; if both are there, `End` is used.
- `Depends on` lists IDs separated by spaces, or task names separated by semicolons.
- Dates like `12/14/2026` are read month first.
- Tasks of a project with the same `Row` share a row. If all of its tasks have a number there, the numbers left out are empty rows. The column is optional, and only saved if there are such rows.
- Colors: blue, green, red, amber, yellow, purple, gray.

## License
Copyright (C) 2026 Oleg Dzhimiev

Licensed under the [GNU Affero General Public License v3.0](LICENSE) or later (AGPL-3.0-or-later).
You may use, modify and share it. If you distribute it or run a modified version as a website, you must release your source under the same license.
